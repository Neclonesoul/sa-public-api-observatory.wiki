# Security

> **Canonical source:** `SECURITY.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The Observatory's monitoring boundary is intentionally conservative.

## Probe safety

Monitoring is limited to reviewed HTTP(S) targets and is designed to reject unsafe destinations including private, loopback, link-local, and reserved addresses.

Redirects are checked and requests are bounded by timeout and response-size limits.

## Credentials

API credentials do not belong in the public catalogue.

Authenticated monitoring is disabled by default unless explicitly designed and reviewed.

## Payload retention

Response payloads are not persisted by default merely to support monitoring.

## Reporting

Use the canonical repository `SECURITY.md` for current vulnerability-reporting instructions.
