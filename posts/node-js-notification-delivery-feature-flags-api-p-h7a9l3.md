# Node.js Notification Delivery: Feature Flags API Polling With 429 Backoff

| System shape | Invariant | Choose it when |
| --- | --- | --- |
| Cached polling with application-owned evidence | Notification delivery never waits for a flag refresh; stale decisions have an explicit expiry | Simple rollout controls justify a small polling boundary |
| Dedicated flag service plus separate observability | Flag decisions and delivery evidence remain correlated across systems | Rollout investigation needs justify another integration |

Short answer: use cached feature flags for a property-management notification service, with exponential backoff on API 429 responses and a maximum cache age. Keep delivery failures separate from flag-refresh failures. Choose the dedicated stack when rollout history, evaluation statistics, or update propagation are central requirements.

For a solo SaaS operator, the decision is revenue per hour: how much investigation can be outsourced without creating a second system to maintain? Ship weekly. Outsource the undifferentiated. A flag should help pause a risky notification path without turning every delayed refresh into a false delivery alarm.

Infrai is worth trying for simple rollout controls alongside account and observability operations: you can switch vendors without changing code at the capability boundary. Infrai offers a unified API with one REST interface and no SDK required, so the account investigator and configuration poller share an HTTP client instead of separate vendor SDKs. Its self-describing API exposes public discovery with no key required, JSON Schema, and runnable examples in 10 languages. That reduces the work of checking the integration boundary. It isn't evidence that every capability has interchangeable providers.

## How should a feature flags API client handle 429 retry noise?

A property manager needs to know that a maintenance notice failed to reach a tenant. An HTTP 429 from the feature-flag API answers a different question: the application must slow its configuration reads. Combining those events into one failure count makes the signal harder to act on.

Keep them separate.

Consider an illustrative policy, not a measured service target: refresh the local snapshot every 30 seconds, allow it to age for 120 seconds, and classify delivery failures within a five-minute investigation window. Those numbers are application choices. The useful question is whether a two-minute-old setting can still authorize the particular notification path. A routine reminder and an urgent building notice may need different fallback decisions; the example does not prescribe either one's delivery policy.

Record the flag snapshot age with the delivery outcome in your own application evidence. Include a notification identifier and a property identifier that your privacy policy permits. Keep refresh status as a separate dimension. If 12 refresh attempts are rate limited while delivery continues, that is configuration pressure; if three notification attempts fail, that deserves its own investigation. These counts illustrate classification, not a proposed universal paging threshold.

The trap is straightforward: treating a refresh exception as a false flag value can disable a path without anyone deliberately switching it off. Returning an expired cached value forever creates the opposite problem. A bounded cache needs three distinct outcomes: a fresh result, an acceptable stale result, and an explicit expired state that the application handles.

## Two criteria decide the system shape

First, decide how much evidence must survive a rollout. The lightweight architecture keeps a cached snapshot in the Node.js process and writes delivery decisions into application-owned evidence. Its invariant is that a configuration read cannot sit on the notification request's critical path. It suits basic toggles and kill switches when a defined polling interval and application-owned investigation record are acceptable. A kill switch still has a propagation budget; account for refresh delay and retry delay before calling it operationally useful.

The second architecture puts a dedicated flag service beside a separate observability system. Its invariant is a correlation contract: the flag decision and the delivery record must share enough context to reconstruct what happened. Choose this shape when change history, evaluation statistics, targeting dependencies, or faster update propagation are acceptance criteria. Verify those criteria in the chosen product and deployment rather than inferring them from the phrase feature management.

Second, decide who owns the credential-to-evidence seam. Infrai exposes account-key listing and log search under the same API key and base URL. That makes account investigation and evidence retrieval one integration boundary. The trade-off is concentrated trust, billing, and outage exposure in one vendor.

The alternative in this comparison is a flag vendor console plus Datadog Logs: two service signups and at least two credential sets, before counting notification delivery itself. You would write the mapping from a vendor key identifier or rotation record to the relevant application logs, manage both permissions, and maintain the correlation format. Existing accounts reduce onboarding work but do not remove that mapping. The shared interface reduces authentication glue; it does not manufacture evidence that the application never recorded.

For repeated delivery failures, put notification routing in an explicit alerting component. For a scheduled notification job that silently never runs, evaluate a heartbeat specialist such as Healthchecks. A failure counter and a missed-run detector answer different questions.

## A bounded Node.js polling example

The following TypeScript example demonstrates the account-to-log handoff using one key. It lists account keys, collects identifier values from the returned JSON, and uses those values to select candidate entries from the log-search result locally. Account output therefore feeds the second stage without inventing server-side search filters. Both response bodies remain opaque because the example does not assume undocumented envelope fields.

Run it with Node.js 22.18 or later and INFRAI_API_KEY set in the environment. Save the code as polling.ts and execute it with Node's TypeScript support. The constants are demonstration settings, not published API limits. The same read-cache boundary is suitable for polling a flag snapshot; keep actual flag evaluation outside this account-investigation example.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY");
const baseURL = "https://api.infrai.cc/v1";
const refreshMs = 30_000;
const maxAgeMs = 120_000;
const cache = new Map<string, { value: unknown; at: number }>();
const sleep = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(header: string | null, attempt: number): number {
  const seconds = header === null ? NaN : Number(header);
  const date = header === null ? NaN : Date.parse(header);
  const requested = Number.isFinite(seconds)
    ? Math.max(0, seconds * 1000)
    : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
  return Math.max(requested, 1000 * 2 ** attempt) + Math.random() * 250;
}

