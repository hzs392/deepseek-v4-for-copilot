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
