# AGENTS.md

## Cursor Cloud specific instructions

### Current repository state (important)

This repository is currently **documentation-only**. It contains:

- `README.md` — placeholder title only.
- `docs/privacy-first-extension-prd.md` — the Product Requirements Document for a
  planned privacy-first, anti-retargeting browser extension ("Shield Extension").

There is **no application code, no dependency manifests** (`package.json`,
`requirements.txt`, lockfiles, etc.), **no build tooling, no services, and no
tests**. As a result there is nothing to install, build, run, or test end-to-end
yet, and the startup update script is intentionally a guarded no-op.

### When code is added later

The PRD (`docs/privacy-first-extension-prd.md`) proposes a Node.js/TypeScript stack
(browser extension via Manifest V3 / WebExtensions, plus optional backend APIs using
Fastify/NestJS, PostgreSQL, Redis, and S3-compatible storage). When source code and a
dependency manifest are introduced:

- Add the real install/build/test/run commands to this file (or point to the
  README / `package.json` scripts / Makefile once they exist).
- The startup update script already guards on lockfile/manifest presence, so a
  standard JS package install will begin working automatically once a manifest is
  committed. Update the script if a different toolchain (e.g. Python) is chosen.
