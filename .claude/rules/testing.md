---
paths:
  - "tests/**"
---

# Test conventions

- **Naming**: `it('Request {METHOD} {/path} {context} → Response {outcome}')` — METHOD in ALL CAPS, status codes in Title Case (e.g. `200 OK`, `404 Not Found`)
- **Structure**: `describe('Integration Tests') → describe('GET'|'POST'|...) → describe('/players/:id') → it(...)`
- **Body**: Use Arrange / Act / Assert comment sections for each test
- **DB**: Tests hit a real in-memory SQLite database (`STORAGE_PATH=:memory:` in `.env.test`) whose schema comes from `sequelize.sync()` and whose players come from `tests/player-fake.ts` in `beforeAll`, so tests do not exercise migrations; never mock Sequelize models
- **State management**: `afterEach` deletes the stub player (cleanup); write tests (`PUT`, `DELETE`) use `beforeEach` to seed via POST
- **Validator errors**: Validators return `{ errors: [...] }` where each error has a `path` field matching the field name; assert with `response.body.errors` and `hasFieldError(errors, 'fieldName')`
