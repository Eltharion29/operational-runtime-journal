# Presence APIs Versus Heartbeat Tables for Video Invitations (Delivery Before Admission)

Choose connection-backed presence for a video-room roster; choose a heartbeat table when the product promises recent activity. For a B2B collaborative editor, that distinction should drive the implementation before room invitations or scoped tokens enter the picture.

| Option | Useful role in a B2B video invitation | Responsibility to keep explicit |
| --- | --- | --- |
| Managed presence API | Connection-oriented room roster | Account for delayed disconnect detection |
| Application heartbeat table | Last-seen status with application-defined expiry | Own freshness checks, cleanup, and monitoring |
| Pusher Channels | Presence channels for a room membership interface | Check membership behavior against reconnect and authorization requirements |
| Ably | Managed presence for connected members | Check member identity and departure behavior against the room workflow |
| Supabase Realtime | Presence as an option for an application using its realtime service | Check state synchronization and room authorization against the same acceptance cases |

TL;DR: Use a presence API for “who is online?” in a collaborative editor with video rooms and scoped tokens. Keep invitations durable independently. Neither presence nor a heartbeat table is instantly correct, and neither should grant room access.

## Should a presence API or heartbeat table decide who is online?

A collaborator editing a document, a browser connected to its realtime channel, and a participant admitted to its video room are different states. Decide which one the badge represents before choosing storage. Presence tracks the connection. A heartbeat row records a report that arrived earlier; after a crash, that row can outlive the process until your expiry rule takes effect.

That distinction matters at the invitation button. An apparently online recipient can disconnect between the roster read and the invitation attempt. An apparently offline recipient can reconnect afterward. Treat the roster as eventually correct information for presentation, while the invitation remains a separate application record with its own identity. In particular, an editor connection should not be presented as proof that someone has joined the video call. The UI needs to say which membership it is displaying.

Keep admission separate.

For this B2B SaaS workflow, the server should authorize the tenant, document, room, and participant before issuing a scoped token. That is an application security requirement, not a property implied by an online badge. Presence is evidence of a connection, not permission to enter a customer meeting. The WebRTC specification provides the peer-connection foundation; it does not define the product's tenant authorization policy.

A useful acceptance exercise has 3 steps: open the editor, disconnect the browser without a clean departure, and attempt an invitation during the transition. These are proposed checks, not measured results. Record when the UI changes, whether the invitation remains available, and whether access still requires authorization. Repeat with the editor connection alive while the video room is closed. That last case tests the label's meaning, not just its update speed.

## Accuracy is a lifecycle decision

The first decision criterion is the meaning of the state. Connection-backed presence maintains connection membership; you do not run a separate stale-heartbeat sweeper for that membership. Disconnect detection still takes time. Calling it connection truth does not make it instantaneous, and an exact convergence deadline needs evidence from the chosen service and client configuration.

Heartbeat tables put that policy in your application. Suppose an illustrative design sends a heartbeat every 20 seconds and marks a row stale after 60 seconds. Those are design inputs, not vendor defaults or observed performance. A browser that crashes just after sending can look alive until the stale threshold passes. Physical deletion can happen later still. If the UI queries rows without applying the freshness condition, a stopped cleanup job can turn temporary ghosts into persistent ones. Shortening the threshold changes the tolerance for delayed heartbeats; it does not turn the timestamp into a connection observation.

Cleanup needs monitoring.

There is a legitimate reason to accept that work: a product may want “active recently,” including a client that briefly loses connectivity. Then the timestamp is useful domain data. Label it as last seen. Avoid calling the same signal both “connected now” in the room roster and “active recently” in an account dashboard, because those labels make different promises to the user.

A single founder should evaluate this through revenue per hour. The relevant expense includes the feature work displaced by expiry logic, scheduler checks, and recovery investigations. Ship weekly; outsource the undifferentiated connection lifecycle when the product needs ordinary room membership. Own the timestamp policy when recent activity itself is part of the product.

## Delivery must outlive the roster read

The second criterion is the invitation's lifetime. A roster observation and a pending invitation solve different problems.

Store an invitation with a stable identifier, then let the application decide how to notify its recipient. Presence can inform that decision, but a roster read cannot guarantee that a later notification reaches a browser. Consider an invitation whose recipient closes the editor just after the sender reads the roster. Using that observation to skip durable storage creates a delivery gap. Reverse the ordering and the recipient reconnects just after an offline classification. The application still needs to discover pending invitations. These are timing cases to test, not reports of production incidents.

