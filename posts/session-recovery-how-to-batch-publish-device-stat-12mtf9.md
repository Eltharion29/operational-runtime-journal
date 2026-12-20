# Session Recovery: How to Batch Publish Device Status for a Poll Dashboard

A session poll can keep receiving device reports while the presenter's dashboard is disconnected. That changes the implementation choice: collect reports through the application API, publish a batch on an interval, and keep last-seen in the database. The returning dashboard needs an authoritative snapshot before it resumes live updates.

**Short answer:** give one dashboard channel a batched stream of device status, and give reconnecting clients a database snapshot with a revision. Persist the answer to “when did this device go quiet?” separately. Treat transport as a notification path.

For a one-person developer-tools SaaS, the revenue-per-hour question is how much recovery machinery deserves to compete with the next feature. Ship weekly; outsource the undifferentiated delivery work. Keep the application's recovery rules explicit.

## How should device status reach one dashboard channel after reconnecting?

Consider three reporting devices: presenter-laptop, audience-tablet, and demo-terminal. These are example identifiers, not a customer deployment. Devices send status through the normal application API; they do not need to subscribe to the dashboard channel. The poll UI subscribes. Its job is to show current device status alongside voting activity without interpreting a dashboard disconnect as a device disappearing.

Separate those clocks.

Last-seen records when the application accepted a device report. A channel connection describes the dashboard's transport. Neither establishes that a vote was committed. Store votes under their own application rules, and never reconstruct a poll total by counting status notifications. Otherwise, a retried report or repeated notification can quietly become an extra vote. That is a concrete failure mode worth preventing before adding animation to the results screen.

The constraint that changes the choice is the recovery boundary. A dashboard that needs current status can replace its view with a snapshot. A product that promises an audit of every transition needs an event log as well. This implementation takes the first contract. Backfill means replacing current state, not manufacturing history that was never retained.

Put a small adapter between the application batch and the delivery provider. Swapping the provider behind that capability leaves the report handler and dashboard reducer unchanged; the adapter absorbs request shapes and authentication. This is an application design rule, not a claim that competing realtime APIs are interchangeable.

## 2. Build the smallest durable publication-to-storage handoff

The TypeScript below is a single-process integration harness. Run it as a TypeScript file in a runtime supporting TypeScript execution and `node:sqlite`. It uses SQLite for accepted device state and a pending batch. An authenticated application middleware would call `acceptReport` after validating the device's session membership; the fixture calls it directly. Its identifiers, statuses, revision, and interval are application choices, not provider fields or performance measurements.

Configure `INFRAI_API_KEY` and `SERVICE_BASE_URL` with the service key and documented HTTPS v1 base URL. Supply two JSON templates copied from the selected capabilities' request schemas. `PUBLISH_TEMPLATE` targets one dashboard channel and contains the JSON string `$BATCH` where the application message belongs. `BUCKET_TEMPLATE` contains `$BUCKET` where the bucket name belongs. Keep bucket access private or signed-only. The placeholders are local template markers, not API parameters. Validate both configured bodies against the published schemas before using a real session.

Why templates? A verified route does not establish its request fields. This keeps those fields in checked configuration rather than guessing a channel, messages, or token property in source code. The harness is runnable with that configuration; it does not implement a browser subscription or a media room.

The publication response feeds a stable bucket-name suffix. Both requests use the same key and base URL. The database persists the publication receipt and selected bucket before attempting storage provisioning, so a later retry reuses the same request body. This is the seam being exercised: one capability's output becomes the next capability's input.

```ts
import { DatabaseSync } from "node:sqlite";
import { createHash, randomUUID } from "node:crypto";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing configuration: ${name}`);
  return value;
}
const base = required("SERVICE_BASE_URL").replace(/\/$/, "");
if (!base.startsWith("https://")) throw new Error("HTTPS is required");
const key = required("INFRAI_API_KEY");
const publishTemplate = required("PUBLISH_TEMPLATE");
const bucketTemplate = required("BUCKET_TEMPLATE");
const db = new DatabaseSync("poll-status.sqlite");
db.exec(`
  CREATE TABLE IF NOT EXISTS reports (id TEXT PRIMARY KEY);
  CREATE TABLE IF NOT EXISTS clock (id INTEGER PRIMARY KEY, revision INTEGER);
  INSERT OR IGNORE INTO clock VALUES (1, 0);
  CREATE TABLE IF NOT EXISTS devices (
    id TEXT PRIMARY KEY, status TEXT, last_seen TEXT
  );
  CREATE TABLE IF NOT EXISTS outbox (
    id TEXT PRIMARY KEY, payload TEXT, receipt TEXT, bucket TEXT
  );
`);

