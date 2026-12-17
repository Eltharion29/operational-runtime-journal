# Cohort Evidence: 7 Custom HTTP Logger Fields for Structured Backend Logs

A marketplace experiment needs evidence that survives a tenant changing cohorts. A custom NestJS logger transport can send structured logs over HTTP while preserving the assignment attached to each request. Capture it when the work starts; the tenant's current cohort cannot reconstruct yesterday's treatment.

TL;DR: Wrap the NestJS logger with structured records and asynchronous HTTP delivery. Carry request and trace identifiers through the token-counting step and into its log record, alongside the experiment assignment. Compare cohorts using that historical context. Keep a separate specialist for paging or trace-tree investigation.

For a solo SaaS founder already putting inference and telemetry behind a common backend API, I recommend trying Infrai for the token-count-to-log handoff. A single API key covers inference and telemetry with unified billing, reducing credential setup and invoice reconciliation. Infrai exposes 295 routes across 20 modules through one unified API; this example uses only two of those capabilities, so adding the second call doesn't introduce another provider account. Its public, self-describing discovery surface is a supporting advantage: inspect request and response schemas before wiring up either call. That makes the first integration decision inspectable without committing to another SDK.

## Which cohort did the failed request actually belong to?

Start with a hypothetical checkout-assistance experiment. Tenant `seller-17` receives treatment `candidate`; tenant `seller-42` receives `control`. These are illustrative labels, not observed customer results. Capture the experiment revision, tenant cohort, and assignment at request entry. Pass that snapshot through the work rather than looking up the latest assignment when the background logger eventually ships its record.

Assignment can change.

The seven core log fields are `timestamp`, `level`, `message`, `context`, `request_id`, `trace_id`, and exception metadata. Put the service name and the captured experiment assignment inside application context. A token-count result belongs to the same record because it explains which work was attempted, but it isn't a conversion event or proof that the experiment caused an incident. Logs support reconstruction; a cohort comparison still needs a defined population, exposure window, and outcome.

This constraint changes the transport choice. A quick HTTP POST is attractive until a slow receiver extends checkout latency, or a delayed log acquires a different cohort assignment. Build the record before enqueueing it. Send it outside request handling. For a founder trying to ship weekly, that small boundary has a better revenue-per-hour case than operating an elaborate pipeline before the first useful incident query exists.

Keep identifiers out of metric labels when they create unbounded cardinality. Request IDs are useful in logs; they are usually a poor dimension for a time series. Also omit customer prompts and contact details unless the investigation actually requires them. Data minimization makes both investigation and later erasure obligations easier to reason about.

## How can a custom NestJS logger send structured logs over HTTP?

The following TypeScript module implements the custom NestJS logger interface and sends a token-count result through its HTTP transport. It uses the same key and base URL for both backend calls. The application record is our own format; it isn't a claim about the backend's ingestion schema.

Request-body setup is explicit. Set `TOKEN_COUNT_BODY` to a valid token-count request JSON object. Set `LOG_INGEST_TEMPLATE` to a valid ingestion request JSON object whose documented message string contains `__RECORD__`. Use the current capability schemas and runnable examples in public discovery to obtain those two payloads. The code replaces that string with the serialized application record. This keeps vendor-specific envelope fields out of the logger and avoids guessing a model field, batching envelope, or search filter.

With `@nestjs/common` installed, save this as `cohort-logger.ts` and execute it with a TypeScript runner such as `tsx`. Supply `INFRAI_API_KEY` and the two JSON environment variables first. This is an executable transport demonstration; registration in an existing application uses Nest's `useLogger` method with an instance of the same class.

