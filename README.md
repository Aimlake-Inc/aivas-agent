# AIVAS Agent

**From conversation to completed work.**

Aimlake’s agentic AI business operator — conversational intelligence and approval-gated execution across your subscribed AIVAS applications.

Client Space (production): https://app.aimlake.com/aivas-agent  
**$49 CAD/month** · Proprietary · Hosted on Aimlake Cloud

## Mission

Give every organization one AI operator that reasons over live business context, recommends practical next steps, and executes supported work only within subscriptions, roles, and approval policies — without replacing the underlying AIVAS products teams already use.

## Business model

| Surface | Cost |
|---|---|
| **AIVAS Agent** subscription | **$49 CAD / month** (per Client Space) |
| Subscribed AIVAS applications | Separate product SKUs as needed |
| **AIVAS Connect** (external AI / MCP clients) | Included with eligible products — does **not** include Agent chat or inference |

Agent orchestration on Aimlake Cloud requires an active **AIVAS Agent** entitlement. OSS AIVAS apps (Forms, Tasks, Bookings, etc.) remain free to self-host; bring your own MCP client and keys when not on Aimlake Cloud.

See [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md).

## Status

Plan locked; **build as needed**. Live inference, MCP gateway, and chat ship today from **Aimlake API** (`apps/assistant`) and **Client Space** (portal chat + marketing). This repository is the long-term home for extracted Agent services and documentation.

- [`docs/PLAN.md`](docs/PLAN.md)
- [`docs/API.md`](docs/API.md)
- [`docs/MCP.md`](docs/MCP.md)
- [`docs/SELF_HOSTING.md`](docs/SELF_HOSTING.md)
- [`docs/SECURITY_PRIVACY.md`](docs/SECURITY_PRIVACY.md)
- [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md)

## Monorepo

| Path | Role |
|---|---|
| `apps/` | api, worker, dashboard, mcp-server (extraction targets) |
| `packages/` | agent-runtime, approval-engine, shared-types |
| `sdk/` | javascript, python |
| `infrastructure/` | docker, aws |
| `tests/` | unit + integration |

Stack direction: FastAPI or Django service boundary · PostgreSQL · Valkey · Next.js operator UI · OpenAPI 3.1 · MCP tool gateway shared with AIVAS Connect.

## Core capabilities

- Conversational intelligence across subscribed apps
- Cross-application orchestration via MCP tool registry
- Approval queue before high-impact mutations
- Entitlement-aware tool gates (org subscription + user seat)
- Execution monitoring and audit in Client Space
- Separate from **AIVAS Connect** external AI integrations

## Related code (today)

| Area | Location |
|---|---|
| Chat, tools, approvals API | `platform/api/apps/assistant/` |
| MCP registry + gateway | `platform/api/apps/assistant/mcp/` |
| Client Space UI | `business/customer-portal/portal/` (`AivasAgentChat`, `/aivas-agent`) |
| Catalogue / billing | `platform/api/apps/catalogue/` (`slug: aivas-agent`) |

## License

Proprietary — see [`LICENSE`](LICENSE). © Aimlake Inc.