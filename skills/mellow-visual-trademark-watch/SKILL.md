---
name: mellow-visual-trademark-watch
description: Run UKIPO trademark and WIPO Hague industrial design searches, visual vector similarity by registration ID or precomputed DINOv2/OpenCLIP embeddings, phonetic screening, and per-tenant watchlists via REST or Remote MCP.
---

# Mellow Visual Trademark & Design Watch Skill

Base URL: `https://ip.mellowdata.net`
Remote MCP: `https://ip.mellowdata.net/mcp` (Streamable HTTP JSON-RPC 2.0)
OpenAPI 3.1: `https://ip.mellowdata.net/openapi.json`
Portal: `https://mellowdata.net/visual-trademark-watch`

## Endpoints & MCP Tools

- `GET /v1/health`: Live mark/design counts, indexed DINOv2 (768d) and OpenCLIP (512d) view counts plus latest bulletin date (public).
- `GET /v1/marks` (`search_trademarks`): Search 213,651 UKIPO trademarks and WIPO Hague designs by `q`, `phonetic`, `jurisdiction` (`UKIPO`, `WIPO_HAGUE`), `ip_type` (`trademark`, `design`), `nice_class`, `locarno_class`, `has_image`, `limit`, `offset`.
- `GET /v1/similar/{jurisdiction}/{application_number}` (`find_similar_marks`): Live dual-vector visual similarity for an indexed registration (for example `UKIPO/UK00004474902` or `WIPO_HAGUE/DM/241655`).
- `POST /v1/visual-search` (`visual_trademark_search`): Verbal/phonetic screening (`verbal_text`) or live vector search with precomputed `dinov2_vector` (768d) / `clip_vector` (512d) arrays. On-the-fly raw image URL embedding is not executed on the edge Worker.
- `GET / POST / DELETE /v1/watch`: Per-tenant watchlists isolated by API key or marketplace buyer identity (`X-Watch-Token` fallback).
