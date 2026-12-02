# Mellow Data Agent Skills

Open-source `SKILL.md` packages generated directly from the live OpenAPI 3.1 specs and MCP `tools/list` manifests of Mellow Data's five public-record APIs.

Portal and documentation: https://mellowdata.net
Contact: hello@mellowdata.net
GitHub organization: https://github.com/mellow-data

## Included Skills

| Skill Folder | Base URL | Verified REST Routes | Verified MCP Tools |
| --- | --- | --- | --- |
| `skills/mellow-public-records/SKILL.md` | `https://api.mellowdata.net` | `/v1/brands`, `/v1/podcasts`, `/v1/uk-filings`, `/v1/dot-bids`, `/v1/deq-permits`, `/v1/epa-labels` | `search_brands`, `search_podcast_sponsors`, `search_uk_filings`, `search_dot_bid_tabs`, `search_deq_air_permits`, `search_epa_pesticide_labels` |
| `skills/mellow-ats-jobs/SKILL.md` | `https://jobs.mellowdata.net` | `/v1/stats`, `/v1/jobs`, `/v1/companies` | `search_ats_jobs` |
| `skills/mellow-visual-trademark-watch/SKILL.md` | `https://ip.mellowdata.net` | `/v1/marks`, `/v1/similar/{office}/{id}`, `/v1/visual-search`, `/v1/watch`, `/v1/watch/{watch_id}`, `/v1/watch/{watch_id}/alerts` | `search_ip_marks`, `find_similar_marks`, `visual_clearance_search`, `list_watch_portfolio`, `create_watch_item`, `list_collision_alerts` |
| `skills/mellow-arabic-gazette/SKILL.md` | `https://gazette.mellowdata.net` | `/v1/decrees`, `/v1/decrees/{decree_id}`, `/v1/decrees/export.csv`, `/v1/alerts`, `/v1/alerts/{rule_id}`, `/v1/alerts/{rule_id}/matches` | `search_arabic_decrees`, `get_decree_detail`, `export_decrees_csv`, `list_alert_rules`, `create_alert_rule`, `get_gazette_health` |
| `skills/mellow-expiring-domains/SKILL.md` | `https://domains.mellowdata.net` | `/v1/domains`, `/v1/domains/{domain}`, `/v1/clean-picks` | `search_expiring_domains`, `inspect_domain_history`, `get_clean_domain_picks`, `get_dataset_health` |

## Authentication

Every `/v1/health`, `/openapi.json`, and MCP discovery method (`initialize`, `notifications/initialized`, `tools/list`) is public.
Calling `/v1/*` data routes or MCP `tools/call` requires an API key via `X-API-Key` or `Authorization: Bearer <key>`, or marketplace headers on RapidAPI, API.market, or Zyla API Hub.

## Quick Install

Clone the repository and copy any skill folder into your agent's skills directory (for example `~/.claude/skills/`, `~/.gemini/config/skills/`, or `.cursor/skills/`):

```bash
git clone https://github.com/mellow-data/mellow-data-agent-skills.git
```
