---
name: mellow-arabic-gazette
description: Bilingual Arabic/English decrees from Qatar Al Meezan and Egypt Manshurat with official government deep links and per-tenant keyword alerts.
---

# Mellow Arabic Official Gazette Skill

- Base URL: `https://gazette.mellowdata.net`
- Remote MCP (Streamable HTTP JSON-RPC 2.0): `https://gazette.mellowdata.net/mcp`
- OpenAPI 3.1: `https://gazette.mellowdata.net/openapi.json`
- Live Health & Counts: `https://gazette.mellowdata.net/v1/health` (public)
- Documentation: https://mellowdata.net/arabic-official-gazette-api

## Verified REST Endpoints

| Method & Route | Query / Path Parameters | JSON Body Fields |
| --- | --- | --- |
| `GET /v1/health` | none | none |
| `GET /v1/decrees` | `q`, `jurisdiction`, `sector`, `source` (almeezan_qa/manshurat_org), `instrument_type`, `year`, `from_date`, `to_date`, `effective_after`, `sort` (publish_desc/publish_asc/effective_desc/year_desc), `limit`, `offset` | none |
| `GET /v1/decrees/{decree_id}` | `decree_id` | none |
| `GET /v1/decrees/export.csv` | `q`, `jurisdiction`, `sector`, `source` (almeezan_qa/manshurat_org), `year`, `from_date`, `to_date`, `limit` | none |
| `GET /v1/alerts` | `X-Alert-Token` | none |
| `POST /v1/alerts` | `X-Alert-Token` | `rule_name`, `jurisdictions`, `sectors`, `keywords`, `delivery_channel`, `delivery_target` |
| `DELETE /v1/alerts/{rule_id}` | `X-Alert-Token`, `rule_id` | none |
| `GET /v1/alerts/{rule_id}/matches` | `X-Alert-Token`, `rule_id`, `limit` | none |

## Verified MCP Tools (`POST https://gazette.mellowdata.net/mcp`)

| MCP Tool Name | Input Properties |
| --- | --- |
| `search_arabic_decrees` | `q`, `jurisdiction`, `sector`, `source`, `year`, `from_date`, `to_date`, `effective_after`, `sort`, `limit`, `offset` |
| `get_decree_detail` | `decree_id` |
| `export_decrees_csv` | `q`, `jurisdiction`, `sector`, `from_date`, `limit` |
| `list_alert_rules` | none |
| `create_alert_rule` | `rule_name`, `jurisdictions`, `sectors`, `keywords`, `delivery_channel`, `delivery_target` |
| `get_gazette_health` | none |

## Valid Sector Values

Allowed `sector` / `sectors` values: `finance`, `labor`, `tax`, `real_estate`, `tech`, `customs`, `corporate`, `general`. Raw government PDFs are never mirrored.

## Authentication

`/v1/health`, `/openapi.json`, and MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) are public.
All `/v1/*` data routes and MCP `tools/call` requests require `X-API-Key` or `Authorization: Bearer <key>` (or RapidAPI / API.market / Zyla marketplace headers).