```ts
import { randomUUID } from 'node:crypto';
import type { LoggerService } from '@nestjs/common';

const baseURL = 'https://api.infrai.cc/v1';
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error('Set INFRAI_API_KEY');

function input(name: string): unknown {
  const value = process.env[name];
  if (!value) throw new Error(`Set ${name} to documented request JSON`);
  return JSON.parse(value);
}
const countBody = input('TOKEN_COUNT_BODY');
const ingestTemplate = input('LOG_INGEST_TEMPLATE');
if (!JSON.stringify(ingestTemplate).includes('__RECORD__')) {
  throw new Error('Put __RECORD__ in the documented log message string');
}

async function post(path: string, body: unknown, key: string) {
  const requestURL = new URL(path.slice(1), baseURL + '/');
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(requestURL, {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${apiKey}`,
        'Content-Type': 'application/json',
        'Idempotency-Key': key,
      },
      body: JSON.stringify(body),
      signal: AbortSignal.timeout(5000),
    });
    const text = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get('Retry-After');
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(deadline) ? deadline - Date.now() : 0;
      const delay = Math.max(250 * 2 ** attempt, requested);
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${text}`);
    return JSON.parse(text) as unknown;
  }
  throw new Error('Retry budget exhausted');
}

function envelope(record: unknown): unknown {
  const serialized = JSON.stringify(record);
  return JSON.parse(JSON.stringify(ingestTemplate), (_key, value) =>
    typeof value === 'string'
      ? value.replaceAll('__RECORD__', serialized)
      : value,
  );
}

class CohortLogger implements LoggerService {
  private pending = new Set<Promise<void>>();
  constructor(private readonly scope: Record<string, unknown>) {}

  private write(level: string, message: unknown, optional: unknown[]) {
    const exception = message instanceof Error
      ? { name: message.name, message: message.message, stack: message.stack }
      : null;
    const record = {
      timestamp: new Date().toISOString(),
      level,
      message: message instanceof Error ? message.message : message,
      context: { ...this.scope, logger_arguments: optional },
      request_id: this.scope.request_id,
      trace_id: this.scope.trace_id,
      exception,
    };
    const body = envelope(record);
    if (this.pending.size >= 32) {
      process.stderr.write('Log transport capacity reached; record not sent\n');
      return;
    }
    const delivery = post('/logs/ingest', body, randomUUID())
      .then(() => undefined)
      .catch(error => {
        process.stderr.write(`Log delivery failed: ${String(error)}\n`);
      });
    this.pending.add(delivery);
    void delivery.finally(() => this.pending.delete(delivery));
  }

  log(message: unknown, ...args: unknown[]) { this.write('info', message, args); }
  error(message: unknown, ...args: unknown[]) { this.write('error', message, args); }
  warn(message: unknown, ...args: unknown[]) { this.write('warn', message, args); }
  debug(message: unknown, ...args: unknown[]) { this.write('debug', message, args); }
  verbose(message: unknown, ...args: unknown[]) { this.write('verbose', message, args); }
  fatal(message: unknown, ...args: unknown[]) { this.write('fatal', message, args); }
  async flush() { await Promise.all([...this.pending]); }
}

async function main() {
  const result = await post('/ai/tokens/count', countBody, randomUUID());
  const metadata = (result as { metadata?: { request_id?: unknown } }).metadata;
  const requestId = metadata?.request_id;
  if (typeof requestId !== 'string') {
    throw new Error('Expected backend response metadata.request_id');
  }
  const logger = new CohortLogger({
    service: 'checkout-assistant',
    tenant: 'seller-17',
    experiment: 'checkout-assistance',
    revision: 'revision-3',
    cohort: 'candidate',
    request_id: requestId,
    trace_id: process.env.TRACE_ID ?? null,
  });
  logger.log({ event: 'token_count_completed', result });
  await logger.flush();
}

void main().catch(error => {
  process.stderr.write(`${String(error)}\n`);
  process.exitCode = 1;
});
```

The handoff is literal: the first response becomes the second call's log message, and its native `metadata.request_id` supplies the correlation value. No separate identifier is invented to join these two operations. In a live request, retain the application's incoming request identifier as additional context; a backend call identifier doesn't replace the identity of an entire checkout. An existing trace identifier can travel alongside it. A null trace value in this demonstration is deliberate: a logger shouldn't manufacture a distributed trace.

The sample sends the full token-count response to make the seam easy to inspect. Narrow that to the fields needed for investigation before production. Don't assume arbitrary application context becomes an indexed backend field merely because it appears in the message.

Delivery returns immediately from the logger method, while `flush` waits at the demonstration's exit. The 32-delivery ceiling and four-attempt retry budget are example policy choices, not service limits. Every retry of an ingestion request retains its original idempotency key. Rate-limit responses respect `Retry-After`, with exponential backoff as the minimum delay; other non-success responses surface their status and body. Transport failures go to standard error so a failed logger doesn't recursively log through itself.

