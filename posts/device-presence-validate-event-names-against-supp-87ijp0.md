# Device Presence: Validate Event Names Against Supported Types During Startup

Read the supported event types during boot, compare them with the constants your device dashboard publishes, and refuse to accept traffic if any name is absent. Keep those constants in one module. A misspelled event name can leave subscribers silent without producing an error, so discovering the mismatch during deployment is much easier than discovering it through a dashboard that looks quiet.

TL;DR: Validate event names before starting the HTTP listener. Then treat presence freshness as a separate decision: a valid event name alone cannot establish that a device is still connected.

For a one-person developer-tools SaaS, the useful measure is revenue per hour of founder attention. Ship weekly. Outsource the undifferentiated. A small startup assertion earns its place because it removes one specific ambiguity from device-status support: whether the publisher and subscriber even agree on the event vocabulary.

## What does a quiet device dashboard actually mean?

A quiet dashboard is ambiguous. The device might be idle. Its last status might be old. Or the publisher might be sending a name nobody subscribes to. The supported-types check addresses that last case; it doesn't measure device reachability.

That distinction changes the implementation. An event name is a contract between the publishing application and the delivery system. Presence is an interpretation of observations over time. Combining both into one green indicator invites a subtle mistake: treating successful startup validation as evidence that the displayed device state is current. Keep the contract result at the deployment boundary and keep freshness visible beside each device. The former decides whether the application starts; the latter helps the dashboard explain what it knows.

Use explicit states.

For an illustrative dashboard, a device record could contain a device identifier, the last observed status, and the observation time. Those are application fields, not a vendor payload specification. If the freshness policy expires, display an unknown or stale state instead of carrying the last green badge forward indefinitely. Choose the expiry window from the device reporting contract; there is no universal timeout that turns missing messages into proof of disconnection.

The concrete constraint here is presence accuracy. Reducing a deployment's time to green matters less than refusing to show an unjustified green device badge. That makes a startup gate useful, but deliberately narrow.

## How should middleware validate event names against supported types at startup?

Use the same exported constants for validation and publishing. Comparing a second handwritten list only creates another place to misspell a name. Validate the complete set before mounting traffic-handling code, and report all missing names together so one deployment failure produces one actionable correction.

The following TypeScript example isolates that gate in an Express application. It assumes Express and its TypeScript types are installed. Set `EVENT_TYPES_URL` to the service's event-types endpoint, using the verified path `/v1/realtime/event/types`, and supply `INFRAI_API_KEY` through the environment. The request is a read, so retries do not duplicate writes. The response decoder uses an explicit field path rather than inventing a response envelope: configure `EVENT_TYPES_ARRAY_PATH` as a JSON array of property names leading to the catalog array, and `EVENT_TYPE_NAME_FIELD` as the property containing each name. For a root array of strings, use an empty path array and omit the name field. Select those settings from the current response schema before deployment; they are adapter configuration, not asserted service fields.

The two event names below are illustrative application constants, not a claim that a particular service accepts them. Replace them with your publisher's actual supported vocabulary. Run the file with a TypeScript-capable runtime, such as Node.js 22.18 or later with type stripping.

Configuration is explicit.

```ts
import express from "express";

// Export these from the shared event-name module in the application.
export const EVENTS = {
  status: "device.status",
  heartbeat: "device.heartbeat",
} as const;

async function readBootCatalog(): Promise<Set<string>> {
  const endpoint = process.env.EVENT_TYPES_URL;
  const key = process.env.INFRAI_API_KEY;
  const pathConfig = process.env.EVENT_TYPES_ARRAY_PATH;
  if (!endpoint || !key || !pathConfig) {
    throw new Error("Missing catalog URL, API key, or response array path");
  }
  const url = new URL(endpoint);
  if (url.protocol !== "https:" ||
      url.pathname !== "/v1/realtime/event/types") {
    throw new Error("Use the HTTPS supported-event-types endpoint");
  }
  const path: unknown = JSON.parse(pathConfig);
  if (!Array.isArray(path) || !path.every((part) => typeof part === "string")) {
    throw new Error("Catalog array path must be a JSON array of property names");
  }
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.body?.cancel();
      await new Promise((resolve) => setTimeout(resolve,
        Math.max(delay, 500 * 2 ** attempt)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Catalog HTTP ${response.status}: ${await response.text()}`);
    }
    let value: unknown = await response.json();
    for (const part of path as string[]) {
      if (value === null || typeof value !== "object") {
        throw new Error("Catalog array path does not match response");
      }
      value = (value as Record<string, unknown>)[part];
    }
    if (!Array.isArray(value)) throw new Error("Catalog value is not an array");
    const field = process.env.EVENT_TYPE_NAME_FIELD;
    const names: unknown[] = value.map((entry: unknown) => {
      if (!field) return entry;
      return entry !== null && typeof entry === "object"
        ? (entry as Record<string, unknown>)[field] : undefined;
    });
    if (!names.every((name) => typeof name === "string")) {
      throw new Error("Catalog entries do not match configured name field");
    }
    return new Set(names as string[]);
  }
  throw new Error("Catalog retry budget exhausted");
}

