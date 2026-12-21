---
paths:
  - "src/controllers/**"
  - "src/docs/**"
---

# Swagger

- `@openapi` JSDoc annotations live in the controller *implementation* files (e.g. `player-controller.ts`), directly above each method
- Regenerate `swagger.json` after any endpoint change: `npm run swagger:docs`
- `swagger.json` is a generated file — never edit it directly