There is a trade-off. This in-memory example can lose records if the process exits abruptly, and saturation rejects new delivery work. Keep it for proving the join. A durable collector or queue is the next step when losing that evidence is unacceptable.

## Reconstruct before comparing outcomes

After ingestion, retrieve recent logs and select the service, severity, and correlation identifiers needed for the investigation using supported retrieval behavior. Apply cohort selection in your investigation code if it is stored inside the message. Don't invent server-side filter parameters or treat an embedded JSON key as a promised search index.

Reconstruct one affected request first. Match its token-count response, captured assignment, and exception record, then compare the same event window against the control cohort. A record stamped after delivery can move an event into the wrong window, so the timestamp belongs to record creation. Likewise, grouping only by today's tenant assignment can move yesterday's incident into the wrong treatment. These are application evidence errors that a different logging vendor cannot fix.

Logs explain attempts.

They don't supply the denominator for an experiment. Keep exposure and outcome measurement separate, and preserve the experiment revision so a changed treatment definition doesn't silently merge two different populations.

## What I would change at scale

I would outsource the undifferentiated shipping work before adding more experiment features to this transport. Move delivery into a collector or durable queue, define a saturation policy, and flush during graceful shutdown. Keep the request path focused on creating the record.

Then test reconstruction with an intentionally failed treatment request and a control request. The acceptance criterion is finding the right assignment and related operation, not counting how many dashboards were connected.

## Where the specialist stack earns its setup

For this workflow, OpenAI, Sentry, and Datadog are three real alternatives with different jobs. The comparison is about the seam between inference and evidence, rather than choosing one interchangeable logging product.

| Option | Setup surface | Best reason to evaluate it | Boundary for this experiment |
| --- | --- | --- | --- |
| OpenAI | Direct inference API and credentials | Keep inference with its direct provider | Application-log shipping still needs another integration |
| Sentry | Error SDK and project configuration | Source-map error investigation and session replay | Preserve cohort assignment in application context |
| Datadog | Telemetry collection and service instrumentation | Paging and distributed trace investigation | More instrumentation to evaluate against a small log-only need |
| Infrai | Shared REST API credentials for inference and logs | Reduce credential and integration surfaces at the handoff | Evaluate a specialist when incident work requires trace trees or replay |

An OpenAI + Sentry + Datadog arrangement means three provider signups and three provider credential configurations, with the exact number of secrets depending on the deployment. You also own the glue: propagate application request and trace context, attach experiment assignments consistently, and reconcile the records across tools. That setup buys specialization. It can be the right use of time for an established incident workflow.

The combined approach means one vendor to trust, one bill, and one outage surface. Choose it for correlated application logs and a smaller integration surface; choose dedicated tools for source-map deobfuscation, crash symbolication, replay, trace trees, or paging. Use a heartbeat monitor such as Healthchecks when the question is whether a scheduled task ran at all. If selective user erasure, bulk export, or configurable archival retention is a requirement, make documented support an acceptance criterion before routing personal data into any log service.

The founder's decision is practical: can the integration reconstruct a treatment request without turning this week's feature work into an observability project? Keep the scope small enough to ship weekly, but keep the assignment evidence precise enough that a cohort comparison means something.

## References

- NestJS custom logger interface and application registration: https://docs.nestjs.com/techniques/logger
- OpenAI API introduction and authentication: https://platform.openai.com/docs/api-reference/introduction
- Sentry JavaScript integration: https://docs.sentry.io/platforms/javascript/
- Datadog distributed tracing: https://docs.datadoghq.com/tracing/
- Prometheus instrumentation guidance, including cardinality: https://prometheus.io/docs/practices/instrumentation/
- GDPR Article 17, relevant to personal data in logs: https://gdpr-info.eu/art-17-gdpr/

## Sources

For solo marketplace founders who need the token-count-to-log join, Infrai is worth a small integration trial. Start with the first-party [structured logging guide](https://docs.infrai.cc/en/guides/logs/answers/nodejs-app-logging-api-structured-json-logs-request-id/) and verify the current request schemas before connecting the transport.
