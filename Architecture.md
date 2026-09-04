# Architecture

> **Canonical source:** `ARCHITECTURE.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The governing architectural distinction is:

> **Evidence is preserved independently from the structures used to serve routine public requests.**

That separation allows the Observatory to retain historical facts without making ordinary request cost grow with the lifetime of the project.

## System responsibilities

The Observatory maintains a verified catalogue, safely probes enabled endpoints, preserves observation evidence, derives operational state, and exposes results through human and machine-readable interfaces.

## Top-level data flow

```text
Official / verified public source
                │
                ▼
        Canonical catalogue
                │
                ▼
        Scheduled monitor
                │
         URL safety checks
                │
          bounded probe
                │
                ▼
        observation result
           /      |      \
          /       |       \
         ▼        ▼        ▼
measurements  current_   daily_
append-only   endpoint_  endpoint_stats
evidence      state      compact rollups
         \       |       /
          \      |      /
           \     |     /
              D1
               │
               ▼
      bounded public queries
               │
          ┌────┴────┐
          ▼         ▼
        website   /api/v1
```

## Architectural rules

1. Measurements remain append-only evidence.
2. Unknown values remain unknown.
3. Transport and freshness remain independent.
4. Automated discovery does not equal verification.
5. Public infrastructure and wider ecosystem populations remain distinct.
6. Probe traffic remains bounded and safety checked.
7. Public hot paths do not scan raw lifetime measurement history.
8. Monitor-side historical reads must be explicitly bounded.
9. Cache behaviour does not justify an unbounded query.
10. Serving-state changes require cost-regression tests.
11. Production deployment follows the exact tested commit.
12. Operational evidence is preserved before architecture is changed.

See [[Data Model]], [[D1 Architecture]], and [[Cost-and-Performance|Cost & Performance]].
