# SA Public API Observatory

> **Canonical source:** `README.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

> **Find the API. See if it works. See if the data is fresh. Build.**

Independent observability for South African public-data infrastructure.

**Production:** https://api-observatory-za.tysonbarnes.co.uk

The Observatory separates three questions:

1. What public-data infrastructure exists?
2. Is the interface operational?
3. Is the information being served still current?

An HTTP `200` does not prove that the underlying data is fresh.

## Architecture at a glance

```text
PUBLIC SOURCE
     │
     ▼
SAFE / BOUNDED MONITOR
     │
     ├──────────────► measurements
     │                APPEND-ONLY EVIDENCE
     │
     ├──────────────► current_endpoint_state
     │                LATEST SERVING STATE
     │
     └──────────────► daily_endpoint_stats
                      BOUNDED HISTORICAL SERVING DATA
                              │
                              ▼
                         PUBLIC QUERIES
                              │
                         API / WEBSITE
```

## Core engineering invariant

> **Public request cost must scale with the monitored resource/endpoint universe or explicitly requested time window—not with lifetime measurement history.**

## Wiki map

### System

- [[Architecture]]
- [[Data Model]]
- [[Monitoring Pipeline]]
- [[D1 Architecture]]
- [[Cost-and-Performance|Cost & Performance]]

### Observation semantics

- [[Availability]]
- [[Freshness]]
- [[Schema Changes]]
- [[Incidents]]

### Interfaces

- [[API Reference]]

### Operations

- [[Local Development on ARCHMAC]]
- [[Deployment]]
- [[Operations Runbook]]
- [[Troubleshooting]]

### Project record

- [[Design Decisions]]
- [[Release History]]
- [[Security]]
- [[Contributing]]

## Canonical documentation

The Git repository remains authoritative.

Important canonical files:

```text
README.md
ARCHITECTURE.md
METHODOLOGY.md
docs/D1-COST-INVARIANT.md
docs/OPERATIONS.md
SECURITY.md
CONTRIBUTING.md
CHANGELOG.md
```

Wiki pages should be regenerated or reconciled against those files whenever the underlying architecture or methodology changes.

**Derived from repository baseline:** `b73a3ff4ea746248d3875eb695afa9af1de998d0`
