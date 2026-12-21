---
name: upgrade-runtime
description: Upgrade Node.js or a major dependency version, updating every place the version is pinned (.nvmrc, package.json engines, lock file, Dockerfile, CI/CD, docs). Use for Node.js LTS upgrades or major package bumps.
---

# Upgrade the runtime

The Node.js version, dependencies, CI/CD, and Docker are on the "ask before
changing" list: confirm the target version with the user and make sure an
issue exists first.

Target only even-numbered Node.js releases once they reach Active LTS; skip
odd-numbered (Current) releases. Patch and minor dependency bumps are handled
by Dependabot and do not need this skill.

## Where the version lives

| File | What to change |
| ---- | -------------- |
| `.nvmrc` | Node.js version (CI and CD read it via `node-version-file`) |
| `package.json` | `engines.node`, `@types/node`, and every major dependency that needs a new release for the new runtime |
| `package-lock.json` | regenerate with `npm install` |
| `Dockerfile` | `node:<codename>-alpine` builder and runtime images |
| `.github/workflows/node-ci.yml`, `node-cd.yml` | any pinned version not read from `.nvmrc` |
| `README.md`, `CLAUDE.md` | version mentions in badges, Tech Stack, and Prerequisites |

## Steps

1. Install and activate the target Node.js version locally (for example
   `nvm install && nvm use` after updating `.nvmrc`) and confirm it with
   `node --version`; CI reads `.nvmrc`, but local validation runs on the
   active runtime.
2. Update every file in the table; search for the old version and codename to
   catch anything missed.
3. Read the official release notes for breaking changes; fix compile errors
   (`npx tsc --noEmit`) and lint errors (`npm run lint`).
4. Run `npm run coverage`.
5. Run `docker compose build` and `docker compose up` to confirm the image
   starts and `GET /health` returns `200`.
6. If the upgrade changes an architectural decision, add an ADR (see the
   `create-adr` skill).
7. Run `/pre-commit`.
