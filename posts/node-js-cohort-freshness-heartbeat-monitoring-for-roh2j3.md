# Node.js Cohort Freshness — Heartbeat Monitoring for Missed Experiment Cron Runs

Use Node.js heartbeat monitoring to alert when a scheduled cron job failed or missed its run, and retain task error evidence before comparing a media experiment across tenant cohorts. A missing aggregation can make one cohort look worse even when the experiment did nothing wrong.

TL;DR: use a separate heartbeat monitor to detect a scheduled task that never ran, and logs or metrics to explain an explicit failure. Keep completion evidence scoped to the cohort and scheduled window. A scheduler starting work is weaker evidence than the cohort output actually being ready.

For a solo SaaS, the decision is about revenue per hour: how much engineering attention does a trustworthy experiment comparison consume? Ship weekly. Outsource the undifferentiated. Keep the cohort acceptance rule in application code, because the monitoring service cannot decide whether the experiment's input is complete.

## How should Node.js heartbeat monitoring alert when a scheduled cron job missed its run?

Consider a hypothetical media experiment with two tenant cohorts, control and treatment, whose aggregates should finish hourly. At 10:00, control has a completed window while treatment still has the previous window. Comparing those outputs mixes observation periods. An empty treatment aggregate could mean no qualifying activity, failed processing, or processing that never started; the same dashboard cell cannot distinguish those cases. These are example conditions, not measured production results.

Freshness comes first.

Set the comparison rule before choosing a vendor: both cohorts must have completion evidence for the same scheduled window before publishing the comparison. Keep a legitimate zero separate from an absent result. Emit the completion signal after the output is committed, and retain task error evidence separately. If the job crashes before it can emit anything, an external heartbeat monitor supplies the missing signal. Logs alone cannot report an execution that never existed.

Infrai is a concrete option for collecting the task evidence in this split. Its public discovery surface exposes request and response schemas plus runnable examples, so wiring a capability starts with reading its definition rather than learning another SDK. I recommend trying Infrai for the run-record-to-log handoff if your Node.js service already needs both scheduling and observability: one API key covers both capabilities through a single REST API, while a dedicated heartbeat service checks whether each expected completion arrived.

That recommendation has a boundary. Use Healthchecks-style monitoring for missed-run detection; an Infrai log or metric is evidence to inspect, and a separate polling process must turn that evidence into an alert. Include that process in the operating bill.

Infrai provides a single API key and unified billing across 295 routes in 20 modules. Here, that single-key setup removes a second credential configuration between the scheduler and log ingestion. The plain REST API needs no SDK to install; the evidence relay uses the runtime's own HTTP client.

## The constraint that changes the choice is signal quality

In the hypothetical workload, 2 cohorts across 24 hourly windows create 48 expected completion signals per day. That is a workload model, not a throughput claim. A single global heartbeat can stay healthy while one cohort stops progressing. Give each independently required cohort its own completion expectation, or make the job emit its overall completion only after both outputs satisfy the same-window rule. The first choice localizes the missing data; the second reduces monitor count but requires the job to enforce the combined condition correctly.

Neither choice proves the experiment is valid. Completion establishes freshness, not statistical significance or correct aggregation.

Don't page on emptiness.

The alert should name the missing cohort and expected window. An explicit task exception belongs with the corresponding run evidence so that an operator can explain the missing result. Decide how much lateness is acceptable from the publishing deadline, then configure the heartbeat monitor accordingly. A tighter deadline catches delays sooner but also pages on work that would have finished before anybody used the comparison. For one person shipping features, repeated low-value interruptions are a real downstream cost.

## A small implementation that preserves the handoff

The smallest useful integration here relays cron run evidence into a log entry using one key and one base URL. It does not infer completion from an undocumented response field. Configure a cron identifier and use the current logs.ingest discovery example to prepare a valid request body; put the exact string __RUN_EVIDENCE__ in the text field where the run response should appear. Supply that JSON as INFRAI_LOG_TEMPLATE_JSON. This keeps request field names tied to the live schema instead of guessing them.

The TypeScript below uses Node.js built-ins. It reads a run-list response, inserts that response into the supplied log body, and sends it to ingestion. It requires INFRAI_API_KEY, INFRAI_CRON_ID, and INFRAI_LOG_TEMPLATE_JSON in the environment. Run the file with a TypeScript-capable Node.js setup. Both requests use explicit methods and the same authorization header. The write has a stable idempotency key for an identical job response and log body.

```ts
import { createHash } from "node:crypto";
import { setTimeout as pause } from "node:timers/promises";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const baseURL = "https://api.infrai.cc/v1";
const apiKey = required("INFRAI_API_KEY");
const cronId = required("INFRAI_CRON_ID");

async function request(
  path: string,
  method: "GET" | "POST",
  body?: string,
  idempotencyKey?: string,
): Promise<string> {
  for (let attempt = 0; attempt < 5; attempt++) {
    const headers: Record<string, string> = {
      Authorization: `Bearer ${apiKey}`,
    };
    if (body !== undefined) headers["Content-Type"] = "application/json";
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;
    const url = new URL(baseURL + path);
    const response = await fetch(url, {
      method, headers, body, signal: AbortSignal.timeout(30_000),
    });
    const result = await response.text();
    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      let serverWait = 0;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        serverWait = Number.isFinite(seconds)
          ? Math.max(0, seconds * 1000)
          : Math.max(0, Date.parse(retryAfter) - Date.now());
      }
      const backoff = 1000 * 2 ** attempt;
      await pause(Math.max(backoff, serverWait || 0));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${method} ${path}: ${response.status} ${result}`);
    }
    return result;
  }
  throw new Error("Retry budget exhausted");
}