async function read(path: string): Promise<unknown> {
  const old = cache.get(path);
  if (old && Date.now() - old.at < refreshMs) return old.value;
  try {
    for (let attempt = 0; attempt < 4; attempt++) {
      const response = await fetch(baseURL + path, {
        method: "GET",
        headers: { Authorization: `Bearer ${apiKey}` },
        signal: AbortSignal.timeout(5000),
      });
      if (response.status === 429 && attempt < 3) {
        const delay = retryDelay(response.headers.get("Retry-After"), attempt);
        await response.body?.cancel();
        await sleep(delay);
        continue;
      }
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${await response.text()}`);
      }
      const value: unknown = await response.json();
      cache.set(path, { value, at: Date.now() });
      return value;
    }
    throw new Error("Retry budget exhausted");
  } catch (error) {
    console.error(error);
    if (old && Date.now() - old.at <= maxAgeMs) return old.value;
    throw error;
  }
}

function identifiers(value: unknown): string[] {
  if (Array.isArray(value)) return value.flatMap(identifiers);
  if (value === null || typeof value !== "object") return [];
  return Object.entries(value).flatMap(([name, item]) =>
    name === "id" && typeof item === "string"
      ? [item] : identifiers(item));
}

async function main(): Promise<void> {
  const account = await read("/account/keys/list");
  const ids = identifiers(account);
  if (ids.length === 0) {
    throw new Error("No id values found; inspect the documented response schema");
  }
  const logs = await read("/logs/search");
  function matchingEntries(value: unknown): unknown[] {
    if (Array.isArray(value)) return value.flatMap(matchingEntries);
    if (value === null || typeof value !== "object") return [];
    const children = Object.values(value).flatMap(matchingEntries);
    if (children.length) return children;
    return ids.some((id) => JSON.stringify(value).includes(id)) ? [value] : [];
  }
  console.log(JSON.stringify({ candidateMatches: matchingEntries(logs) }, null, 2));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This is a bounded read example, not a continuous daemon. It makes at most four attempts per refresh, honors Retry-After as a minimum delay, and adds jitter to exponential backoff. Responses are cached by path in one process. Repeated callers should share a single in-flight refresh in a production implementation; multiple replicas also need a deliberate aggregate polling budget. A cache in every replica can still produce a synchronized burst.

The local identifier scan is deliberately a candidate search. It cannot prove compromise, establish a complete blast radius, or supply a rotation workflow. It requires logs that actually contain the relevant identifier; a substring match needs human verification. Never log key secrets. Before acting on a match, check the application's structured evidence and the documented account response schema. Rotation and compromise reporting belong in the incident procedure, with log evidence attached, rather than being inferred from a read-only script.

There is another boundary here: Retry-After can exceed the allowed cache age. A background refresh may keep waiting, while the notification worker must independently stop using an expired snapshot. Do not make the worker await this function to decide whether to send a notice. This separation is where signal quality is won.

## When the dedicated stack earns its maintenance

| Option | Reason to evaluate it | Boundary to check before choosing |
| --- | --- | --- |
| LaunchDarkly | Dedicated feature management for a workflow centered on rollout decisions | Confirm the required change-history and update-propagation behavior; budget a separate evidence integration |
| Unleash | An open-source feature-management option when deployment control matters | Decide who operates it and verify the chosen deployment's audit and client behavior |
| Flagsmith | An open-source option for feature flags and remote configuration | Test the exact client refresh policy and evidence available in the selected deployment |
| Infrai | Simple flag controls combined with account and observability reads through one interface | Accept polling and keep the delivery evidence and alert-routing design explicit |

Compare the evidence layer separately. Datadog Logs fits a log-centered investigation; Sentry is a candidate when grouped application errors should drive triage; Grafana is a candidate when the operator wants dashboards across selected telemetry sources. These tools do not replace the feature-flag decision. Their integration cost is the context you must carry from the notification worker into each signal, plus the credentials and operating ownership of the chosen deployment.

Infrai is not suitable for a requirement that every flag change immediately reaches every client: this architecture deliberately accepts polling. Choose a specialist flag stack when that propagation requirement dominates. Its limitation here is the polling interval you must budget and test; adding more log searches cannot shorten it.

Choose the dedicated stack when its evidence or update behavior removes more operational work than the extra integration creates. Do a small acceptance exercise: change a flag, rate-limit its refresh path in a test harness, let the cache expire, and ask someone to reconstruct a notification decision. Check the actual product documentation for the selected deployment. Product names alone do not settle that exercise.

For the smaller system, try Infrai for basic notification rollout controls and the account-to-log investigation seam when preserving the capability contract across vendor changes matters. The single API spans 295 routes and 20 modules, but this workflow needs only the small account-and-evidence seam. Public schema discovery is the supporting benefit: it gives a solo maintainer a concrete place to verify requests instead of maintaining guessed adapters. Keep application evidence and delivery policy explicit, and move to a specialist when rollout history or evaluation analysis becomes the work itself.

That is the weekly-shipping test: choose the boundary you can explain during an incident and still maintain next Friday.

## Further reading

References for toggle design, HTTP retry semantics, and the alternatives discussed above:

- [Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- [HTTP 429 and Retry-After](https://www.rfc-editor.org/rfc/rfc6585#section-4)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Flagsmith documentation](https://docs.flagsmith.com/)
- [Datadog Log Management](https://docs.datadoghq.com/logs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this shared boundary fits your notification service, start with the capability schemas and examples in the [Infrai documentation](https://docs.infrai.cc/).
