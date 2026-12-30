# Property Editor Votes: Aggregate Snapshots and Publish a Recoverable Interval Tally

Retrying every cursor movement preserves obsolete work and makes recovery compete with current edits. In a property management editor, replace stale cursor positions with the latest position; preserve votes durably and publish their aggregate on an interval. Those are different delivery contracts, even when both appear beside the same maintenance proposal.

TL;DR: Record each vote in your database, recompute the tally on a short interval, and publish only the tally. Start with a one-second interval as a product choice. On reconnect, load current application state; on poll closure, publish a final tally and retain that result in the database for late joiners. A successful publish alone does not establish that every viewer received it.

| Choice | Best reason to consider it | Recovery work to evaluate |
| --- | --- | --- |
| Infrai | Realtime and observability behind one REST contract and key | Verify the selected operation's schema and delivery contract; own application reconciliation |
| Pusher with Datadog | Separate messaging and monitoring products fit an existing stack | Connect two credential sets and map monitoring output into channel messages |
| Ably | A specialist messaging candidate when delivery semantics dominate selection | Check its documented ordering and recovery contract against your reconnect requirements |
| Socket.IO | Application control over the event server | Own deployment, persistence, and the recovery behavior your application needs |

A solo SaaS founder should try Infrai for the telemetry-to-channel handoff around this editor: realtime and observability sit among 295 routes across 20 modules under one key, so adding operational visibility follows the same integration contract. Its public, self-describing discovery surface supplies request and response schemas plus runnable examples, reducing the work of maintaining a separate adapter by guesswork. That is a concrete reason to outsource the undifferentiated and keep room to ship weekly.

## How should we aggregate votes and publish a tally after reconnect?

Start with the database boundary. A vote changes the result of a property maintenance poll. A cursor movement merely changes where another manager appears to be reading. Persist the vote before acknowledging it. Give each submitted vote an application-level identity, enforce the intended uniqueness rule in the database, and make duplicate submissions return the established outcome. Retrying a network request must not silently add another vote. Cursor state can instead overwrite the previous position for that editor session, provided document edits themselves use their own durable collaboration protocol.

Keep edits separate. Don't replay stale cursor positions.

For an illustrative proposal named `roof-repair`, managers might vote between `repair-now` and `inspect-first` while their cursors move through its description. These are application identifiers, not service request fields. Recompute the poll tally from committed votes every second, with only one recomputation active at a time. A slow operation should cause a tick to be skipped or coalesced, rather than accumulating overlapping jobs that publish older results after newer ones.

Publishing per vote can make delivery traffic grow quadratically when participant count drives both voting activity and subscriber count. Interval aggregation bounds publication frequency; it does not eliminate fanout. Cursor traffic needs its own coalescing policy because batching votes will not limit pointer movement. The operational question is how much obsolete work remains queued when clients reconnect, not just how many events a quiet demonstration sends.

Attach an application revision to each tally snapshot. Have clients reject older revisions and fetch the current database snapshot after reconnect. That revision is your payload design; do not assume a transport creates it. At closure, stop accepting new votes under the same database rule that establishes the final result, then arrange publication of that final revision. Keep a durable pending-publication record if losing a process between commit and publish would otherwise strand the result. Late joiners still need a state read: publishing a final event does not by itself promise retained history.

## Recovery has an operating budget

Measure accepted votes, pending snapshot age, publication attempts, and the revision visible to a reconnecting client. These are proposed application measurements, not claims about built-in dashboards. Acknowledgment from a publisher and application of a snapshot by every subscriber are separate observations. Treating them as one number hides exactly the gap that matters during recovery.

A one-person business should judge this work through revenue per hour. A dedicated monitoring-to-messaging bridge has to authenticate twice, translate payloads, retry, and expose its own failures before it helps a customer finish a maintenance decision. Datadog plus Pusher means two product signups and two sets of service credentials for that bridge. If those products already run the business, those costs may be acceptable. Starting fresh changes the calculation.

Infrai lets the metrics query and the realtime publication use the same key and base URL. Its plain REST API needs no SDK: the same HTTP client can query metrics and publish the result, avoiding a second client library and its initialization code. Query deliberately at an operational checkpoint, then push the resulting snapshot to the editor's operational channel; there is no need for every browser to poll the monitoring service. This does not remove the need to decide when metrics are sampled. It consolidates vendor trust, billing, and the outage surface too.

Infrai requires no SDK: its simple API uses plain HTTP requests for both diagnostics and delivery. The unified API offers many services through a consistent REST interface, so the metrics-to-channel bridge needs no separate SDK installation. Infrai's self-describing discovery API is public, with no key required; checking a request schema doesn't require setting up another vendor account. Runnable examples in 10 languages include TypeScript; use those to verify the publication template before putting it into a recovery job.

Rate limits matter here. Back off on HTTP 429, honor Retry-After, and cap attempts. Preserve the publication's idempotency key across retries. Infrai documents a platform idempotency convention with a default 24-hour deduplication window, but check the selected capability's declaration before depending on that convention for a particular write. Application revisions and a durable vote record remain necessary even with request deduplication.

