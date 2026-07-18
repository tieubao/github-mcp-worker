# Proof of done: chore/safe-dep-bumps

## Claim

`npm ci && npm run typecheck && npm test` stay green, and `npx wrangler deploy
--dry-run` still succeeds, after bumping `wrangler` 4.77.0 -> 4.107.0 (latest 4.x that
still targets `@cloudflare/workers-types` v4, see Deviation below), `vitest` 4.1.2 ->
4.1.10, and `zod` ^4.0.0 -> 4.4.3. `agents` and `@cloudflare/workers-types`' major stay
untouched (Han-gated).

## Deviation from the literal instruction

Wrangler's true npm "latest 4.x" is 4.112.0, but wrangler >=4.108.0 declares a peer on
`@cloudflare/workers-types@^5.x`, which collides with the explicit gate "do NOT touch
`@cloudflare/workers-types` (4->5)". `npm install wrangler@4.112.0 ...` failed with
ERESOLVE for exactly that reason (see run below). Bisected wrangler's peer requirement
release-by-release: 4.105.0 still peers on workers-types `^4.20260625.1`; 4.106.0 on
`^4.20260630.1`; 4.107.0 on `^4.20260701.1`; 4.108.0 flips to `^5.20260706.1`. Picked
4.107.0, the last wrangler 4.x release that stays inside the workers-types v4 line, and
bumped `@cloudflare/workers-types` to 4.20260702.1 (still v4, a patch/date bump, not the
gated major) as the minimum companion needed to satisfy that peer. This keeps the
Han-gated majors (agents 0.8.x, workers-types v4) untouched while still landing the
newest wrangler that respects that gate.

## Green run

Command: `npm ci && npm run typecheck && npm test`

```
> github-mcp-worker@1.2.0 typecheck
> tsc --noEmit

> github-mcp-worker@1.2.0 test
> vitest run

 RUN  v4.1.10
 Test Files  2 passed (2)
      Tests  32 passed (32)
```

Exit: 0 (typecheck), 0 (test)

Command: `npx wrangler deploy --dry-run`

```
⛅️ wrangler 4.107.0 (update available 4.112.0)
Total Upload: 1903.38 KiB / gzip: 317.56 KiB
No bindings found.
--dry-run: exiting now.
```

Exit: 0

Verdict: PASS

## Deps before/after

| package | before | after |
|---|---|---|
| wrangler | 4.77.0 | 4.107.0 |
| vitest | 4.1.2 | 4.1.10 |
| zod | ^4.0.0 (resolved 4.3.6) | 4.4.3 |
| @cloudflare/workers-types | ^4.20250312.0 (resolved 4.20260317.1) | ^4.20260702.1 (companion bump, still v4) |
| agents | ^0.8.6 | unchanged (Han-gated) |

## Negative control

First attempt: `npm install wrangler@4.112.0 vitest@4.1.10 zod@4.4.3` failed outright
(ERESOLVE, ungated `@cloudflare/workers-types` major conflict) -- this is the negative
signal that the naive "just take npm latest" path breaks the gate, which is why 4.107.0
was picked instead (see Deviation above).

Second control, on the picked versions: appended a duplicate `import { describe, it,
expect } from "vitest"` block to `src/lib/slug.test.ts`.

Command: `npm test`

```
 Test Files  1 failed | 1 passed (2)
      Tests  21 passed (21)
[PARSE_ERROR] Identifier `expect` has already been declared
```

Verdict: RED (as expected)

Reverted via `git checkout -- src/lib/slug.test.ts`, re-ran `npm run typecheck && npm
test`: both green again (0 exit, 32/32 tests). Working tree clean except the intended
`package.json` / `package-lock.json` dep bumps.

## Reproduce

```
npm ci
npm run typecheck
npm test
npx wrangler deploy --dry-run
```
