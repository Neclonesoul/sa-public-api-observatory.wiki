# Operations Runbook

> **Canonical source:** `docs/OPERATIONS.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

## Production principles

1. Production changes flow through reviewed Git history.
2. `main` remains protected.
3. The required CI context is `verify`.
4. The exact tested commit is what deploys.
5. Measurements remain append-only evidence.
6. Public hot paths do not scan raw lifetime measurement history.
7. Unknown observations remain unknown.
8. Monitoring remains bounded and safe.
9. Database-cost behaviour is part of production correctness.

## Normal deployment path

```text
branch
  ↓
pull request
  ↓
verify
  ↓
merge to protected main
  ↓
CI push run
  ↓
verify succeeds
  ↓
Deploy production workflow
  ↓
checkout exact tested SHA
  ↓
Cloudflare
```

## Pre-merge verification

```bash
npm run lint
npm run typecheck
npm run validate:catalogue
npm run test:unit
npm run build
```

## Production verification

Do not stop at HTTP `200`.

Verify semantic correctness, monitor health, serving state advancement, expected query plans, and plausible D1 rows-read behaviour.

## D1 recovery principle

Do not use:

```sql
DELETE FROM measurements
```

or:

```sql
DROP TABLE measurements
```

as routine performance remedies.

Repair serving state, indexes, or bounded query shape instead.

See [[Troubleshooting]] and [[Cost-and-Performance|Cost & Performance]].
