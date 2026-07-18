# Proof of done: ci/add-workflow

## Claim

`.github/workflows/ci.yml` runs the repo's real gate commands (`npm ci` -> `npm run
typecheck` -> `npm test`) on push/PR to `main`, mirroring event-bridge's CI pattern
(checkout -> setup-node -> install -> typecheck -> test), no deploy step.

## Green run

Command: `npm ci && npm run typecheck && npm test` (the same commands the workflow's
steps execute, run locally against the branch)

```
> github-mcp-worker@1.2.0 typecheck
> tsc --noEmit

> github-mcp-worker@1.2.0 test
> vitest run

 RUN  v4.1.2
 Test Files  2 passed (2)
      Tests  32 passed (32)
```

Exit: 0 (typecheck), 0 (test)

Verdict: PASS

## Negative control

Injected a deliberate type error into `src/lib/slug.ts`:

```
const __badType: number = 'not-a-number';
```

Command: `npm run typecheck`

```
src/lib/slug.ts(30,7): error TS2322: Type 'string' is not assignable to type 'number'.
```

Verdict: RED (as expected, proving the gate command actually catches a regression)

Reverted via `git checkout -- src/lib/slug.ts`, re-ran `npm run typecheck && npm test`:
both green again (0 exit, 32/32 tests passed). Working tree clean after restore.

## Reproduce

```
npm ci
npm run typecheck
npm test
```

The PR's own CI run (this branch pushed to GitHub, workflow triggers on
`pull_request`) is the live end-to-end confirmation that the workflow file itself
is wired correctly; the run link is recorded in the PR description once green.
