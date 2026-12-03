# AIVAS Agent — Plan

Implement **as needed**. This document is the source of truth for product scope.

## Positioning

- **Hottest AIVAS product** — central AI operator for the ecosystem
- First-class application at `app.aimlake.com/aivas-agent`
- **Proprietary** hosted service (not Apache 2.0 self-host)
- **$49 CAD/month** per Client Space
- Distinct from **AIVAS Connect** (OAuth MCP for ChatGPT, Claude, etc.)

## Repository structure

```text
aivas-agent/
├── apps/          api, worker, dashboard, mcp-server
├── packages/      agent-runtime, approval-engine, shared-types
├── sdk/           javascript, python
├── infrastructure/ docker, aws
├── tests/
├── docs/
└── LICENSE (proprietary)
```

## Core capabilities

- Natural-language chat with workspace context
- Tool listing and invocation with risk tiers
- `AgentApproval` workflow for write/high-risk tools
- Org subscription + per-user seat enforcement
- Cross-app tools (Mail, Expense, SEO, Ads, Drive, Forms, Tasks, Bookings, …)
- Traceability in Client Space (chat history, approvals, execution outcomes)

## Customer API (managed today)

Base: `https://api.aimlake.com` (session auth via Client Space)

- `POST /api/assistant/aivas/chat/`
- `GET /api/assistant/aivas/tools/`
- `GET /api/assistant/aivas/approvals/`
- `POST /api/assistant/aivas/approvals/<id>/`

Billing: `POST /api/applications/aivas-agent/checkout/` (+ confirm)

See [`API.md`](API.md). Implementation: `Aimlake API/apps/assistant/`.

## MCP

- **AIVAS Agent** exposes tools through the in-product operator and requires `aivas-agent` entitlement.
- **AIVAS Connect** serves `https://mcp.aimlake.com/mcp` for external AI clients with OAuth — Connect does **not** unlock Agent inference.

Registry and gateway: `apps/assistant/mcp/`. See [`MCP.md`](MCP.md) and `Aimlake API/docs/AIVAS_CONNECT_SPEC.md`.

## Extraction roadmap

1. Document and stabilize APIs (this repo)
2. Move agent-runtime + approval-engine into `packages/`
3. Optional dedicated worker for long-running agent jobs
4. Operator dashboard for enterprise audit exports
5. SDKs for approved integrators only

## Security

Tenant isolation · encryption in transit/rest · RBAC + subscription gates · approval before high impact · audit logs · AI usage limits · alignment with Aimlake AI governance policy.

## Release quality

README · PLAN · API · MCP · SELF_HOSTING · SECURITY · ROADMAP · CHANGELOG · CI (when code lands).