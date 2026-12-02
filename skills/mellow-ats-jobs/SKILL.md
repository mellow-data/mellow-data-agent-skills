---
name: mellow-ats-jobs
description: Query live open tech jobs directly from 166 Greenhouse, Lever, Ashby, and SmartRecruiters company career boards with normalized annualized USD salaries and remote flags via REST or Remote MCP.
---

# Mellow Multi-ATS Jobs Skill

Base URL: `https://jobs.mellowdata.net`
Remote MCP: `https://jobs.mellowdata.net/mcp` (Streamable HTTP JSON-RPC 2.0)
OpenAPI 3.1: `https://jobs.mellowdata.net/openapi.json`
Portal: `https://mellowdata.net/ats-jobs`

## Endpoints & MCP Tools

- `GET /v1/health`: Live board count and total open jobs plus salary-disclosed and remote counts (public).
- `GET /v1/jobs` (`search_ats_jobs`): Filter by `q`, `ats_platform` (`greenhouse`, `lever`, `ashby`, `smartrecruiters`), `company`, `department`, `seniority`, `work_mode` (`remote`, `hybrid`, `onsite`), `remote_only`, `country`, `skill`, `has_salary`, `min_salary_usd`, `posted_within_days`, `limit`, `offset`.
- `GET /v1/companies` (`list_ats_companies`): List indexed company career boards with open role counts.

## Usage Rules

1. Use `has_salary=true` and `min_salary_usd` when screening compensation-transparent openings.
2. Use `posted_within_days=1` for daily job-board ingestion or hiring alerts.
3. Pass `X-API-Key: $MELLOW_JOBS_API_KEY` on `/v1/jobs`, `/v1/companies`, and MCP `tools/call`.