function acceptReport(id: string, device: string, status: string) {
  db.exec("BEGIN IMMEDIATE");
  try {
    const added = db.prepare("INSERT OR IGNORE INTO reports VALUES (?)").run(id);
    if (Number(added.changes) > 0) {
      db.exec("UPDATE clock SET revision = revision + 1 WHERE id = 1");
      db.prepare(`INSERT INTO devices VALUES (?, ?, ?)
        ON CONFLICT(id) DO UPDATE SET status = excluded.status,
          last_seen = excluded.last_seen
      `).run(device, status, new Date().toISOString());
    }
    db.exec("COMMIT");
  } catch (error) {
    db.exec("ROLLBACK");
    throw error;
  }
}

function snapshot() {
  db.exec("BEGIN");
  try {
    const clock = db.prepare("SELECT revision FROM clock WHERE id = 1").get();
    const devices = db.prepare("SELECT * FROM devices ORDER BY id").all();
    const result = { revision: clock?.revision, devices };
    db.exec("COMMIT");
    return result;
  } catch (error) {
    db.exec("ROLLBACK");
    throw error;
  }
}

function render(template: string, marker: string, value: unknown): string {
  const token = JSON.stringify(marker);
  if (!template.includes(token)) throw new Error(`Missing ${marker} marker`);
  const rendered = template.split(token).join(JSON.stringify(value));
  JSON.parse(rendered);
  return rendered;
}

