---
name: change-data
description: Change the Player schema or the seed dataset with a new Sequelize CLI migration, and keep the model, interface, and test fixtures in sync. Use when changing player fields, seed players, or migrations.
---

# Change data

Schema changes are on the "ask before changing" list: confirm with the user and
make sure an issue exists first. Migrations already merged to `master` are
append-only: never edit them; fix forward with a new migration.

Paths below are repository-root paths. Run every command from the repository
root. Migration files in `database/migrations/` are CommonJS (Sequelize CLI
requirement), unlike the ESM `src/` tree.

## Schema change

1. Update `src/models/player-interface.ts` (`IPlayer`) and
   `src/models/player-model.ts`.
2. Generate a migration and implement both `up` and `down`:

   ```bash
   npx --no sequelize-cli migration:generate --name describe-the-change
   ```

3. Update services, controllers, validators, and Swagger annotations that use
   the changed fields (also follow the `change-endpoint` skill if the API
   shape changes).

## Seed data change

1. Add a new migration that inserts, updates, or deletes rows; the seed
   migrations (`20260101000002-*`, `20260101000003-*`) stay unchanged.
2. Seeded players use deterministic UUIDs; target rows by primary key in
   `down` so a rollback never deletes user-created data.
3. Mirror the change in `tests/player-fake.ts` and check any test that asserts on specific players
   (UUIDs, squad numbers, counts).

## Finish

1. Run `npm run coverage`. Tests build the schema with `sequelize.sync()`
   and load `tests/player-fake.ts`, so they do not run migrations.
2. Verify the migration separately against a file database without touching
   `storage/players-sqlite3.db`: run
   `STORAGE_PATH=$(mktemp -d)/players-sqlite3.db npm run db:migrate`, then
   `npm run db:migrate:undo` with the same `STORAGE_PATH`.
3. Run `docker compose build`.
4. Update the Database Migrations table in `README.md`, then run
   `/pre-commit`.
