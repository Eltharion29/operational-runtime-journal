# Contract PDF Password Protection: Preserve Signature Evidence Before Customer Email

A contract PDF can look perfect and still be the wrong email attachment. For a one-person developer-tools SaaS that signs contracts server-side, the password protection API approach must preserve evidence about the exact document the customer receives. Rendering another copy just to encrypt it creates another artifact to reconcile.

**Short answer:** Put PDF password encryption behind a server-side API boundary, then release the customer email only after the resulting attachment passes password, content, and signature-policy checks. Bind the release decision to that attachment's digest. In Node.js, keep processing behind a small TypeScript interface; the application owns customer authorization, audit events, and the decision to send.

This note takes an evidence-preservation angle. The decision is fidelity versus render cost: can the existing contract become a protected delivery artifact without rebuilding its layout, and can the signing workflow validate that exact result? ISO 32000-2 is the PDF specification reference. The interface below is proposed application design, not a claim about a service.

## How should an API protect a PDF with a password before customer email?

Start with the contract's identity. Consider a proposed fixture for a developer-tools subscription: contract `agreement-1042`, revision `3`, customer `tenant-27`, and two signature fields. These are example values, not production measurements. The document's approved wording, pagination, signature evidence, and customer association must survive the delivery workflow. An attachment with the right filename isn't sufficient evidence of that.

Protect the artifact.

For this design, password protection means requiring the intended password to open the delivered PDF. A restriction on editing or printing doesn't satisfy that acceptance condition. Keep these requirements separate in the processor contract, even if a tool presents both under a security option. Also distinguish server-side signing from PDF encryption: the former belongs to the agreement and evidence workflow, while the latter controls opening the delivery artifact. Neither should silently substitute for the other.

Treat any transformation after signing as a validation boundary. Don't assume that encrypting an already signed PDF preserves its signature status. Establish the supported processing order with the signing and encryption components, then validate the final result with the intended reader and verifier. If that combination cannot produce the required protected, verifiable artifact, stop the release and resolve the workflow. Sending an apparently signed copy is not an acceptable fallback.

A password is also not customer authorization. Check the requesting tenant before accessing the source contract, and deliver the password through the agreed separate channel. Putting both into the same email defeats that separation.

## The constraint that changes the implementation

The expensive choice is rebuilding a document that already has an approved layout. In this design, a renderer produces the approved contract once. A separate processing stage handles the protection and signing sequence supported by the selected components. That separation makes render cost visible and keeps a delivery retry from automatically becoming another layout operation.

Fidelity comes first for agreement text and signing evidence. A cheaper processing path has no value if it changes a clause, loses a signature field, or sends an earlier revision. Conversely, re-rendering every time an email job retries adds work without proving anything about the attachment. Compare paths using approved fixtures and identical release checks. Record render duration separately from protection and verification duration so the comparison identifies where work actually happens.

For a solo operator, the revenue-per-hour lens favors a narrow application boundary. Outsource the undifferentiated processing when its operating burden exceeds the benefit of owning it; retain the release rules that define customer correctness. The boundary should work with either an isolated worker or a remote processor. A provider change shouldn't require rewriting what counts as a releasable contract.

Ship weekly.

Keep the fixture set small enough to run for every processing change, but include a long agreement, a page break near a signature field, and non-ASCII customer text. These are proposed acceptance cases. No compatibility result or benchmark is implied.

## The smallest release implementation

This example implements the decision around processing. Its injected ports must supply encryption, signature validation, durable audit storage, and email delivery. The final protected bytes become the input to both verification and hashing. The password reference points to secret storage; neither the password nor document contents belong in an audit event.

