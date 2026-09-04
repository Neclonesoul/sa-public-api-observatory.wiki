# API Reference

> **Canonical source:** `README.md` at repository commit `b73a3ff`.
> This Wiki page is a derived navigation/presentation layer. If it conflicts with the repository, the repository is authoritative.

The Observatory exposes versioned API and machine-readable catalogue surfaces.

## Primary API

```http
GET /api/v1/resources
GET /api/v1/resources/:id
GET /api/v1/status
GET /api/v1/incidents
GET /api/v1/changes
GET /api/v1/categories
GET /api/v1/organisations
```

Additional repository routes include universe-specific status and measurement surfaces.

The canonical implementation and generated OpenAPI document remain the authority for exact response contracts.

## Machine-readable surfaces

```text
/openapi.json
/catalogue.json
/catalogue.csv
/catalogue.yaml
/catalogue.ndjson
/public-infrastructure.json
/za-api-ecosystem.json
/.well-known/public-api-observatory.json
/schemas/
```

## Production

https://api-observatory-za.tysonbarnes.co.uk

## Important semantic rule

Transport, freshness, incidents, and structural changes represent distinct observational dimensions.

Consumers should not collapse them into a single generic health flag.

See [[Availability]], [[Freshness]], [[Incidents]], and [[Schema Changes]].
