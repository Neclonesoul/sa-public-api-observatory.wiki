# Cost & Performance

> **Canonical source:** `docs/D1-COST-INVARIANT.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

## Purpose

The D1 cost doctrine exists because the Observatory encountered a real production scaling failure in which a routine query could read approximately **70 million rows**.

The remediation was architectural rather than destructive: historical evidence was preserved, current state was materialized, historical availability was compacted into daily endpoint aggregates, public hot paths were moved away from raw measurement history, and regression tests were added.

## The invariant

> **Public request cost must scale with the monitored resource/endpoint universe or explicitly requested time window—not with lifetime measurement history.**

## Evidence is not the problem

The `measurements` table is intentionally append-only.

The solution to database cost is not to delete evidence. The solution is to stop asking raw historical evidence to perform the role of a serving index.

## Serving architecture

### `measurements`

Purpose: append-only historical evidence.

Routine public hot-path historical scans: forbidden.

### `current_endpoint_state`

Purpose: latest derived state per endpoint.

Growth: approximately endpoint universe.

### `daily_endpoint_stats`

Purpose: compact day × endpoint aggregate.

Growth: days × endpoints.

## Allowed evidence reads

The invariant does not mean no code may ever read `measurements`.

Historical reads are permitted when they are operationally necessary, explicitly bounded, indexed for the exact query shape, and outside routine public aggregation paths where possible.

The incident lifecycle is the canonical example: the monitor reads only the latest three observations for one endpoint.

Supporting index:

```sql
ON measurements(endpoint_id, observed_at DESC)
```

## Production failure case study

### Symptom

Approximately:

```text
70,000,000 rows read
```

at the worst observed point.

### Root cause

Operational and rolling state was being reconstructed from raw historical measurement data.

### Remediation

Migration:

```text
drizzle/0002_d1_read_cost_remediation.sql
```

introduced/supports:

- `measurements_endpoint_observed_idx`;
- `current_endpoint_state`;
- `daily_endpoint_stats`;
- serving-state indexes; and
- backfill from existing evidence.

## Regression controls

Automated guards live in:

```text
tests/d1-cost-regression.test.ts
```

They protect the following properties:

- public hot paths do not read raw measurement history;
- materialized serving structures remain in use;
- historical evidence remains preserved;
- incident lifecycle reads remain bounded; and
- the required endpoint/time index remains present.

See [[D1 Architecture]] and [[Operations Runbook]].