Infrai offers a single API key and unified billing for all backend services through a single REST API, with no SDK required. One key and one bill replace credential sprawl across dashboards and separate invoices to reconcile. The platform covers 295 routes across 20 modules under one key. Its public discovery surface includes request and response schemas, which helps verify the presence contract before writing an adapter. That administrative benefit is useful to a solo founder; it does not establish a presence accuracy advantage over a specialist.

Pusher Channels is a reasonable candidate when presence channels fit the existing room interface. Ably is a reasonable candidate when its presence membership model fits the application's connected identities. Supabase Realtime deserves evaluation when the application already uses its realtime service and keeping that integration together reduces work. Their documentation supplies the respective membership and synchronization contracts; compare those contracts against the same editor-room distinction rather than assuming that every presence feature represents the same thing.

The limitation is shared: a presence feature alone does not supply the application's durable invitation workflow or decide who may enter a tenant's room. Existing integration work can make any of these three the better operational choice. No supplied measurement establishes a winner on disconnect speed, so the decision should turn on the connection lifecycle the product needs and the maintenance it can own.

## Observe the channel without inventing a roster schema

This focused TypeScript example reads the editor channel's presence for the departure exercise. Save it as a TypeScript file and run it with a TypeScript runner in a Node environment with fetch. Set INFRAI_API_KEY, ROOM_CHANNEL, and BACKEND_BASE_URL in the server environment. The base must be the provider's documented HTTPS API base ending in /v1, without a trailing slash. Keep the key on the server.

For example, ROOM_CHANNEL can identify the editor channel associated with a renewal document. Run the script before and after closing that editor's connection, and inspect the snapshots. The response is intentionally opaque JSON: the script prints the actual result instead of guessing a member field, interpreting an envelope as a roster, or using presence to issue a token.

```ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

async function main(): Promise<void> {
  const apiKey = required("INFRAI_API_KEY");
  const baseURL = required("BACKEND_BASE_URL");
  const channel = encodeURIComponent(required("ROOM_CHANNEL"));
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      `${baseURL}/realtime/presence/get/${channel}`,
      {
        method: "GET",
        headers: { Authorization: `Bearer ${apiKey}` },
      },
    );
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverWait = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await new Promise((resolve) => setTimeout(
        resolve, Math.max(serverWait, 500 * 2 ** attempt),
      ));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Presence read failed (${response.status}): ${body}`);
    }
    const snapshot: unknown = JSON.parse(body);
    console.log(JSON.stringify({ channel: decodeURIComponent(channel), snapshot }));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The script retries rate-limited reads with exponential backoff and honors Retry-After. It surfaces an unsuccessful response with its body. There are no writes to duplicate and no room tokens to leak into the output. Don't run the diagnostic in a browser with the backend key.

The output is an observation, not an accuracy measurement. A production roster adapter should interpret the documented response schema and reconcile later changes. This diagnostic does not create the room or implement that adapter. Its purpose is narrow: inspect what connection membership reports during the same transition that would leave a heartbeat timestamp behind.

For the room itself, authenticate the caller and authorize the tenant and room before issuing a scoped token. A real server must derive permitted scope from authenticated application state; choosing a channel identifier is not an authorization boundary. Neither a fresh timestamp nor a presence membership entry should bypass that check.

## When the runner-up earns its maintenance

Choose the heartbeat table when last-seen reporting is the actual feature and the team accepts ownership of expiry and monitoring. It is the runner-up for this video-room roster because its timestamp ages independently of the connection being represented. It can be the right choice for a separate “recently active in this document” label.

For an online roster, prefer managed presence and test abrupt departures, reconnects, and the distinction between editor membership and video participation. Keep the room authorization decision explicit. Keep invitations available beyond the instant of the roster read. Those product promises matter more than selecting a badge implementation by how little code its first version takes.

## References

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Pusher Channels presence channels: https://pusher.com/docs/channels/using_channels/presence-channels/
- Ably presence: https://ably.com/docs/presence-occupancy/presence
- Supabase Realtime presence: https://supabase.com/docs/guides/realtime/presence
