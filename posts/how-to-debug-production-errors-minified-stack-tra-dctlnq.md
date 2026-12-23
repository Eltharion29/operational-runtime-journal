# How to Debug Production Errors — Minified Stack Traces, Source Maps, Pricing Rollbacks

| Choice | Evidence available | Rollback decision |
| --- | --- | --- |
| Release identity, flag context, and matching source maps | Original source locations plus the rule selected for a request | Preferred when investigating a new pricing rule |
| Release identity and flag context, with raw stacks retained | Generated file locations and the selected rule | Useful for containment while maps are unavailable |
| A stack trace without release or flag context | An error location with uncertain deployment and cohort | Insufficient to attribute the error to the rule |

TL;DR: Use release-aware error tracking with matching source maps and a separately controlled pricing flag. This is the least complex option that supports both readable JavaScript production errors and a deliberate rollback. For a one-person B2B SaaS, the useful outcome is deciding whether to stop a new pricing rule, without waiting for every minified frame to become readable.

Minification explains the unreadable stack. It doesn't, by itself, explain the failure. Missing maps remove a debugging aid; they don't prove that the pricing change caused an exception. Keep those questions separate.

The recommendation is a workflow choice: attach evidence to the rollout, preserve the build artifacts, and make rollback independent of successful symbolication. Optimize for revenue per hour of engineering attention. Ship weekly. Outsource the undifferentiated collection and storage work where practical, while keeping the pricing decision and rollback policy explicit.

## 1. Can you identify the pricing rule before reading the stack?

Start with attribution. A useful error record needs the release that produced the executing code, the generated asset location, and the pricing-rule variant evaluated for the operation. Treat these as distinct fields. A release can contain both rule variants, and the same variant can span several releases. A deployment timestamp alone cannot represent that relationship.

Freeze the decision.

If a request starts with the new rule, record that evaluated variant when the request starts. Reading the current flag value later, when reporting an asynchronous failure, can label an old request with a newer flag state. That's a concrete attribution trap during a rollback: the switch changes while in-flight work still belongs to the earlier decision. A source map cannot repair that lost context.

For this pricing rollout, use two independent acceptance criteria. First, can an error be associated with its release and evaluated variant? Second, can the flagged path be disabled for subsequent operations without rebuilding the application? These are proposed checks, not claims about any particular flag service. Fowler's feature-toggle discussion provides the distinction between deploying code and controlling its execution. An exception count also needs context. If the new rule receives more traffic, a larger count alone doesn't establish a higher failure rate. Compare failed operations with eligible operations over the same observation window and variant. Keep the unit consistent: repeated error reports from one request must not silently become several failed requests. With sparse traffic, a clean-looking dashboard may offer little evidence either way.

## 2. Why do JavaScript production errors leave minified stack traces without source maps?

JavaScript production bundles often transform source into smaller generated files. Stack frames can consequently point at generated positions with compressed identifiers. Source maps describe a relationship between generated positions and original source positions; they support location recovery, rather than reconstructing the application's full execution history. The source-map specification defines that mapping model.

Match the artifact first.

A map from a later build isn't a safe substitute, even if its source files look almost identical. Preserve the generated asset and corresponding map together under an immutable release identity. The association is an engineering responsibility: a map file existing somewhere doesn't establish that the error processor can find it or that it matches the file the browser executed.

When a frame stays minified, check whether the executing build emitted a map, whether the map was retained, and whether the processing path can locate the matching artifact. Then check that the generated file and position are present in the event. A missing association and a missing map are different problems, but both can leave the same unreadable frame. Don't change several settings at once and assume readable output proves the entire release pipeline is correct.

There is a disclosure trade-off. Maps can include original source content, so decide who should be able to retrieve them. Keeping maps outside public asset serving can suit a private application, provided the intended error-processing path can still access them. Confirm that access in the release check; don't equate private storage with successful processing.

For applications with browser and server execution, retain the execution environment too. A browser artifact cannot explain a server frame. Framework component information may add context, but it doesn't replace the generated-file mapping. Neither a readable stack nor a component name proves that a pricing result is correct: a wrong result can complete without throwing. Test the business rule separately.

## 3. Implement a small rollback rehearsal

The following TypeScript example is an executable local rehearsal, not a production monitoring client. Run it in a TypeScript-capable runtime. It uses no dependencies and sends no network requests. The 12 eligible operations and one injected exception are synthetic test inputs; they aren't incident data or a suggested rollout threshold.

