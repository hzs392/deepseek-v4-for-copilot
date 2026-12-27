# Dev392 fork — Vizards DeepSeek V4 for Copilot Chat

This is a fork of [Vizards/deepseek-v4-for-copilot](https://github.com/Vizards/deepseek-v4-for-copilot)
(MIT) kept at `tools/deepseek-v4-for-copilot` in the Dev392 workspace.

## Why fork

- Upstream is healthy and active (514k installs, 4.8 rating, releases every few weeks).
- We keep the fork **minimal**: our diff on top of `upstream/main` should stay small
  (a few patches), so rebasing onto upstream releases is cheap.
- The extension depends on non-public Copilot Chat APIs, so upstream fixes are
  time-sensitive — the fork is a safety net, not a replacement for upstream.

## Remotes

```
origin    https://github.com/hzs392/deepseek-v4-for-copilot.git   (our fork)
upstream  https://github.com/Vizards/deepseek-v4-for-copilot.git  (the source)
```

## Sync with upstream (monthly or when a release lands)

```powershell
cd tools/deepseek-v4-for-copilot
git fetch upstream
git checkout main
git merge upstream/main        # or: git rebase upstream/main
git push origin main
```

If our patches conflict, resolve on a branch first:

```powershell
git checkout -b sync/upstream-YYYY-MM-DD
git merge upstream/main
# resolve conflicts, run: npm ci && npm run compile
git checkout main && git merge sync/upstream-YYYY-MM-DD
```

## Patches on top of upstream

### 0.10.1 — context window aligned to 1M (founder 2026-12-27)

- `src/consts.ts`: every model entry `maxInputTokens: 655360 → 983040`,
  `maxOutputTokens: 393216 → 65536` (still sums to 1,048,576 = DeepSeek's 1M
  context: CONTEXT LENGTH 1M / MAX OUTPUT 384K per api-docs.deepseek.com).
- Upstream reserved 384K for thinking output (640K input); the old Copilot-hosted
  deepseek-v4-flash declared 983040 input / 64K output. This restores that split so
  VS Code's context indicator + auto-compaction see ~960K input instead of 640K.
- Rebuild: `npm run compile` → `npx vsce package --readme-path dist/README.marketplace.md -o dist/`
  (needs bash on PATH for the prepublish README script) → `code --install-extension dist/deepseek-v4-for-copilot-0.10.1.vsix --force`.
- Guard: `scripts/check-vizards-extension.js` EXPECTED_VERSION is now 0.10.1.
- Revert to upstream behaviour by dropping the consts.ts commit on rebase.

**Why this split — historic evidence (11,415 `session.usage_record`s, all sessions):**

| metric | value |
|---|---|
| output / request | p50 168 · p95 591 · p99 1,322 · p99.9 3,150 · **max 5,686** (0 requests > 8K) |
| input / request | p50 272,654 · p95 531,692 · p99 593,223 · **max 615,589** (of the old 655,360 window = 94%) |
| finishReason | tool_calls 11,154 · stop 260 · **length 0** |
| reasoningEffort | high 11,261 / 11,414 |

The agent workload is **input-bound** (p99 input is 593K — sessions run right at the old
640K ceiling before compaction) and **output-tiny** (all-time max 5.7K per request).
So the split maximises input (983,040 = 1.5x the old ceiling) while 65,536 output is
11.3x the all-time max. Do not squeeze output further (16K = 2.8x max) for a ~2.5% window gain.
If `live:output-truncated` (rsi-live, finishReason=length) ever fires, move to
**917,504 / 131,072** (896K/128K) — one line in `src/consts.ts` then recompile/repackage/install.

## Build + install locally

```powershell
cd tools/deepseek-v4-for-copilot
npm ci
npm run compile
npx vsce package -o dist/
code --install-extension dist/deepseek-v4-for-copilot-<version>.vsix --force
```

Then reload the VS Code window. After installing, run the guard:

```powershell
node scripts/check-vizards-extension.js
```

## Patch policy

- Prefer **contributing fixes upstream as a PR** first (MIT, active maintainers).
- Only carry a patch in the fork when upstream won't take it or is stale.
- Every fork patch must be a separate commit with a `fork:` prefix so a rebase
  can drop/reapply it cleanly.
- The guard `scripts/check-vizards-extension.js` verifies the installed version
  matches `EXPECTED_VERSION` (0.10.0) — bump it when we take a new release.
