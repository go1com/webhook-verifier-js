# webhook-verifier-js development guide

## Purpose and layout

This package verifies Go1 webhook signatures using HMAC-SHA256, timestamp freshness, and a configurable signature version. The public API is exported from `src/index.ts`.

Main implementation: `src/signature-verifier.ts`

Relevant tests: `test/signature-verifier.spec.ts` and `test/internal/create-signature.spec.ts`

Read [`README.md`](README.md) for package usage and [`REVIEW.md`](REVIEW.md)
before reviewing or changing behavior. Read `EVAL.md` when editing this
service's readiness profile.

## Runtime and local checks

- Supported runtime/tool versions: Node.js 16.x, 18.x, 20.x, 22.x, and 24.x in `.github/workflows/node.js.yml`; `package.json` declares Node.js `>= 0.16.0`.
- Setup prerequisites: Node.js and dependencies installed from the tracked `package-lock.json`; CI uses `npm ci`.
- Build command: `npm run build` (TypeScript compiler).
- Test check: `npm test` runs the Jest suite, including signature validation tests.
- Full local checks: `npm run build`, `npm test`, and `npm run lint` are declared in `package.json`; CI runs the build and test commands.

Only run checks that are available in the local environment. Do not install
dependencies or access real webhook secrets as part of review. Tests generate
synthetic secrets and payloads locally.

## Change boundaries and recovery

The default authority permits bounded workspace edits and declared local
checks. It does not permit reading secrets, production calls, migrations,
pushes, merges, or deploys. Keep signature parsing, timestamp handling,
version checks, and HMAC calculation aligned with the exported API and the
tests under `test/`.

When a check fails, preserve the diagnostic, identify the owning source or
test, and rerun the narrowest safe available check after a correction. If
verification would require credentials, a live service, a destructive action,
or a missing prerequisite, stop and report that limitation. Do not weaken a
check to make a run pass.