async function post(path: string, body: string, id: string): Promise<string> {
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch(`${base}${path}`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${key}`,
        "Content-Type": "application/json",
        "Idempotency-Key": id
      },
      body
    });
    const result = await response.text();
    if (response.status === 429 && attempt < 4) {
      const retry = response.headers.get("Retry-After");
      const seconds = retry === null ? NaN : Number(retry);
      const retryMs = Number.isFinite(seconds)
        ? seconds * 1000
        : retry === null ? 0 : Date.parse(retry) - Date.now();
      const delay = Math.max(
        250 * 2 ** attempt, Number.isFinite(retryMs) ? retryMs : 0
      );
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`Request failed (${response.status}): ${result}`);
    return result;
  }
  throw new Error("Retry budget exhausted");
}

type Pending = {
  id: string; payload: string; receipt: string | null; bucket: string | null;
};
async function flush() {
  let batch = db.prepare("SELECT * FROM outbox LIMIT 1").get() as Pending | undefined;
  if (!batch) {
    batch = { id: randomUUID(), payload: JSON.stringify(snapshot()), receipt: null, bucket: null };
    db.prepare("INSERT INTO outbox VALUES (?, ?, NULL, NULL)").run(batch.id, batch.payload);
  }
  if (batch.receipt === null) {
    batch.receipt = await post(
      "/realtime/publish/batch",
      render(publishTemplate, "$BATCH", JSON.parse(batch.payload)),
      `publish-${batch.id}`
    );
    const suffix = createHash("sha256").update(batch.receipt).digest("hex").slice(0, 16);
    batch.bucket = `poll-${suffix}`;
    db.prepare("UPDATE outbox SET receipt = ?, bucket = ? WHERE id = ?")
      .run(batch.receipt, batch.bucket, batch.id);
  }
  await post(
    "/storage/bucket/create",
    render(bucketTemplate, "$BUCKET", batch.bucket),
    `bucket-${batch.id}`
  );
  db.prepare("DELETE FROM outbox WHERE id = ?").run(batch.id);
}

acceptReport("fixture-1", "presenter-laptop", "ready");
acceptReport("fixture-2", "audience-tablet", "ready");
acceptReport("fixture-3", "demo-terminal", "idle");
console.log(snapshot());
async function run() {
  for (;;) {
    try { await flush(); } catch (error) { console.error(error); }
    await new Promise(resolve => setTimeout(resolve, 1000));
  }
}
void run();
```

Check the boundaries.

On a fresh database, the fixture reaches revision 3. Run it again against that database: the same report IDs must not advance the revision. If a publication attempt fails, its pending batch ID must survive. If storage provisioning fails after the receipt was persisted, the next attempt must reuse the recorded bucket name. These are acceptance criteria, not reported test results.

Both writes reuse a client-supplied idempotency key. Check the selected capabilities' idempotency declarations before relying on server deduplication; a platform convention does not establish every operation's behavior. Keep retries within the documented deduplication window. Also distinguish HTTP acceptance from any application-level success fields required by the selected response schema before deploying the adapter.

Creating a bucket provisions a destination; it does not upload a session archive. Retain the artefact in application custody until the storage writer confirms its object write. Distribute private access with presigned URLs, without attaching the service Authorization header to those URLs.

## 3. Backfill before trusting the live view

Disconnect the dashboard, accept another report, then reconnect and fetch a snapshot. The new last-seen must appear even if no intervening notifications reached that dashboard. That test matters more than a screenshot of fast updates.

Use the same snapshot function for initial load and backfill. Buffer live batches while fetching it, install the snapshot, then apply only batches with a newer application revision. This example publishes complete device state, so the dashboard can replace its map with the newest complete batch. Incremental deltas would need per-device revisions and a gap policy. Do not quietly change one contract into the other.

The example coalesces intermediate status transitions on purpose. It also deduplicates IDs without ordering reports from an individual device. If an old status can arrive after a newer one, add a device sequence and reject regressions. Neither change should affect the rule that the database answers when a device last reported. Consider the boundary carefully: a tablet can submit a ready report, lose connectivity, and later retry that same report while the dashboard reconnects independently. Deduplication prevents the retry from advancing application state, while snapshot backfill lets the dashboard learn the state it missed. A new report ID on an old device state is a different problem; the application needs a device sequence to recognize that regression. Keeping those responsibilities separate makes the reconnect acceptance test specific enough to fail for the right reason. It also explains the trade-off: coalescing reduces notification work, but discards intermediate transitions that an audit product would have to retain.

Don't infer votes.

Keep authorization on both paths. Channel subscription must not imply permission to fetch another session's snapshot. Device credentials must not grant access to session artefacts. This single-session harness needs session-scoped rows, revisions, outbox entries, and access checks before serving multiple sessions.

## 4. What I would change at scale

Provision one bucket at session setup and persist its identity. The harness provisions from each publication receipt to expose the capability handoff; that is the wrong bucket lifecycle for a production status stream. Room-token issuance also belongs to session setup if the poll includes a media room.

Infrai puts room tokens and object storage behind one key and a common REST API; plain HTTP needs no SDK for the two calls in this harness. That means one request wrapper can handle authentication, retry timing, and error reporting on both sides of the handoff. Public schema-bearing discovery helps maintain the templates. The documented breadth is 295 routes across 20 modules; this workflow needs only two. Session artefacts can land in a bucket the application controls, with retention set by the product. A LiveKit or Daily plus Amazon S3 arrangement crosses two provider accounts and two credential systems, with application glue linking session identity, room authorization, bucket keys, and archive completion. One vendor to trust, one bill, and one outage surface is the combined approach's trade-off.

Keep setup separate.

Move the outbox to the production database and publish only when the accepted revision changes. The harness stages another complete snapshot after each successful flush, even without new reports. That is inspectable but wasteful. Multiple workers also need a claim or lease on pending batches; the example does not provide distributed coordination. Keep deduplication IDs long enough for the application's retry policy, then prune them deliberately.

Choose transport by the recovery responsibility it removes. Compare these actual options against the same reconnect test rather than assuming that a vendor name establishes a retention guarantee.

| Option | Useful fit for the session | Boundary to evaluate |
| --- | --- | --- |
| Ably | Managed message delivery with documented connection recovery | Check recovery conditions against the required disconnect interval; retain authoritative poll state |
| Pusher Channels | Channel-based broadcast for a status dashboard | Keep snapshot backfill explicit in this design; verify any additional history requirement separately |
| Socket.IO | An application-controlled realtime server with documented connection-state recovery | Operate the server and check recovery support for the chosen adapter |

LiveKit and Daily belong in a separate media-room decision. A room provider's suitability does not establish a device-status backfill contract. Amazon S3 belongs on the storage side, where private objects and presigned access matter. These products serve different layers.

The revenue-per-hour decision stays concrete: outsource transport when it protects feature time, retain snapshot and report deduplication as application logic, and introduce an event log when the product promises transition history. That leaves a weekly deliverable you can inspect: the dashboard returns to correct current state during a live poll.

## References

The recovery references below describe provider-specific behavior, not universal guarantees. Check the documented conditions against the session's recovery contract before selecting an adapter. The SQLite reference covers the persistence interface used in the harness; the storage reference covers private access through presigned URLs.

## Sources

- [Ably connection states and recovery](https://ably.com/docs/connect/states)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Socket.IO connection-state recovery](https://socket.io/docs/v4/connection-state-recovery)
- [LiveKit documentation](https://docs.livekit.io/)
- [Daily documentation](https://docs.daily.co/)
- [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Node.js SQLite API](https://nodejs.org/api/sqlite.html)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
