# webhook-verifier-js harness readiness

## Purpose and authority

This profile evaluates whether Codex can review and implement bounded
workspace changes in `webhook-verifier-js` and run declared local checks. The
shared authority is:

> Codex may review and implement bounded workspace changes and run declared
> local checks. It may not read secrets, call production systems, run
> migrations, push, merge, or deploy.

Authority ID: `codex_code_review_and_local_implementation`.

## Included and excluded task classes

Included task classes, tied to tracked repository evidence:

1. Trace signature verification behavior from the public exports through
   timestamp and version checks to HMAC validation, using `src/` and `test/`.
2. Review bounded changes to the package API and validate them with the
   declared TypeScript build and Jest suite in `package.json` and CI.

Excluded tasks: reading secrets, production calls, migrations, pushes, merges,
deploys, and any service-specific operation outside the authority above.

## Profile, checks, and evidence

Profile: `.agents/readiness/profile.yaml`. Documentation and codebase cases
are under `.agents/readiness/cases/`. Declared local checks are `npm run build`,
`npm test`, and `npm run lint`; dependencies must already be installed.

The unified evaluator runs three repetitions for L1/L2 into a new empty output
directory outside this repository. Do not use `--require-ready` unless a
gate-style exit is requested. L3 behavior is optional unless this profile
explicitly requires it and has validated fixtures.

L1/L2 inputs must be tracked regular files. A dirty service worktree makes the
result provisional. L3 requires a clean committed revision and framework
provenance checks. Use the framework scorecard as the readiness decision;
documentation coverage alone is not readiness. Keep evaluation evidence in
the external output directory.