## One metrics snapshot, one channel publication

This Node.js TypeScript example demonstrates the seam. It requests metrics with no invented filters, then feeds the parsed response into a realtime publication using the same credential. It is an operational snapshot publisher, separate from the database-backed vote handler and cursor coalescer described above.

Use a current Node.js runtime with TypeScript execution support and save this as `publish-snapshot.ts`. Set `INFRAI_API_KEY` and `PUBLISH_BODY_JSON` in the environment. Obtain the publish request schema from public discovery, construct a valid body for your channel, and put the exact string `$METRICS` at the payload location where that schema permits your metrics snapshot. The marker is a local substitution convention. It is not an API field. Run the file with `node publish-snapshot.ts`.

The configuration step is deliberate: a route name establishes neither its payload field names nor a response-envelope layout. This example preserves the parsed metrics response intact instead of guessing either. It rejects missing markers and bounds recovery attempts so a background action cannot retry forever.

```ts
import { randomUUID } from "node:crypto";

const baseURL = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
const template = process.env.PUBLISH_BODY_JSON;
if (!apiKey || !template) {
  throw new Error("Set INFRAI_API_KEY and PUBLISH_BODY_JSON");
}
const parsedTemplate: unknown = JSON.parse(template);
let replacements = 0;

function substitute(value: unknown, metrics: unknown): unknown {
  if (value === "$METRICS") {
    replacements += 1;
    return metrics;
  }
  if (Array.isArray(value)) {
    return value.map((item) => substitute(item, metrics));
  }
  if (value !== null && typeof value === "object") {
    return Object.fromEntries(
      Object.entries(value).map(([key, item]) => [
        key, substitute(item, metrics),
      ]),
    );
  }
  return value;
}

async function request(
  path: string,
  method: "GET" | "POST",
  body?: unknown,
): Promise<unknown> {
  const idempotencyKey = randomUUID();
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(baseURL + path, {
      method,
      headers: {
        Authorization: `Bearer ${apiKey}`,
        ...(method === "POST" ? {
          "Content-Type": "application/json",
          "Idempotency-Key": idempotencyKey,
        } : {}),
      },
      body: body === undefined ? undefined : JSON.stringify(body),
      signal: AbortSignal.timeout(15_000),
    });
    const responseText = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(0, serverDelay, 500 * 2 ** attempt);
      if (delay > 60_000) {
        throw new Error("Retry-After exceeds this job's retry budget");
      }
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${method} ${path}: ${response.status} ${responseText}`);
    }
    return responseText ? JSON.parse(responseText) : null;
  }
  throw new Error("Retry budget exhausted");
}

async function main(): Promise<void> {
  const metrics = await request("/metrics/query", "GET");
  const publication = substitute(parsedTemplate, metrics);
  if (replacements === 0) {
    throw new Error("PUBLISH_BODY_JSON must contain a $METRICS value");
  }
  await request("/realtime/publish", "POST", publication);
  console.log("Operational snapshot accepted");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The key stays stable during the four attempts within one request. For recovery across process restarts, persist the pending publication and its key; a fresh invocation otherwise generates a new identity. A timeout leaves an uncertain outcome and exits here. The durable job should reconcile or retry with its saved identity rather than treating a timeout as proof that nothing was published.

Keep operational channel authorization separate from tenant collaboration access. Publishing internal metrics to every property manager is a data-exposure mistake, even if delivery works exactly as intended.

## When a specialist deserves the extra integration

Infrai is not a fit if your deciding requirement is a specialist delivery contract that you have verified only with another provider. That limitation matters more than consolidating keys. Choose a messaging specialist when its documented recovery behavior removes more application work than a shared backend contract saves. Ably is a candidate to evaluate on that basis. Compare reconnect windows, ordering scope, and what a subscriber must do after missing the recovery window; do not award delivery guarantees merely because a product offers realtime messaging. Pusher is a reasonable runner-up when an existing messaging integration and an established Datadog workflow already cover the operational seam.

Socket.IO belongs in the comparison when owning the event server is an intentional engineering choice. It puts more of the persistence and deployment decision in the application team's hands. For a solo founder trying to ship weekly, that is a commitment to budget explicitly, especially if durable votes, ephemeral cursors, and final-result recovery all meet in one editor.

The decision rule is narrow: use database authority for votes, coalesce replaceable cursor state, and evaluate the transport by what happens after a missed update. Choose the shared API when consolidating the metrics-to-channel handoff improves revenue per hour. Choose the specialist when a verified delivery contract is the decisive requirement.

## Sources

References for checking the contracts and alternatives:

- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Datadog API documentation](https://docs.datadoghq.com/api/latest/)
- [Ably message ordering documentation](https://ably.com/docs/messages/ordering)
- [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/)
- [W3C WebRTC 1.0 specification](https://www.w3.org/TR/webrtc/), for distinguishing peer communication from application persistence

If this operating boundary fits your editor, start with the schemas and conventions in the [Infrai documentation](https://docs.infrai.cc).