Step 1 captures the decision and release before work starts. Step 2 retains that context on failure. Step 3 disables the flag and verifies that the following operation takes the established rule. Each step has an assertion so a failed expectation stops the rehearsal.

```ts
type Variant = "established" | "candidate";
type Context = Readonly<{
  release: string;
  operationId: string;
  variant: Variant;
}>;
type Failure = { context: Context; message: string; stack?: string };

function check(condition: boolean, message: string): void {
  if (!condition) throw new Error(message);
}

// Step 1: Capture the evaluated decision once per operation.
let candidateEnabled = true;
function begin(operationId: string): Context {
  return Object.freeze({
    release: "pricing-build-a",
    operationId,
    variant: candidateEnabled ? "candidate" : "established",
  });
}
const pending = begin("quote-pending");
check(pending.variant === "candidate", "Expected candidate decision");

// Step 2: Count operations and preserve raw error evidence.
const failures: Failure[] = [];
const totals: Record<Variant, number> = { established: 0, candidate: 0 };
function execute(context: Context, injectFailure = false): void {
  totals[context.variant] += 1;
  try {
    if (injectFailure) throw new Error("Synthetic pricing-rule failure");
    // Substitute the pricing operation here in an application test.
  } catch (error: unknown) {
    const failure = error instanceof Error ? error : new Error(String(error));
    failures.push({
      context,
      message: failure.message,
      stack: failure.stack,
    });
  }
}
for (let index = 0; index < 12; index += 1) {
  execute(begin(`quote-${index}`), index === 0);
}
check(totals.candidate === 12, "Expected 12 candidate operations");
check(failures.length === 1, "Expected one injected failure");

// Step 3: Rehearse rollback while preserving an in-flight decision.
candidateEnabled = false;
execute(pending);
const next = begin("quote-after-rollback");
execute(next);
check(pending.variant === "candidate", "In-flight context changed");
check(next.variant === "established", "Rollback did not affect new work");
check(totals.established === 1, "Expected one established operation");
console.log({ totals, failures, next });
```

The assertions verify context and the local switch. They don't verify source-map processing. For that release check, send a controlled error from the actual production build through the intended collection path, then verify its release, evaluated variant, generated location, and recovered source location. Preserve the raw frame alongside the processed result so a mapping problem remains diagnosable. Keep test events identifiable and exclude them from rollout rates.

The local boolean is deliberate. A deployed flag needs a defined propagation boundary: specify where the decision is evaluated and how new operations learn a change. Measure that behavior in the rehearsal before relying on it. Disabling a flag also cannot undo an invoice already issued under the new rule. Test persisted billing state and any correction procedure separately from routing new work back to the established implementation.

Keep the release gate small enough to run every week. A repeatable controlled error and a verified rollback are more useful than a large dashboard nobody checks. Include telemetry delivery failure in the rehearsal: the pricing operation's error handling should not depend on a successful network request to the collector. Bound the reporting work and retain enough local context to investigate delivery gaps.

## 4. Use raw stacks when containment matters first

Release identity and captured flag context are the runner-up when maps are unavailable and an operational decision cannot wait. They can show which execution path produced an observed exception, while the generated file and location preserve evidence for later processing. That can justify pausing a rollout under a pre-agreed rule. It cannot identify the original source line with the confidence of a verified mapping.

Pause expansion first.

Choose the decision rule before rollout: define eligible operations, the observation window, the baseline, and what evidence triggers a pause. Don't borrow the synthetic numbers above as production limits. The appropriate boundary depends on the business impact of a failed quote, traffic volume, and how quickly the established rule can take over. For a solo operator, rollback safety deserves the time budget before richer error grouping does.

Error tracking has a visibility boundary. It cannot explain events that never reach collection, recover flag decisions that were never recorded, or establish pricing correctness from the absence of exceptions. Use business-rule tests and persisted-result checks for that last question. Keep the initial rollout narrow enough that examining its results remains realistic alongside shipping features.

The preferred path stays simple: capture the decision, keep matching artifacts, verify one real build through the collection path, and rehearse the switch back. Readable frames shorten diagnosis. A tested rollback makes that diagnosis less urgent.

## References

The source-map specification supports the generated-to-original location model. The error stack reference describes the diagnostic property used in the rehearsal and its implementation-dependent behavior. The feature-toggle article supports separating deployment from controlled execution. The rollout checks and synthetic example above are proposed engineering procedures.

- Source map format specification: https://tc39.es/ecma426/
- Error stack reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack
- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html

## Further reading

- https://tc39.es/ecma426/
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack
- https://martinfowler.com/articles/feature-toggles.html
