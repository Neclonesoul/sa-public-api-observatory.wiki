# Monitoring Pipeline

> **Canonical source:** `ARCHITECTURE.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The scheduled monitor under `workers/monitor/` converts reviewed endpoint configuration into independently observed evidence and derived serving state.

```text
reviewed endpoint
      │
      ▼
URL safety validation
      │
      ▼
bounded HTTP(S) probe
      │
      ▼
observation classification
      │
      ├────► append measurement
      │
      ├────► upsert current state
      │
      ├────► upsert daily aggregate
      │
      ├────► freshness observation
      │
      ├────► incident lifecycle
      │
      └────► structural change detection
```

## Safety boundary

Monitoring is constrained by URL validation, bounded requests, timeouts, response-size limits, and reviewed endpoint configuration.

## Persistence boundary

A new transport observation updates three central layers:

1. append-only `measurements`;
2. `current_endpoint_state`; and
3. `daily_endpoint_stats`.

## Historical evidence reads

The monitor may use narrowly bounded historical evidence where required for a state transition.

The incident threshold query is the canonical example:

```text
endpoint_id = ?
ORDER BY observed_at DESC
LIMIT 3
```

That query is explicitly bounded and index-supported.

See [[Incidents]], [[D1 Architecture]], and [[Security]].