```ts
import { createHash } from 'node:crypto';

type Contract = {
  id: string;
  revision: number;
  tenantId: string;
  pdf: Uint8Array;
};

type Ports = {
  finalizeProtectedContract(input: {
    pdf: Uint8Array;
    passwordRef: string;
  }): Promise<Uint8Array>;
  verify(input: {
    pdf: Uint8Array;
    passwordRef: string;
    contractId: string;
    revision: number;
  }): Promise<{
    requiresOpenPassword: boolean;
    expectedPasswordOpens: boolean;
    contentMatches: boolean;
    signaturePolicyPasses: boolean;
  }>;
  audit(event: {
    type: 'attachment-approved';
    contractId: string;
    revision: number;
    tenantId: string;
    sha256: string;
  }): Promise<void>;
  send(input: {
    tenantId: string;
    attachment: Uint8Array;
    sha256: string;
  }): Promise<void>;
};

export async function releaseContract(
  contract: Contract,
  authorizedTenantId: string,
  passwordRef: string,
  ports: Ports,
): Promise<string> {
  if (contract.tenantId !== authorizedTenantId) {
    throw new Error('Contract tenant mismatch');
  }

  const attachment = await ports.finalizeProtectedContract({
    pdf: contract.pdf,
    passwordRef,
  });
  const checks = await ports.verify({
    pdf: attachment,
    passwordRef,
    contractId: contract.id,
    revision: contract.revision,
  });
  if (
    !checks.requiresOpenPassword ||
    !checks.expectedPasswordOpens ||
    !checks.contentMatches ||
    !checks.signaturePolicyPasses
  ) {
    throw new Error('Attachment failed release policy');
  }

  const sha256 = createHash('sha256')
    .update(attachment)
    .digest('hex');
  await ports.audit({
    type: 'attachment-approved',
    contractId: contract.id,
    revision: contract.revision,
    tenantId: contract.tenantId,
    sha256,
  });
  await ports.send({
    tenantId: contract.tenantId,
    attachment,
    sha256,
  });
  return sha256;
}
```

The processor name is explicit about finalization. Its implementation must honor the validated signing and encryption order; this interface doesn't claim those operations commute. Likewise, `contentMatches` needs an actual policy. For a fixed template, combine approved text and field expectations with rendered-page comparisons. A visual comparison alone cannot establish the correct revision or acceptable signing evidence.

There is an important limitation: an audit event followed by an email call is not an atomic delivery transaction. If the send succeeds but its response is lost, calling the function again can send another message. The approval event establishes eligibility, not receipt. Keep delivery attempts and acknowledgments distinct; don't label an approved attachment as delivered merely because the audit write succeeded.

## Testing the boundary before a weekly release

Test refusal paths first. A wrong tenant must prevent processing. A missing password requirement, an opening-password failure, altered content, or rejected signature evidence must prevent email delivery. An unavailable audit store must also stop this implementation before the send call. Those checks exercise the release decision rather than merely checking that a processor returned bytes.

Then inspect the attachment.

The proposed acceptance run should open the final bytes with the expected password, attempt opening without it and with an incorrect password, inspect representative pages, and validate the required signature evidence. Exercise readers customers actually use. Agree on supported behavior before accepting a processor; a successful HTTP response cannot stand in for that evidence. Keep the original approved revision available under the retention policy so failed comparisons can be investigated.

For deployment, isolate processing from the web request and set explicit job limits for document size, execution time, and concurrency. Choose values from fixture results and service capacity rather than arbitrary defaults. Record stage durations, digests, revision identifiers, verification outcomes, and delivery attempts. Exclude raw passwords and contract text from routine logs. A queue should distinguish jobs awaiting processing, rejected by verification, approved, and awaiting delivery; collapsing these states makes retries hard to reason about.

## What would change at scale

The next addition would be durable attachment storage and a delivery outbox. Store the verified artifact and its digest once, then let delivery attempts reference that immutable version. Define an idempotency key from contract revision, customer, and delivery purpose. A deliberate resend needs its own policy; otherwise retries and new business actions become indistinguishable.

This adds state and cleanup work (including retention for approved attachments that never get sent). It earns its place when duplicate delivery, repeated processing, or recovery effort becomes material.

The practical choice is the processing path that preserves the approved contract and produces verifiable delivery evidence at an acceptable render cost. That keeps a one-person product focused on shipping features while retaining ownership of the decision that matters here: whether these exact bytes are ready for this customer.

## Sources

References:

- ISO 32000-2, Portable Document Format specification: https://www.iso.org/standard/75839.html
