# D1 Architecture

> **Canonical source:** `ARCHITECTURE.md` and `docs/D1-COST-INVARIANT.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

D1 is divided conceptually into an **evidence plane** and a **serving plane**.

```text
MONITOR
   │
   ├────► measurements
   │       APPEND-ONLY EVIDENCE
   │
   ├────► current_endpoint_state
   │       CURRENT SERVING
   │
   └────► daily_endpoint_stats
           HISTORICAL SERVING
```

## Evidence plane

`measurements` grows with lifetime observation history.

That is intentional.

## Serving plane

`current_endpoint_state` scales approximately with endpoint count.

`daily_endpoint_stats` scales with endpoint count and retained day windows.

## Governing invariant

> **Public request cost must scale with the monitored resource/endpoint universe or explicitly requested time window—not with lifetime measurement history.**

## Remediation migration

```text
drizzle/0002_d1_read_cost_remediation.sql
```

The migration preserves historical measurement evidence while adding bounded serving structures and supporting indexes.

See [[Cost-and-Performance|Cost & Performance]] and [[Operations Runbook]].
