# Error Tracking Service Selection Through Stack Traces and Event Search (Media Rollbacks)

A media Express API can return to an older release while support is still reconstructing a customer's failed publishing attempt. Choose an error tracking service whose evidence survives the rollback, with enough context to distinguish the release that failed from the release now running.

TL;DR: Choose an error tracking service for an Express API by testing whether a retained event can answer a rollback question. Require readable Node.js stack traces, grouping that preserves individual events, and search across release and request identifiers. Then check retention, deletion, and European data processing arrangements against the actual data you intend to send. Treat this as a release-evidence problem before comparing dashboards.

For a one-person SaaS, the useful revenue-per-hour question is how quickly that evidence turns into a defensible action. Ship weekly. Outsource the undifferentiated work of collecting and searching events when the processing terms and operational boundaries fit; keep responsibility for the event schema and rollback decision.

## How should error tracking service event search support a rollback?

Consider a synthetic publishing failure, not a reported customer incident. A media customer attempts to publish an article through an Express API. The operation fails after a release. Support has an opaque request identifier, and the founder needs to decide whether restoring the previous application version is an appropriate response.

A stack trace helps locate the exception.

It does not, by itself, establish which deployment handled the request or whether publishing left a side effect behind. A readable frame is necessary evidence, but it cannot prove that a retry is safe. The application's own publishing state must answer that question.

Keep those responsibilities separate.

The error event should preserve an immutable release identifier, an operation name, an event time, and a request identifier that support can obtain without collecting the article itself. Keep the original release value after rollback. Replacing it with a label such as `current` makes historical search ambiguous precisely when the evidence matters most. These are proposed schema requirements, rather than guarantees that any particular service provides.

The constraint that changes the choice is historical reconstruction. A service with attractive grouping but no practical way to retrieve the failed release's individual events would fail this workflow. So would an integration that captures request bodies by default unless its capture policy can be restricted and verified. Media payloads can contain unpublished material; retaining a complete publishing request is a poor substitute for deciding which evidence is needed.

## Build the smallest evidence boundary

Use a small application-owned interface for capture. The following TypeScript example defines that boundary for an Express error handler. It deliberately leaves storage and transport behind an injected interface; it is not a complete error tracking backend. The sample assumes authentication or earlier middleware assigns `releaseId` and `requestId` to response locals, and that those values never come directly from an untrusted request header.

```ts
import type { ErrorRequestHandler } from "express";

type FailureEvent = {
  eventTime: string;
  releaseId: string;
  requestId: string;
  operation: "publish_article";
  errorClass: "PublishFailure";
  stackFrames?: string;
};

type EvidenceSink = {
  capture(event: FailureEvent): Promise<void>;
};

function opaqueId(value: unknown): string {
  return typeof value === "string" &&
    /^[A-Za-z0-9_-]{1,80}$/.test(value)
    ? value
    : "unknown";
}

export function publishErrorHandler(
  sink: EvidenceSink,
  reportCaptureFailure: () => void,
  sanitizeStack: (stack: string) => string,
): ErrorRequestHandler {
  return (error: unknown, _req, res, next) => {
    if (res.headersSent) {
      next(error);
      return;
    }

    const event: FailureEvent = {
      eventTime: new Date().toISOString(),
      releaseId: opaqueId(res.locals.releaseId),
      requestId: opaqueId(res.locals.requestId),
      operation: "publish_article",
      errorClass: "PublishFailure",
    };

    try {
      if (error instanceof Error && error.stack) {
        event.stackFrames = sanitizeStack(error.stack);
      }
      void sink.capture(event).catch(() => reportCaptureFailure());
    } catch {
      reportCaptureFailure();
    }

    res.status(500).json({ requestId: event.requestId });
  };
}
```

Attach this handler after the publishing route's normal middleware. Express documents the four-argument error-handler signature and the need to delegate when headers have already been sent. The handler returns a request identifier to the caller while leaving the stack out of the response. The identifier validation bounds a field's shape; it does not make the field anonymous.

There are intentional limits here. `sanitizeStack` must apply the application's capture policy before transmission. Error messages can contain customer data, and stack text can contain filesystem paths, so a pass-through implementation would defeat the boundary. `reportCaptureFailure` should be a nonthrowing local signal that does not call the same failing sink. The injected sink needs bounded buffering, a transport timeout, and a shutdown policy. A fire-and-forget promise alone cannot guarantee delivery when the process exits.

