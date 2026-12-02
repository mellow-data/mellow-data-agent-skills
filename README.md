# Mellow Data Agent Skills

Open-source `SKILL.md` packages for AI coding and research agents (Claude Code, Cursor, Codex, Antigravity) to query Mellow Data's five structured public-record REST APIs and Streamable HTTP MCP servers.

Portal and documentation: https://mellowdata.net
Contact: hello@mellowdata.net
GitHub organization: https://github.com/mellow-data

## Included Skills

| Skill Folder | Endpoint | Live Scope |
| --- | --- | --- |
| `skills/mellow-public-records/SKILL.md` | `https://api.mellowdata.net` (`/mcp`, `/v1/*`) | 88,476 rows across US DOT highway bid tabs, US EPA pesticide labels, US state DEQ Title V air permits, UK Companies House PDF financials, corporate e-commerce brands, plus B2B podcast sponsors. |
| `skills/mellow-ats-jobs/SKILL.md` | `https://jobs.mellowdata.net` (`/mcp`, `/v1/jobs`) | 18,801 live roles across 166 Greenhouse, Lever, Ashby, and SmartRecruiters boards with annualized USD salaries and remote classification. |
| `skills/mellow-visual-trademark-watch/SKILL.md` | `https://ip.mellowdata.net` (`/mcp`, `/v1/marks`) | 213,651 UKIPO trademarks and WIPO Hague designs (118,678 DINOv2/OpenCLIP vector-indexed views) plus phonetic clearance and watchlists. |
| `skills/mellow-arabic-gazette/SKILL.md` | `https://gazette.mellowdata.net` (`/mcp`, `/v1/gazette`) | 240 bilingual Arabic/English decrees from Qatar Al Meezan and Egypt Manshurat with official deep links and per-tenant alert watches. |
| `skills/mellow-expiring-domains/SKILL.md` | `https://domains.mellowdata.net` (`/mcp`, `/v1/domains`) | Active GoDaddy closeout domains scored against Wayback Machine history for spam plus redirect hijack and doorway signals. |

## Authentication

Every `/v1/health`, `/openapi.json`, and MCP discovery method (`initialize`, `notifications/initialized`, `tools/list`) is public.
Calling `/v1/*` data routes or MCP `tools/call` requires an API key via `X-API-Key` or `Authorization: Bearer <key>`, or marketplace headers on RapidAPI, API.market, or Zyla API Hub.

## Quick Install

Clone the repository and copy any skill folder into your agent's skills directory (for example `~/.claude/skills/`, `~/.gemini/config/skills/`, or `.cursor/skills/`):

```bash
git clone https://github.com/mellow-data/mellow-data-agent-skills.git
```
