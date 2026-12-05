# POC Node App — agent instructions

Proof-of-concept Node.js application proving consumption of the org shared workflows in `automationinferno/gha-shared-library`. The app itself is a small `node:http` server; the interesting surface is the CI/release workflows that call the shared library.

## Core rules

- Work on a branch off `main`; never commit directly to `main`.
- Keep this app as a thin consumer example. Library fixes belong in `gha-shared-library`; if a consumer needs a new shared capability, add it there (with inputs/outputs documented) rather than forking the workflow here.
- Preserve the caller-permissions pattern: root `permissions: {}` plus a job-level `permissions: contents: read` on the reusable-workflow call. Removing the job grant causes `startup_failure`.
- Pin the library by moving major tag (`@v1`) unless a task explicitly pins a SHA for reproducibility. Bump the ref deliberately, not incidentally.
- Keep durable project guidance in this `AGENTS.md`; do not add project-level custom agent definitions.

## Layout

- `src/index.js`: `node:http` server. `createServer(port)` is exported for tests; the server listens on `PORT` (default 3000, see the `if (require.main === module)` block) and answers `GET /health` with `{ status: "ok", service: "poc-node-app" }`.
- `test/index.test.js`: Node built-in test-runner tests (`node --test`).
- `.nvmrc`: Node version consumed by `reusable-node-ci` via `node-version-file`.
- `package.json`: `main: src/index.js`, scripts `lint` / `test` / `build` (placeholder-friendly: `lint`/`build` log success; `test` runs `node --test test/*.test.js`).
- `.github/workflows/ci.yml`: calls `gha-shared-library/.github/workflows/reusable-node-ci.yml@v1` with `node-version-file: '.nvmrc'`, `run-lint/run-test/run-build: true`.
- `.github/workflows/release-draft.yml`, `.github/workflows/release-publish.yml`: call the shared release-drafter/release-publish reusable workflows.
- `README.md`: consumer example and pipeline description; keep it aligned with `.github/workflows/ci.yml`.

## Commands

| Purpose | Command |
|---|---|
| Install | `npm install` (no dependencies currently; `npm ci` also works with the lockfile) |
| Run | `node src/index.js` (or `PORT=<port> node src/index.js`) |
| Lint | `npm run lint` |
| Test | `npm test` (`node --test test/*.test.js`) |
| Build | `npm run build` |

Required order before commit: `npm test`, then `npm run lint`.

## Gotchas

- `src/index.js` reads `PORT` into `createServer()` but the listen call hardcodes `3000`; `PORT` only takes effect through the exported `createServer` in tests. Fix the listen call (or the argument) explicitly if `PORT` behavior is changed, and update the test with it.
- `lint` and `build` are echo stubs. Passing CI proves the shared-workflow wiring, not lint/build correctness of real source — add real checks here before relying on them.
- Release workflows depend on the org default release-drafter config in `automationinferno/.github`; label changes there propagate to this repo's drafts.

## Pull requests

- Branch from `main`, push the branch, then open a PR against `main`.
- Title the PR as the eventual squash commit: Conventional Commits, imperative, ≤72 chars, for example `docs: add AGENTS.md for poc-node-app`.
- Body: `## Summary` (1–2 sentences) + `## Changes` (concrete bullets).
- Never merge without an explicit merge instruction naming the PR. Opening the PR is the end state.
