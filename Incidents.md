# Incidents

> **Canonical source:** `README.md` and `ARCHITECTURE.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

An incident represents a sustained outage-eligible failure episode derived from observed evidence.

## Lifecycle

```text
failed observation
        ↓
failed observation
        ↓
failed observation
        ↓
incident opens
        ↓
continued observations
        ↓
successful recovery observation
        ↓
incident closes
```

## Threshold

Current production methodology requires three consecutive outage-eligible failures.

## Bounded evidence lookup

Incident evaluation reads only the latest three observations for the relevant endpoint.

Supporting query shape:

```text
endpoint_id = ?
ORDER BY observed_at DESC
LIMIT 3
```

Supporting index:

```text
measurements(endpoint_id, observed_at DESC)
```

This is an allowed historical evidence read because it is strictly bounded and does not scale with lifetime history.

Authentication-required and rate-limited observations are not automatically treated as transport outages.

See [[Availability]] and [[Cost-and-Performance|Cost & Performance]].
