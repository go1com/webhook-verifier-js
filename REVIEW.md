# webhook-verifier-js review policy

## Overview

Review defects introduced or made newly relevant by the change. For each
finding, name the trigger, affected path, expected behavior, and impact. Cite
tracked evidence. Omit style preferences and unrelated issues.

Use [the active agent guide](AGENTS.md) for local development and check commands.

## Severity

| Tier | Impact | Review effect |
| --- | --- | --- |
| P0 | Critical disclosure, systemic security bypass, or destructive data loss. | Block until fixed. |
| P1 | A protected boundary, core behavior, or supported client contract breaks. | Block until fixed. |
| P2 | Bounded correctness, reliability, compatibility, or test-coverage gap. | Advisory. Explain the impact and next action. |
| P3 | Actionable, low-impact maintainability issue. | Informational. |

Severity describes impact, not certainty. For P0 and P1 findings, cite the
blocking rule ID and describe the required fix.

## Blocking rules

### P0

### P1

- **`signature-authenticity`:** Reject signatures whose HMAC-SHA256 digest does not match the supplied webhook secret and timestamp-payload input. Accepting such a signature allows an untrusted sender to impersonate a webhook sender. Evidence: `src/signature-verifier.ts` and the wrong-secret regression case in `test/signature-verifier.spec.ts`.
- **`signature-freshness`:** Reject signatures older than the configured timestamp tolerance; accepting stale signed requests permits replay of old webhook messages. Evidence: timestamp validation in `src/signature-verifier.ts` and stale timestamp cases in `test/signature-verifier.spec.ts`.

## Verification

- `npm test` runs the Jest tests, including the signature authenticity, timestamp, and version cases. Dependencies must already be installed.
- `npm run build` compiles the TypeScript sources. Dependencies must already be installed.
- These local checks use synthetic test inputs; do not use production webhook secrets or endpoints.
