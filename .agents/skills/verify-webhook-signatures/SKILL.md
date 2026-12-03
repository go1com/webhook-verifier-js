# Draft: Verify webhook signature behavior

Status: draft. This skill is not registered for L3 Behavior Verification and
has not been run or verified. Do not add a `gates.verification.case` entry or
report L3 evidence unless the framework has a reviewed registration for this
repository and the approved service tree includes the selected checks.

## Scope

Use this check to review changes to the incoming webhook signature behavior:
HMAC authenticity, accepted signature version, timestamp freshness, and the
throwing and result-returning public APIs. The owning implementation is
`src/signature-verifier.ts`; existing evidence is in
`test/signature-verifier.spec.ts` and `test/internal/create-signature.spec.ts`.

## Existing local check

The package declares `npm test`, which runs Jest with coverage and in-band
execution. Run it only when dependencies are already available. Do not install
dependencies or use real webhook secrets, payloads, endpoints, or production
systems as part of this check.

The existing tests exercise these assertions:

- A valid signature is accepted with a seconds timestamp and with a
  milliseconds timestamp.
- A signature made with another secret raises `InvalidWebhookSignature`; the
  result-returning API reports `isValid: false` with that error.
- A timestamp older than the configured tolerance raises
  `InvalidWebhookSignatureTimestamp`.
- A signature using a version other than the configured version raises
  `InvalidWebhookSignatureVersion`.
- Custom timestamp tolerance and signature version configuration affect the
  verifier as expected.

## L3 registration boundary

Before running this as framework L3 evidence, a reviewer must register the
repository, exact approved service tree, executable entry point, selected
assertions, inputs, and required toolchain in `dx-automation`. The framework
must support the chosen test runner, and its normal provenance, clean checkout,
and preinstalled toolchain requirements must pass. Until then this document is
a local verification draft only; it is not an authorization to run L3.