async function main(): Promise<void> {
  const supported = await readBootCatalog();
  const missing = Object.values(EVENTS).filter(
    (name) => !supported.has(name),
  );
  if (missing.length > 0) {
    throw new Error(`Unsupported application event names: ${missing.join(", ")}`);
  }

  const app = express();
  app.use((_req, _res, next) => {
    // Reached only after the startup contract has passed.
    next();
  });
  const server = app.listen(3000);
  server.on("error", (error: Error) => {
    console.error(error.message);
    process.exitCode = 1;
  });
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

No listener opens when the catalog is missing, malformed, or incompatible. This example demonstrates the startup assertion and middleware ordering; it does not publish messages or implement device presence. A production publisher imports `EVENTS` instead of repeating string literals.

Fail before listening.

Keep the network read out of request middleware. A catalog lookup on every device update would move a deployment check into the live request path and introduce another dependency into each request. Read once for each process launch, assert once, and let middleware handle request-specific concerns.

One trap remains: a valid but old catalog can pass an assertion that only reads a saved deployment artifact. Fetch the catalog during boot, as above, rather than reusing an environment variable left over from last week's deployment. When catalog retrieval cannot complete, fail this candidate deployment visibly. Preserving the previous healthy deployment is a rollout decision, separate from letting an unvalidated process accept traffic. The retry loop makes four attempts at most, honors Retry-After, and adds exponential backoff; the rollout controller should also impose an overall startup deadline. That deadline belongs to deployment policy because waiting for a throttled catalog and deciding whether the previous release should keep serving are separate responsibilities.

## Compare the contract work before choosing transport

Infrai combines a plain REST API with one key, one wallet, one bill. Anything that can send an HTTP request can call it, with no SDK to install or client library version to maintain. The single API key and consolidated billing span 295 routes across 20 modules; for a founder adding services alongside the dashboard, this reduces credential management and invoice reconciliation. Its self-describing API also provides public discovery with request and response schemas for configuring the catalog decoder. These integration conveniences do not establish presence freshness by themselves.

Three other real options deserve evaluation. The comparison below sets engineering selection criteria rather than claiming measured differences in accuracy, latency, or uptime.

| Option | Reason to evaluate it for this dashboard | Work to establish before choosing it |
| --- | --- | --- |
| Ably | Its presence documentation gives a concrete starting point for evaluating membership behavior. | Check how its presence model maps to device identity, and whether the application still needs a separate last-observed timestamp. |
| Pusher Channels | Its presence-channel documentation offers another membership model to assess for live dashboard viewers and devices. | Decide which participant the membership represents. Viewer membership cannot, by itself, establish that a device is reporting. |
| Socket.IO | Its event and disconnection documentation is useful when the application needs to own more of the connection behavior. | Budget implementation and verification work for event contracts, reconnect handling, and device-state interpretation. |

Do not assume these options expose the same supported-event catalog. If the chosen transport leaves event names to the application, validate against an application-owned contract shared with subscribers. A list copied from the publisher into another publisher file proves little. The useful check compares the publisher's vocabulary with an independently maintained delivery or subscriber contract.

For a solo founder, that is the real trade-off. A managed interface can reduce integration work, while owning more connection behavior can make unusual device requirements easier to express. Choose according to the presence evidence the dashboard needs and the maintenance time the business can sustain. Price is not needed to settle that question.

## What I would change at scale

Keep the startup assertion. Add a release check that compares the publisher constants with the contract used by subscribers, so vocabulary changes can be reviewed before rollout. Treat a rename as a compatibility change, especially while old device software and new dashboard code coexist.

Then verify presence independently. Exercise an idle device, a lost connection, and a reconnect; inspect the badge and its observation time in each case. These are proposed acceptance checks, not reported benchmark results. Passing the name assertion should never be the acceptance criterion for a current device-presence indicator.

Scale makes the vocabulary check more valuable, but it also makes its limits easier to overlook. It catches an unsupported name before traffic starts. It cannot promise delivery or prove that a device is online. Keep those claims separate, and the dashboard can explain uncertainty without sending the founder into a transport debugging session every time a device goes quiet.

## References

The startup example uses an explicitly configured catalog decoder, rather than assuming an undocumented response envelope. The sources below provide the Express lifecycle and alternative event, presence, and disconnection concepts needed to assess the integration boundary.

## Further reading

- Express application API, including middleware and listening: https://expressjs.com/en/4x/api.html
- Node.js TypeScript support: https://nodejs.org/api/typescript.html
- Ably presence documentation: https://ably.com/docs/presence-occupancy/presence
- Pusher Channels presence documentation: https://pusher.com/docs/channels/using_channels/presence-channels/
- Socket.IO event emission: https://socket.io/docs/v4/emitting-events/
- Socket.IO disconnection behavior: https://socket.io/docs/v4/tutorial/handling-disconnections
- W3C WebRTC specification, for evaluating a different connection architecture: https://www.w3.org/TR/webrtc/
