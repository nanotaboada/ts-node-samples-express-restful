---
paths:
  - "src/services/**"
---

# Caching strategy

- Cache lives in `PlayerService`; `PlayerDatabase` has no cache awareness
- Cache keys: `'retrieveAll'`, `` `player_${id}` ``, `` `player_squad_${squadNumber}` ``
- All mutating operations (`createAsync`, `updateAsync`, `deleteAsync`) call `this.cache.flushAll()` — no targeted invalidation
