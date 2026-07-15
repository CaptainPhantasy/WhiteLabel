# CourtReserve API references

This directory preserves the CourtReserve Swagger 2.0 schemas used when
developing the voice agent's CourtReserve integration:

- `organization.swagger.json` documents the Organization API.
- `integrations.swagger.json` documents the Integrations API.

The schemas were recovered from a local working document and intentionally
exclude organization identifiers, API credentials, customer knowledge-base
content, and duplicated schema data. Runtime credentials must continue to be
provided through the environment variables documented in `.env.example`.

These files are reference snapshots. Before implementing or changing an API
call, compare them with CourtReserve's current API documentation.
