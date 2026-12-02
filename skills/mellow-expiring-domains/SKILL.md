---
name: mellow-expiring-domains
description: Active GoDaddy closeout domains scored against Wayback Machine history for spam plus redirect hijack and doorway signals.
---

# Mellow Expiring Domain Spam Score Skill

- Base URL: `https://domains.mellowdata.net`
- Remote MCP (Streamable HTTP JSON-RPC 2.0): `https://domains.mellowdata.net/mcp`
- OpenAPI 3.1: `https://domains.mellowdata.net/openapi.json`
- Live Health & Counts: `https://domains.mellowdata.net/v1/health` (public)
- Documentation: https://mellowdata.net/expiring-domain-spam-api

## Verified REST Endpoints

| Method & Route | Query / Path Parameters | JSON Body Fields |
| --- | --- | --- |
| `GET /v1/health` | none | none |
| `GET /v1/domains` | `q`, `tld`, `source` (godaddy_closeout), `classification` (clean_legit/parked/pbn_link_farm/casino_pharma_hijack/foreign_repurpose/adult_malware), `max_spam_score`, `min_spam_score`, `min_age`, `max_price`, `min_as`, `min_ref_domains`, `clean_only`, `sort` (authority_desc/spam_asc/spam_desc/price_asc/age_desc/ending_soon), `limit`, `offset` | none |
| `GET /v1/domains/{domain}` | `domain` | none |
| `GET /v1/clean-picks` | `tld`, `source` (godaddy_closeout), `max_spam_score`, `min_age`, `max_price`, `min_as`, `min_ref_domains`, `limit`, `offset` | none |

## Verified MCP Tools (`POST https://domains.mellowdata.net/mcp`)

| MCP Tool Name | Input Properties |
| --- | --- |
| `search_expiring_domains` | `q`, `tld`, `source`, `classification`, `max_spam_score`, `min_age`, `max_price`, `min_as`, `min_ref_domains`, `sort`, `limit`, `offset` |
| `inspect_domain_history` | `domain` |
| `get_clean_domain_picks` | `tld`, `max_spam_score`, `min_age`, `max_price`, `min_as`, `limit` |
| `get_dataset_health` | none |

## Authentication

`/v1/health`, `/openapi.json`, and MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) are public.
All `/v1/*` data routes and MCP `tools/call` requests require `X-API-Key` or `Authorization: Bearer <key>` (or RapidAPI / API.market / Zyla marketplace headers).
