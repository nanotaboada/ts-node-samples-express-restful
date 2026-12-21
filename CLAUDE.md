# CLAUDE.md

## Overview

REST API for managing football players built with Node.js and Express.js in TypeScript (native ESM). Implements CRUD operations with a layered architecture, Sequelize ORM + SQLite, in-memory caching, Swagger documentation, and Pino structured logging.

## Structure

**Layer rule**: `Routes → Controllers → Services → Database`. Never skip a layer. Controllers must not contain business logic — they parse the request, call one service method, and send the response. Services own all caching and Sequelize operations.

**DI wiring**: All instances are manually composed in `src/app.ts` using constructor injection (`PlayerDatabase → PlayerService → PlayerController → PlayerRoute`, and the same for Health and middleware). When adding a new dependency, wire it here.

**Migrations**: files in `database/migrations/` are CommonJS (Sequelize CLI requirement), unlike the ESM `src/` tree.

## Coding Guidelines

- **Module system**: Native ESM — always include `.js` extension in relative imports. Node.js native ESM resolves modules at runtime with no extension inference; omitting `.js` causes a `MODULE_NOT_FOUND` error at runtime even though `tsc` compiles cleanly. See [ADR-003](docs/adr/003-use-native-esm.md).
- **Naming**: camelCase (variables/functions), PascalCase (classes/types/interfaces), kebab-case (file names, e.g. `player-service.ts`)
- **Type safety**: Strict TypeScript; never use `any`; prefer interfaces over types
- **DI**: Constructor injection with interface-based abstractions — every class depends on an interface, not a concrete type
- **Async**: All I/O uses async/await; never callbacks or synchronous calls
- **Logging**: Pino only; never `console.log`. Use structured fields: `logger.info({ playerId: id, action: 'createPlayer' }, 'Creating player')`.
- **Imports**: Group external deps → internal modules → types; alphabetically sorted within each group
- **Formatting**: Prettier (4 spaces, single quotes, 127 width) — enforced pre-commit
- **Topic rules**: test conventions, caching, rate limiting, and Swagger load from `.claude/rules/` when matching files are read
- **Avoid**: `any` without justification, missing `.js` in imports, mixing CommonJS with ESM, sync file ops, `console.log`, `@ts-ignore` without comments, mocking Sequelize models

## Commands

```bash
npm run dev               # migrate, then start with nodemon on port 9000
npm run lint              # ESLint
npx tsc --noEmit          # type check
npm run coverage          # tests + coverage
npm run swagger:docs      # regenerate swagger.json
docker compose up
```

Run `/pre-commit` for the full checklist before proposing a commit.

## Agent Mode

### Proceed freely

- Route handlers and controllers
- Service layer logic and caching
- Unit and integration tests
- Swagger JSDoc annotations and doc regeneration
- Documentation updates
- Code quality and formatting improvements

### Ask before changing

- Database schema (Sequelize model fields or `IPlayer` interface)
- Dependencies (`package.json`)
- Node.js version (`.nvmrc`, `package.json engines`)
- CI/CD configuration (`.github/workflows/`)
- Docker setup
- Environment variables or `.env.test`
- API contracts (endpoints, request/response shapes, HTTP status codes — breaking changes)
- Rate limiter thresholds or topology

### Never modify

- `.env` files
- `storage/players-sqlite3.db` (runtime database, managed by Sequelize CLI migrations — do not edit directly)
- Generated files (`dist/`, `coverage/`, `swagger.json`)
- Port configuration (9000)
- Production configurations or deployment secrets

### Creating Issues

This project uses Spec-Driven Development (SDD): discuss in Plan mode first, create a GitHub Issue as the spec artifact, then implement. Always offer to draft an issue before writing code. See the `create-issue` skill.

### Key workflows

- **Add or change an endpoint**: `change-endpoint` skill
- **Change the schema or seed data**: `change-data` skill
- **Upgrade Node.js or a major dependency**: `upgrade-runtime` skill
- **Record an architectural decision**: `create-adr` skill

**After completing work**: Propose a branch name (e.g. `feat/123-add-player-stats`) and a commit message following Conventional Commits, ending with the `Co-Authored-By` line for the model in use. Do not create a branch, commit, or push until the user explicitly approves.

## Invariants (never change without explicit discussion)

- **Port**: 9000
- **API contract**: endpoints, HTTP status codes, and response shapes are fixed; do not change them without explicit discussion
- **Commit format**: `type(scope): description (#issue)` — max 80 chars
- **Conventional Commits types**: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`
- **CHANGELOG.md** `[Unreleased]` section must be updated before every commit

## Architecture Decision Records

Significant architectural decisions are documented in [`docs/adr/`](docs/adr/) (ADR-001–015). Load these before proposing structural changes — they explain the **why** behind the key decisions in this project. When proposing a change that alters an accepted decision, create a new ADR rather than editing the existing one (see the `create-adr` skill).

## Claude Code

- Run `/pre-commit` to execute the full pre-commit checklist for this project.
- Run `/pre-release` to prepare and tag a release (user-invoked only).
