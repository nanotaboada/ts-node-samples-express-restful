---
paths:
  - "src/middlewares/rate-limiter*.ts"
  - "src/app.ts"
  - "tests/**"
---

# Rate limiting

- Two limiters, both configured in `src/middlewares/rate-limiter.ts`:
  - `generalLimiter`: applied app-wide (default 100 req/window)
  - `strictLimiter`: applied to POST/PUT/DELETE on `/players` (default 20 req/window)
- Env vars `RATE_LIMIT_ENABLED`, `RATE_LIMIT_MAX_GENERAL`, `RATE_LIMIT_MAX_STRICT` control behaviour; tests use these to skip rate-limit-dependent cases when limits are too high
