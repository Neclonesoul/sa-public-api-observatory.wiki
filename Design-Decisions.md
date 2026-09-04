# Design Decisions

> **Canonical source:** `ARCHITECTURE.md` and `docs/D1-COST-INVARIANT.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

## DD-001 — Evidence and serving state are separate

Historical observations remain append-only evidence.

Routine public serving uses bounded derived state.

**Reason:** auditability must not create lifetime-history request cost.

## DD-002 — Unknown remains unknown

The Observatory does not manufacture observations or infer unavailable freshness evidence.

## DD-003 — Transport and freshness are independent

HTTP success does not prove that publisher data is current.

## DD-004 — Three consecutive outage-eligible failures open an incident

A single failed probe is insufficient.

## DD-005 — Public infrastructure and the wider ecosystem are separate universes

National public-infrastructure statistics use explicit universe membership.

## DD-006 — Discovery does not equal verification

Automated upstream discovery may create review candidates.

It does not automatically promote resources into the verified catalogue.

## DD-007 — D1 serving cost is an architectural invariant

> Public request cost must scale with endpoint universe or explicit window, not lifetime measurement history.

The approximately 70M-row-read production failure established this as a regression boundary.

## DD-008 — Exact tested commit deployment

Production deploys only after successful CI and checks out the tested SHA.

## DD-009 — Repository documentation is canonical

The GitHub Wiki is a derived navigation/presentation layer.

**Baseline represented by this Wiki:** `b73a3ff4ea746248d3875eb695afa9af1de998d0`
