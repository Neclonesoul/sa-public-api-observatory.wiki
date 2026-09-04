# Schema Changes

> **Canonical source:** `README.md` and `ARCHITECTURE.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The Observatory can compute structural signatures for successful JSON observations.

When a valid observation produces a structural signature different from the prior valid observation, the system can record an append-only change event.

## Purpose

The change observatory distinguishes:

- transport failure;
- freshness change; and
- interface/structural change.

These are different operational facts.

## Public surfaces

```text
/changes
/api/v1/changes
```

Schema/change evidence remains observational rather than a claim that every publisher interface has a formal versioned schema.

See [[Monitoring Pipeline]] and [[API Reference]].
