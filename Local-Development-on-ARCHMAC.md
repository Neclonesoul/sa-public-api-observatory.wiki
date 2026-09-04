# Local Development on ARCHMAC

> **Canonical source:** `README.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

ARCHMAC is the preferred full local development environment for the Observatory.

## Core verification

```bash
npm run lint
npm run typecheck
npm run validate:catalogue
npm run test:unit
npm run build
```

## Production-style local Cloudflare runtime

```bash
npm run dev:cloudflare
```

ARCHMAC can run the Cloudflare/workerd development path that is not treated as supported on Android/Termux.

## Important environment rule

Local D1 state is separate from production.

Do not point ordinary local development at production D1 for convenience.

## Termux

Termux remains suitable for repository work, Git, catalogue editing, documentation, tests that do not require workerd, and GitHub Actions interaction.

See the canonical repository document:

```text
docs/TERMUX.md
```

See [[Deployment]] and [[Operations Runbook]].
