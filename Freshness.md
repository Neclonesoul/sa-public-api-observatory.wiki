# Freshness

> **Canonical source:** `README.md` and `METHODOLOGY.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

Freshness and transport availability are independent observations.

```text
TRANSPORT: operational
FRESHNESS: stale
```

is valid.

So is:

```text
TRANSPORT: down
FRESHNESS: unknown
```

## Rule

The Observatory calculates freshness only where a defensible extraction strategy exists.

Unknown information remains:

```text
unknown
```

rather than being guessed.

A successful HTTP response does not itself prove freshness.

See [[Availability]] and [[Monitoring Pipeline]].
