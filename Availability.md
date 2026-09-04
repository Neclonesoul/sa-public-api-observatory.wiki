# Availability

> **Canonical source:** `README.md` and `METHODOLOGY.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

Availability is an **observed transport property**.

It is not the same thing as publication, discoverability, freshness, or data quality.

## Observation principle

Historical observations are never fabricated or backfilled.

Where the Observatory has no observation evidence, the correct state remains unknown.

## Incident threshold

A single failed probe does not automatically constitute an outage.

Current methodology requires three consecutive outage-eligible failures before an incident opens.

## Rolling availability

The production serving model uses compact `daily_endpoint_stats` rather than rescanning raw lifetime measurement history for routine rolling availability.

This preserves the evidence while keeping public request cost bounded.

## Population boundary

National public-infrastructure availability must use the explicit `public-infrastructure` universe rather than silently mixing in wider commercial/developer ecosystem resources.

See [[Incidents]], [[Freshness]], and [[Cost-and-Performance|Cost & Performance]].
