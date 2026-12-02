---
name: mellow-visual-trademark-watch
description: UKIPO trademarks and WIPO Hague international designs with DINOv2 (768d) and OpenCLIP (512d) similarity lookup plus phonetic search and per-tenant watchlists.
---

# Mellow Visual Trademark & Design Watch Skill

- Base URL: `https://ip.mellowdata.net`
- Remote MCP (Streamable HTTP JSON-RPC 2.0): `https://ip.mellowdata.net/mcp`
- OpenAPI 3.1: `https://ip.mellowdata.net/openapi.json`
- Live Health & Counts: `https://ip.mellowdata.net/v1/health` (public)
- Documentation: https://mellowdata.net/visual-trademark-watch

## Verified REST Endpoints

| Method & Route | Query / Path Parameters | JSON Body Fields |
| --- | --- | --- |
| `GET /v1/health` | none | none |
| `GET /v1/marks` | `q`, `phonetic`, `office` (UKIPO/WIPO_HAGUE), `ip_type` (trademark/design), `nice_class`, `locarno_class`, `madrid_only`, `has_image`, `pub_after`, `limit`, `offset` | none |
| `GET /v1/similar/{office}/{id}` | `office` (UKIPO/WIPO_HAGUE), `id`, `target_office` (UKIPO/WIPO_HAGUE), `ip_type` (trademark/design), `top_k` | none |
| `POST /v1/visual-search` | none | `dinov2_vector`, `clip_vector`, `record_id`, `registration_number`, `verbal_text`, `office`, `ip_type`, `nice_classes`, `locarno_classes`, `top_k` |
| `GET /v1/watch` | `X-Watch-Token`, `limit` | none |
| `POST /v1/watch` | `X-Watch-Token` | `label`, `ip_type`, `verbal_mark`, `reference_image_url`, `nice_classes`, `locarno_classes`, `min_score`, `webhook_url` |
| `DELETE /v1/watch/{watch_id}` | `X-Watch-Token`, `watch_id` | none |
| `GET /v1/watch/{watch_id}/alerts` | `X-Watch-Token`, `watch_id`, `risk_level` (HIGH/MEDIUM/LOW/FALSE_POSITIVE/PENDING), `limit` | none |

## Verified MCP Tools (`POST https://ip.mellowdata.net/mcp`)

| MCP Tool Name | Input Properties |
| --- | --- |
| `search_ip_marks` | `q`, `phonetic`, `office`, `ip_type`, `mark_feature`, `nice_class`, `locarno_class`, `madrid_only`, `has_image`, `pub_after`, `limit`, `offset` |
| `find_similar_marks` | `office`, `id`, `target_office`, `ip_type`, `top_k` |
| `visual_clearance_search` | `record_id`, `registration_number`, `verbal_text`, `office`, `ip_type`, `nice_classes`, `locarno_classes`, `dinov2_vector`, `clip_vector`, `top_k` |
| `list_watch_portfolio` | `limit` |
| `create_watch_item` | `label`, `ip_type`, `verbal_mark`, `reference_image_url`, `nice_classes`, `locarno_classes`, `min_score`, `webhook_url` |
| `list_collision_alerts` | `watch_id`, `risk_level`, `limit` |

## Visual Search Note

`POST /v1/visual-search` supports `verbal_text`, indexed `record_id` / `registration_number`, or precomputed `dinov2_vector` (768d) and `clip_vector` (512d) arrays. On-the-fly raw image URL embedding is not executed on the edge Worker.

## Authentication

`/v1/health`, `/openapi.json`, and MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) are public.
All `/v1/*` data routes and MCP `tools/call` requests require `X-API-Key` or `Authorization: Bearer <key>` (or RapidAPI / API.market / Zyla marketplace headers).
