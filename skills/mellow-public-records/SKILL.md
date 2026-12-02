---
name: mellow-public-records
description: Query Mellow Data's six public-record datasets (US DOT highway bid tabs, US EPA pesticide labels, US DEQ Title V air permits, UK Companies House PDF financials, corporate e-commerce brands, and B2B podcast sponsors) via REST or Streamable HTTP MCP.
---

# Mellow Public Records Skill

Base URL: `https://api.mellowdata.net`
Remote MCP: `https://api.mellowdata.net/mcp` (Streamable HTTP JSON-RPC 2.0)
OpenAPI 3.1: `https://api.mellowdata.net/openapi.json`
Portal: `https://mellowdata.net`

## Endpoints & MCP Tools

| Route | MCP Tool | Records | Primary Filters |
| --- | --- | ---: | --- |
| `GET /v1/dot-bids` | `search_dot_bid_tabs` | 34,396 | `state` (`FL`,`VA`,`NY`), `pay_item_code`, `contractor`, `winning_only`, `record_type` |
| `GET /v1/brands` | `search_brands` | 30,330 | `platform`, `business_model`, `app`, `country`, `verified_corporate`, `q` |
| `GET /v1/epa-labels` | `search_epa_pesticide_labels` | 9,244 | `epa_reg_no`, `crop_site`, `signal_word`, `max_rei_hours`, `record_type`, `q` |
| `GET /v1/uk-filings` | `search_uk_filings` | 4,991 | `company_number`, `sic_code`, `scanned_only`, `min_net_assets_gbp`, `q` |
| `GET /v1/deq-permits` | `search_deq_air_permits` | 4,761 | `state`, `equipment_category`, `fuel_type`, `data_centers_only`, `q` |
| `GET /v1/podcasts` | `search_podcast_sponsors` | 4,754 | `brand`, `domain`, `category`, `extraction_source`, `has_promo_code`, `q` |

## Usage Rules

1. Call `GET https://api.mellowdata.net/v1/health` first (no auth needed) to confirm live row counts.
2. Pass `X-API-Key: $MELLOW_API_KEY` (or `Authorization: Bearer $MELLOW_API_KEY`) on `/v1/*` and MCP `tools/call`.
3. Keep `limit` bounded (`<= 100`) and paginate with `offset`.
