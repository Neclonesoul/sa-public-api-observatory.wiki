# Deployment

> **Canonical source:** `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, and `docs/OPERATIONS.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

Production follows an exact-tested-commit deployment model.

```text
pull request
     │
     ▼
CI / verify
     │
     ▼
protected main
     │
     ▼
CI on main
     │
     ▼
Deploy production
     │
checkout exact tested SHA
     │
     ▼
Cloudflare
```

## CI contract

The protected verification job runs:

```text
npm ci
npm run lint
npm run typecheck
npm run validate:catalogue
npm run test:unit
npm run build
```

## Production rule

The deploy workflow is triggered after successful CI for a push to `main` and checks out the exact tested commit.

## Branch protection

The production baseline requires the `verify` status check.

Force pushes and branch deletion are disabled on `main`.

See [[Operations Runbook]].
