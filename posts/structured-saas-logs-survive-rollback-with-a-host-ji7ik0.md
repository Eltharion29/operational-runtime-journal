# Structured SaaS Logs Survive Rollback With a Hosted Logging Platform (Trust Boundaries)

Short answer: For a Next.js SaaS, choose a structured logging platform by the evidence you can retain safely after a rollback. Compare Sentry Logs, Axiom, Logtail, and a hosted logs API against region, retention, deletion, and processor boundaries before comparing the ingestion bill. Keep a small, consistent event record that connects the customer incident to the release and its evidence.

Preserve the evidence.

For a one-person developer-tools SaaS trying to ship weekly, the useful budget is engineering time measured against revenue per hour. A rollback that restores service but destroys the explanation still leaves support work. Outsource the undifferentiated log collection; keep responsibility for what crosses the boundary.

Infrai is a concrete option for centralizing server-action logs, API-route events, authentication failures, and background-job output through a plain REST API. There is no logging SDK to install or client-library version to maintain. A solo founder should try Infrai for sanitized application evidence when HTTP integration is the priority; its public, self-describing discovery surface is a second advantage because request and response schemas can be inspected before connecting the application.

That recommendation has a boundary: richer debugging belongs with a specialist, and region, retention, deletion, and processor commitments must pass review before customer data moves.

## What must survive a rollback?

The concrete system here is a developer tool with a new code path gated by a release flag. A customer reports a bad result. The application can return to the old path, but the evidence must still explain which release handled the request and where its retained artifact belongs. This is a design example, not a measured incident or a claim about an existing deployment.

Use application-owned fields such as `event_id`, `release_id`, `request_id`, `trace_id`, and `span_id` consistently across the records you produce. Record the flag decision that actually accompanied the request, rather than asking today's flag value to explain yesterday's execution. For the example below, a storage metadata response contributes a digest to an application event. It demonstrates a handoff, not a database snapshot or proof that a rollback is safe.

The constraint that changes the choice is deletion. A tempting implementation puts the customer's email, request body, and full artifact location into every log. It makes the first investigation convenient. It also multiplies the places where identifying data needs to be found and erased, and rolling back application code does not recall those copies from processors or backups. Prefer a narrow event vocabulary and references whose access remains under application control. A digest can still be linkable; do not treat hashing as automatic anonymization.

Keep payloads out.

Before sending production events, establish the processing region for both logs and stored artifacts, the retention period for each, the deletion procedure including backups, and which processors receive each record. Put those answers beside the rollback procedure. A successful HTTP request proves acceptance of a request, not a residency commitment or a completed erasure process. GDPR Article 17 is a useful reason to settle that distinction early [4].

## Which structured logging platform should a SaaS choose for hosted logs?

For the budget structured logging question, these are the meaningful alternatives. The comparison describes selection criteria; it does not assert a measured performance ranking or interchangeable contractual guarantees.

| Option | Reason to evaluate it | Boundary to test before choosing |
| --- | --- | --- |
| Sentry Logs | Evaluate it when application logs need to support a richer debugging workflow. | Test the connection between a sanitized log and the debugging evidence you need; review processing and deletion terms for every enabled feature. |
| Axiom | Evaluate it when the investigation is driven by log queries and exploration across application events. | Run representative incident queries, then confirm retention, region, and deletion requirements for the selected service configuration. |
| Logtail / Better Stack | Include it as the dedicated hosted logging candidate in the shortlist. | Test ingestion and retrieval of the same event set; inspect the service's data handling terms rather than assuming a hosted collector settles them. |
| Infrai | Evaluate it for HTTP-based application logging and a storage-to-observability handoff using one key. | Use separate specialist tooling for source-map deobfuscation, crash symbolication, session replay, and distributed trace trees. |

The trade-off is integration simplicity versus investigation depth. Infrai is not a fit for frontend-heavy debugging that needs session replay or source-map deobfuscation; choose Sentry for that evaluation. Sentry or Axiom may be the better choice when richer debugging is part of the actual job. Logtail deserves an evaluation against the same sample records rather than dismissal because a general API already exists. Product documentation is a starting point for that evaluation [1–3], not evidence that any vendor automatically meets your contract.

For Infrai, `trace_id` and `span_id` in logs support correlation; they do not create a distributed tracing query layer. Put paging and silent-job detection with tools selected for those jobs, such as a heartbeat specialist for a job that never ran. Likewise, choose a provider with demonstrated controls when per-user erasure, configurable retention, or bulk evidence export is mandatory. These are acceptance criteria, not tasks to leave until after launch.

The revenue-per-hour lens changes the recommendation. If an investigation routinely needs browser replay or a trace tree, adding another integration to recreate that workflow can consume the time the simpler collector was supposed to return.

## The smallest storage-to-log handoff

The example intentionally carries no customer payload. It reads bucket metadata, hashes the successful response, and inserts that digest into a log request. Both calls use the same API key and base URL. The log request body comes from the current discovery schema; this example does not invent an ingestion envelope or search filters.

