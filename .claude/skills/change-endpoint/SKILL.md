---
name: change-endpoint
description: Add a new endpoint or change an existing one (route, HTTP status codes, request/response shape, validation rules) end to end across route, controller, service, database, validator, tests, and docs. Use for any API behavior change in this project.
---

# Change an endpoint

The API contract (endpoints, status codes, response shapes) is an invariant:
confirm the change with the user and make sure an issue exists before editing.

Paths below are repository-root paths. Every class depends on an interface:
change the `*-interface.ts` file first, then the implementation.

1. **Model** — update `src/models/player-interface.ts` only if the shape
   changes; a schema change also needs the `change-data` skill.
2. **Database** — add the query to `src/database/player-database-interface.ts`
   and `src/database/player-database.ts` (Sequelize). No caching here.
3. **Service** — add or update the method in
   `src/services/player-service-interface.ts` and
   `src/services/player-service.ts`. Mutating methods call
   `this.cache.flushAll()`.
4. **Validation** — update `src/middlewares/player-validator.ts` if the
   request body or parameters change.
5. **Controller** — implement in `src/controllers/player-controller.ts`
   (interface first): parse the request, call one service method, send the
   response. Add the `@openapi` JSDoc block directly above the method.
6. **Route** — register in `src/routes/player-route.ts` with the validator
   middleware for request bodies; `src/app.ts` applies `strictLimiter` to
   POST/PUT/DELETE on `/players` by HTTP method.
7. **Wiring** — compose any new instance in `src/app.ts`.
8. **Tests** — add cases to `tests/player-test.ts` (conventions load from
   `.claude/rules/testing.md`).
9. **Docs** — run `npm run swagger:docs` to regenerate `swagger.json` (never
   edit it by hand); update `rest/players.rest` and the API Reference table in
   `README.md`; add an ADR (see the `create-adr` skill) if the change alters
   an accepted decision such as status codes or the mutation key.
10. Run `/pre-commit`.
