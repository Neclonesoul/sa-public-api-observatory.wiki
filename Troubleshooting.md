# Troubleshooting

> **Canonical source:** `docs/OPERATIONS.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

Troubleshooting begins by identifying which layer is failing.

## Public route failure

Check:

1. deployed Git SHA;
2. GitHub Actions;
3. Worker errors;
4. D1 health;
5. route-specific query behaviour; and
6. recent repository changes.

## Monitor failure

Check scheduled Worker execution, `system_state.last_monitor_cycle`, new measurement arrival, `current_endpoint_state` advancement, `daily_endpoint_stats` advancement, and incident/freshness processing.

## Unexpected D1 cost

Check exact route, exact SQL, `EXPLAIN QUERY PLAN`, row-growth dimension, serving-table use, recent query changes, and D1 Insights.

Do **not** delete measurement history as the first response.

## Publisher endpoint failure

Keep external publisher incidents separate from Observatory platform failures.

## Recovery principle

Restore application behaviour through reviewed Git history and the protected deployment path wherever possible.

Preserve evidence before changing architecture.

See [[Operations Runbook]] and [[Cost-and-Performance|Cost & Performance]].