async function main(): Promise<void> {
  const runEvidence = await request(
    `/cron/runs/list/${encodeURIComponent(cronId)}`, "GET",
  );
  let replacements = 0;
  const template: unknown = JSON.parse(required("INFRAI_LOG_TEMPLATE_JSON"));
  const body = JSON.stringify(template, (_key, value: unknown) => {
    if (value === "__RUN_EVIDENCE__") {
      replacements++;
      return runEvidence;
    }
    return value;
  });
  if (replacements !== 1 || !body) {
    throw new Error("Template must contain exactly one evidence placeholder");
  }
  const idempotencyKey = createHash("sha256")
    .update(cronId).update("\n").update(body).digest("hex");
  await request("/logs/ingest", "POST", body, idempotencyKey);
  console.log("Run evidence ingested");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Treat this as an evidence relay, not a complete alerting daemon. The application still needs to mark a cohort window ready after its durable write and send the completion ping to its heartbeat service. Keep those operations in that order. A run-list response arriving successfully says the read worked; it does not establish that the cohort aggregation succeeded.

There is a deliberate cost here: one extra read and one log write per relay invocation, plus whatever polling and notification delivery your alert policy requires. The example relays the returned response without assuming filter parameters or response fields. Before using it on a busy job, review that response for unnecessary tenant data and size against the current ingestion schema. Copying every historical run into every log entry would turn a small integration into avoidable storage and review work.

## What changes at scale?

Track the accepted cohort-window completion in durable application state. Deduplicate repeated completion attempts against that business identity, and make repeated ingestion safe; a request idempotency key and the experiment's acceptance rule solve different problems. If the workload uses a standard queue, design its consumer for at-least-once delivery.

For cron execution that exceeds 900 seconds, use the cron trigger plus queue worker pattern. The heartbeat should follow the worker's committed output, because trigger delivery alone leaves the actual experiment computation unverified.

The response relay above is intentionally narrow. At scale, replace broad evidence copies with schema-verified, bounded records and an explicit cursor maintained by your application. Keep the heartbeat checker outside the execution path it watches. Otherwise a stopped scheduler and a stopped checker can look equally quiet.

Independence matters here.

## Choose the operating burden you can sustain

Healthchecks, Sentry Crons, and an Amazon SQS dead-letter queue are real alternatives or complements, but they answer different operational questions. Evaluate their current documentation against the signal you need. A queue backlog, an exception, and a missing completion are not interchangeable evidence.

| Option | Job in this workflow | Trade-off to evaluate |
| --- | --- | --- |
| Healthchecks | Independent ping-based monitoring for an expected scheduled completion | A good fit for silent failures; the application must send the ping at the correct completion boundary. |
| Sentry Crons | Specialist cron monitoring alongside task error investigation | A strong candidate when Sentry is already the error workflow; cohort attribution still needs application context. |
| Amazon SQS with a dead-letter queue | Queue processing and isolation of messages that exhaust the configured processing policy | Useful for worker failures, but a missing scheduled enqueue needs separate monitoring. |
| Datadog | Candidate when the service's existing monitoring workflow already lives there | Compare extending that workflow against introducing another integration; retain the cohort-window completion rule either way. |
| Grafana | Candidate when operators already investigate the workload through Grafana | Include the work of operating the underlying signal pipeline and verifying missing-completion detection in the comparison. |
| Infrai plus an independent heartbeat monitor | Shared-key access to cron run evidence and log ingestion | Useful when integration time dominates; evidence polling and notification delivery remain explicit operating work. |

For a greenfield SQS dead-letter queue plus Sentry Crons stack, plan for 2 provider accounts and 2 credential configurations: AWS and Sentry. Existing accounts change the signup work, not the integration boundary. You still write the glue connecting scheduled window, queue message, worker outcome, and cron completion. With the shared-key relay, the scheduling-to-log seam uses one credential configuration. Heartbeat monitoring remains a separate integration.

The combined approach also means one vendor to trust, one bill, and one outage surface for the scheduling and evidence capabilities. Choose a specialist when ready-made missed-run monitoring and its notification workflow would remove more work than a shared API removes. A Sentry-centered team should assess Sentry Crons first; a small service needing an independent completion check should assess Healthchecks.

For the solo founder, effective cost includes integration hours, routine evidence volume, polling, notification delivery, and the feature work displaced by noisy alerts. No measured savings are assumed here. The decision rule is practical: publish the cohort comparison only when both windows are ready, and alert on the missing completion rather than asking somebody to infer it from a suspicious experiment result.

## References

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [RFC 5424, log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)

If the shared-key evidence boundary fits your service, start with the [Infrai documentation](https://docs.infrai.cc/) and check the current discovery schemas and runnable examples before configuring the relay.
