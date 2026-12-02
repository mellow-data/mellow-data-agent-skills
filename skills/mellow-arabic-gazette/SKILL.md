---
name: mellow-arabic-gazette
description: Search bilingual Arabic/English decrees and legal notices from Qatar Al Meezan and Egypt Manshurat with official government deep links and per-tenant keyword alerts via REST or Remote MCP.
---

# Mellow Arabic Official Gazette Skill

Base URL: `https://gazette.mellowdata.net`
Remote MCP: `https://gazette.mellowdata.net/mcp` (Streamable HTTP JSON-RPC 2.0)
OpenAPI 3.1: `https://gazette.mellowdata.net/openapi.json`
Portal: `https://mellowdata.net/arabic-official-gazette-api`

## Endpoints & MCP Tools

- `GET /v1/health`: Covered jurisdictions (`QA`, `EG`), live decree counts, and source list (public).
- `GET /v1/gazette` (`search_arabic_gazette`): Filter by `q`, `jurisdiction` (`QA`, `EG`), `sector`, `doc_type`, `year`, `since`, `limit`, `offset`. Returns Arabic title plus English summary, tags, and official portal URL. Raw government PDFs are never mirrored.
- `GET /v1/gazette/{doc_id}` (`get_gazette_document`): Full structured metadata for one decree.
- `GET / POST / DELETE /v1/alerts`: Per-tenant keyword alert watches isolated by API key, marketplace buyer header, or `X-Alert-Token`.
