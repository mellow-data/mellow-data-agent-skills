---
name: mellow-expiring-domains
description: Audit active unexpired GoDaddy closeout domains against Wayback Machine historical snapshots to screen out spam plus redirect hijacks and doorway domains via REST or Remote MCP.
---

# Mellow Expiring Domain Spam Score Skill

Base URL: `https://domains.mellowdata.net`
Remote MCP: `https://domains.mellowdata.net/mcp` (Streamable HTTP JSON-RPC 2.0)
OpenAPI 3.1: `https://domains.mellowdata.net/openapi.json`
Portal: `https://mellowdata.net/expiring-domain-spam-api`

## Endpoints & MCP Tools

- `GET /v1/health`: Active closeout window, scored domain count, clean pick count, and Wayback snapshot count (public).
- `GET /v1/domains` (`search_expiring_domains`): Filter active closeout auctions by `verdict` (`CLEAN`, `REVIEW`, `SPAM`), `max_spam_score`, `tld`, `max_price_usd`, `min_wayback_snapshots`, `include_expired`, `q`, `limit`, `offset`.
- `GET /v1/domains/{domain}` (`inspect_expiring_domain`): Full Wayback timeline and spam signal breakdown for a single domain.