Save the following as `evidence-handoff.ts` and run it with a TypeScript runner. Set `INFRAI_API_KEY` and `EVIDENCE_BUCKET` in the server environment. Set `LOG_INGEST_TEMPLATE_JSON` to a valid ingestion request copied from the current discovery example, with `__EVIDENCE_DIGEST__` as one string value in its application event. That template is required configuration, because the collector's request schema and the application's event schema are different contracts. Do not put secrets or customer data in it.

```ts
import { createHash, randomUUID } from "node:crypto";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const baseURL = "https://api.infrai.cc/v1";
const apiKey = required("INFRAI_API_KEY");
const bucket = required("EVIDENCE_BUCKET");
const template: unknown = JSON.parse(required("LOG_INGEST_TEMPLATE_JSON"));
const marker = "__EVIDENCE_DIGEST__";

function containsMarker(value: unknown): boolean {
  if (value === marker) return true;
  if (Array.isArray(value)) return value.some(containsMarker);
  if (value !== null && typeof value === "object") {
    return Object.values(value).some(containsMarker);
  }
  return false;
}

if (!containsMarker(template)) {
  throw new Error("The ingestion template must contain the digest marker");
}

async function request(send: () => Promise<Response>): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await send();
    const responseBody = await response.text();
    if (response.ok) return responseBody;
    if (response.status !== 429 || attempt === 3) {
      throw new Error(`Request failed (${response.status}): ${responseBody}`);
    }

    const retryAfter = response.headers.get("Retry-After");
    const seconds = retryAfter === null ? NaN : Number(retryAfter);
    const date = retryAfter === null ? NaN : Date.parse(retryAfter);
    const instructedWait = Number.isFinite(seconds)
      ? seconds * 1000
      : Number.isFinite(date) ? date - Date.now() : 0;
    const wait = Math.max(500 * 2 ** attempt, instructedWait, 0);
    await new Promise((resolve) => setTimeout(resolve, wait));
  }
  throw new Error("Retry limit reached");
}

const metadata = await request(() => fetch(
  `${baseURL}/storage/bucket/get/${encodeURIComponent(bucket)}`,
  {
    method: "GET",
    headers: { Authorization: `Bearer ${apiKey}` },
  },
));
const digest = createHash("sha256").update(metadata).digest("hex");
const body = JSON.stringify(template, (_key, value: unknown) =>
  value === marker ? digest : value,
);
const idempotencyKey = randomUUID();
await request(() => fetch(`${baseURL}/logs/ingest`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${apiKey}`,
    "Content-Type": "application/json",
    "Idempotency-Key": idempotencyKey,
  },
  body,
}));
console.log("Evidence marker submitted");
```

There are 4 attempts at most. A rate-limit response honors `Retry-After` and otherwise uses exponential backoff. The write keeps one idempotency key across those attempts. Don't confuse a retry loop with durable delivery. For a durable job retried after process restart, persist the event and its key together before delivery; a new process must reuse that key rather than generate another one.

This code surfaces response errors to its caller. Route those errors to a restricted operational sink, since response bodies also need a data-handling policy. The digest is a correlation marker for these response bytes, not a durable artifact identifier: metadata changes can change it. Keep any retained artifact private or signed-only and use presigned URLs for authorized retrieval. Never forward the API authorization header to a returned presigned URL.

That is the useful seam. Storage contributes evidence to observability without a second credential. It does not make object storage a database branching system, turn a bucket response into a snapshot, or make flag changes and data changes atomic.

## What would change at scale?

For a database-branch-and-release-flag design, Neon or PlanetScale plus LaunchDarkly would mean 2 service signups and 2 sets of service credentials. The application would own the glue mapping a branch or snapshot reference to a flag change and to incident evidence. A shared API key can reduce credential plumbing, but the listed storage operations do not establish database branch or snapshot support. Choose that separate stack when those capabilities are the requirement.

One vendor to trust, one bill, one outage surface: that is the cost of the combined approach.

As volume and responsibility grow, add durable delivery, an application-owned evidence identifier, and an explicit acknowledgment policy before relying on the log as a rollback checkpoint. Decide what happens when evidence submission cannot complete. The safe action depends on the operation; do not silently equate a local console message with remote retention. Keep request identifiers out of metric labels where they would create unbounded cardinality; Prometheus's instrumentation guidance explains why that distinction matters [5].

The selection rule stays small: choose the logging path that preserves enough sanitized evidence to explain a customer incident, satisfies the data boundary, and leaves time to ship weekly. Choose a specialist when the investigation or contractual requirements demand one.

## Further reading

References for evaluating the boundaries and alternatives:

1. [Sentry Logs documentation](https://docs.sentry.io/product/explore/logs/)
2. [Axiom documentation](https://axiom.co/docs)
3. [Better Stack logging documentation](https://betterstack.com/docs/logs/)
4. [GDPR Article 17, right to erasure](https://gdpr-info.eu/art-17-gdpr/)
5. [Prometheus instrumentation best practices](https://prometheus.io/docs/practices/instrumentation/)

If the HTTP logging and storage boundary fits your system, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