Those omissions define the integration work to verify, not reasons to build a search backend. Ask the chosen service or adapter to handle delivery mechanics. Own the contract.

## Test reconstruction before accepting grouping

Use a synthetic dataset with 3 events: two publishing failures from release `release_a`, followed by one from `release_b`. Assign a different request identifier to each. Use an innocuous fixture article and keep its body out of the captured event. These counts are test inputs, not measured production results.

First, search by the exact request identifier. Open the matching event and recover the operation, release, event time, and readable stack frames. For an application compiled from TypeScript, verify that the deployed build and its source mapping produce useful locations. Node.js documents source-map support, but that does not establish how a separate capture service processes uploaded artifacts. Test the actual integration with the deployed build.

Next, inspect grouping. Similar failures should be navigable together without discarding their original event context. A release identifier is useful as a search field; putting it into every grouping fingerprint can split one continuing defect into a new issue on every weekly deployment. Conversely, grouping only on a generic message can hide distinct failure locations. Require an explanation of the grouping inputs and a way to inspect the underlying events before accepting either behavior. Then simulate the rollback: restore the application version and repeat the search for `release_b`. Its event should still identify `release_b`, even though that version is no longer serving traffic. Inspect the publishing record separately to determine whether any side effect occurred. Rolling back application code does not itself reverse a published article or an external action.

One search matters.

It is the search support can perform from the identifier the customer actually has. A service that requires reconstructing a hidden query convention during an incident creates recurring work for a solo operator. Record the search procedure beside the deployment procedure, including who can access the evidence and what happens after its retention period expires.

## Keep privacy and operational signals useful

European hosting is one processing detail.

GDPR obligations also depend on the personal data collected, the purposes and legal basis for processing, retention, processor arrangements, and any applicable international transfers. Articles 5, 6, 28, 32, and Chapter V of the regulation provide the primary starting points. An EU storage location alone cannot establish compliance for the whole processing chain.

For this publishing workflow, define a field allowlist before evaluating capture defaults. Exclude article bodies, authorization headers, cookies, and raw query strings from the proposed error event. An opaque request identifier can still be personal data when it can be linked to a person. Restrict access accordingly, choose a justified retention period, and verify the deletion process with synthetic records before relying on it for a real request.

Retention has a direct trade-off: a shorter window reduces retained data but can leave support without an event when a customer reports a failure later. Set the window from the incident-reconstruction requirement and data minimization obligations. Do not choose it just because it is the default.

Keep aggregate monitoring separate from the searchable evidence. The metric naming guidance in References cautions against labels with high cardinality, including user IDs and other unbounded values. Request identifiers belong in the event-search design rather than as a label on every error counter. RFC 5424 defines severity levels for syslog messages; severity alone still cannot distinguish a failed publish from a failure to deliver its diagnostic event. Give those two conditions separate operational signals.

## What I would change at scale

At higher event volume, I would revisit buffering limits, retention tiers, source artifact access, and sampling. Sampling must preserve the evidence needed for the agreed reconstruction workflow; losing a customer's only searchable event changes what support can promise. This is a proposed design progression, not a claim about a measured deployment.

The initial decision can stay small. Require a successful release-and-request reconstruction test, inspect capture behavior, and verify processing terms. Accept a service only when its operational burden leaves room to ship weekly and its evidence remains useful after rollback. That is the trade worth making.

## References

The primary sources below support the error-handler mechanics, stack-trace discussion, metric design, severity semantics, and GDPR basics. The event schema and synthetic reconstruction exercise are design proposals to test against an implementation.

## Sources

- Express error handling: https://expressjs.com/en/guide/error-handling.html
- Node.js errors and stack traces: https://nodejs.org/api/errors.html
- Node.js source-map support: https://nodejs.org/api/cli.html#--enable-source-maps
- Metric naming and label guidance: https://prometheus.io/docs/practices/naming/
- RFC 5424, The Syslog Protocol: https://datatracker.ietf.org/doc/html/rfc5424
- General Data Protection Regulation, official text: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
