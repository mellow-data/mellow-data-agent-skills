---
name: mellow-public-records
description: Six weekly-updated public record datasets (US DOT highway bid tabs, US EPA PPLS pesticide labels, US state DEQ air permits, UK Companies House PDF financials, corporate e-commerce brands, plus B2B podcast sponsors).
---

# Mellow Public Records Skill

- Base URL: `https://api.mellowdata.net`
- Remote MCP (Streamable HTTP JSON-RPC 2.0): `https://api.mellowdata.net/mcp`
- OpenAPI 3.1: `https://api.mellowdata.net/openapi.json`
- Live Health & Counts: `https://api.mellowdata.net/v1/health` (public)
- Documentation: https://mellowdata.net

## Verified REST Endpoints

| Method & Route | Query / Path Parameters | JSON Body Fields |
| --- | --- | --- |
| `GET /v1/health` | none | none |
| `GET /v1/brands` | `q`, `platform`, `business_model`, `country`, `app`, `verified_corporate`, `has_b2b`, `limit`, `offset` | none |
| `GET /v1/podcasts` | `q`, `category`, `sponsor`, `extraction_source`, `min_sponsors`, `limit`, `offset` | none |
| `GET /v1/uk-filings` | `q`, `company_number`, `sic_code`, `min_turnover_gbp`, `min_net_assets_gbp`, `scanned_only`, `accounting_verified`, `limit`, `offset` | none |
| `GET /v1/dot-bids` | `q`, `state`, `record_type` (pay_item/contract_bid), `pay_item_code`, `contractor`, `winning_only`, `limit`, `offset` | none |
| `GET /v1/deq-permits` | `q`, `state`, `record_type` (emission_unit/facility_permit), `equipment_category`, `data_center_only`, `major_title_v`, `limit`, `offset` | none |
| `GET /v1/epa-labels` | `q`, `epa_reg_no`, `record_type` (label_rule/ppis_crop_pest_rule), `crop_site`, `signal_word`, `max_rei_hours`, `limit`, `offset` | none |

## Verified MCP Tools (`POST https://api.mellowdata.net/mcp`)

| MCP Tool Name | Input Properties |
| --- | --- |
| `search_brands` | `q`, `platform`, `business_model`, `country`, `app`, `verified_corporate`, `has_b2b`, `limit`, `offset` |
| `search_podcast_sponsors` | `q`, `category`, `sponsor`, `extraction_source`, `min_sponsors`, `limit`, `offset` |
| `search_uk_filings` | `q`, `company_number`, `sic_code`, `min_turnover_gbp`, `min_net_assets_gbp`, `scanned_only`, `accounting_verified`, `limit`, `offset` |
| `search_dot_bid_tabs` | `q`, `state`, `record_type`, `pay_item_code`, `contractor`, `winning_only`, `limit`, `offset` |
| `search_deq_air_permits` | `q`, `state`, `record_type`, `equipment_category`, `data_center_only`, `major_title_v`, `limit`, `offset` |
| `search_epa_pesticide_labels` | `q`, `epa_reg_no`, `record_type`, `crop_site`, `signal_word`, `max_rei_hours`, `limit`, `offset` |

## Authentication

`/v1/health`, `/openapi.json`, and MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) are public.
All `/v1/*` data routes and MCP `tools/call` requests require `X-API-Key` or `Authorization: Bearer <key>` (or RapidAPI / API.market / Zyla marketplace headers).
