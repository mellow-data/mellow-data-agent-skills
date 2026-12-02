---
name: mellow-ats-jobs
description: Direct live job postings across 166 Greenhouse, Lever, Ashby, and SmartRecruiters career boards with annualized USD salaries and remote flags.
---

# Mellow Multi-ATS Jobs Skill

- Base URL: `https://jobs.mellowdata.net`
- Remote MCP (Streamable HTTP JSON-RPC 2.0): `https://jobs.mellowdata.net/mcp`
- OpenAPI 3.1: `https://jobs.mellowdata.net/openapi.json`
- Live Health & Counts: `https://jobs.mellowdata.net/v1/health` (public)
- Documentation: https://mellowdata.net/ats-jobs

## Verified REST Endpoints

| Method & Route | Query / Path Parameters | JSON Body Fields |
| --- | --- | --- |
| `GET /v1/health` | none | none |
| `GET /v1/stats` | none | none |
| `GET /v1/jobs` | `q`, `ats_platform` (greenhouse/lever/ashby/smartrecruiters), `company`, `department`, `seniority`, `remote_only`, `remote`, `country`, `skill`, `has_salary_only`, `min_salary_usd`, `limit`, `offset` | none |
| `GET /v1/companies` | none | none |

## Verified MCP Tools (`POST https://jobs.mellowdata.net/mcp`)

| MCP Tool Name | Input Properties |
| --- | --- |
| `search_ats_jobs` | `q`, `ats_platform`, `company`, `department`, `seniority`, `remote_only`, `remote`, `country`, `skill`, `has_salary_only`, `min_salary_usd`, `limit` |

## Authentication

`/v1/health`, `/openapi.json`, and MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) are public.
All `/v1/*` data routes and MCP `tools/call` requests require `X-API-Key` or `Authorization: Bearer <key>` (or RapidAPI / API.market / Zyla marketplace headers).
