# Data Model

> **Canonical source:** `ARCHITECTURE.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The production data model deliberately distinguishes **evidence** from **serving state**.

## Evidence plane

### `measurements`

Append-only transport observation history.

Typical evidence includes endpoint, observation timestamp, success state, HTTP status, latency, response size, validation result, error classification, payload hash, schema hash, and extracted freshness timestamp.

Historical measurement rows are evidence and are not rewritten to improve availability presentation.

### `freshness_observations`

Stores independently derived freshness observations where a defensible publisher-specific strategy exists.

### `incidents`

Records sustained outage episodes derived from observed evidence.

### `schema_versions`

Stores structural/schema observations used by the change observatory.

### `system_state`

Stores small pieces of operational monitor state.

## Serving plane

### `current_endpoint_state`

One latest derived operational state per endpoint.

This supports current-state serving without reconstructing latest state from lifetime measurement history.

### `daily_endpoint_stats`

Compact aggregate at:

```text
day × endpoint
```

This supports bounded rolling availability queries.

## Evidence vs serving

| Responsibility | Evidence | Serving |
|---|---|---|
| Raw observation history | `measurements` | — |
| Current endpoint state | source evidence | `current_endpoint_state` |
| Rolling availability | historical evidence | `daily_endpoint_stats` |
| Auditability | durable | derived |
| Growth | lifetime | endpoint/window bounded |

The serving plane is derived from evidence.

It never replaces the evidence plane.

See [[D1 Architecture]] and [[Cost-and-Performance|Cost & Performance]].
