# AIVAS Agent — MCP & tools

## Two surfaces

| Surface | Endpoint / entry | Entitlement |
|---|---|---|
| **AIVAS Agent** (operator) | Client Space chat + `/api/assistant/aivas/*` | `aivas-agent` subscription |
| **AIVAS Connect** (external AI) | `https://mcp.aimlake.com/mcp` | Eligible product + OAuth connection |

Connect and Agent share tool handlers and approval semantics but **different** auth and billing gates.

## Registry

Tool definitions live in `Aimlake API/apps/assistant/mcp/registry.py`:

- Product-scoped tools (mail, expense, seo, ads, drive, forms, tasks, bookings, …)
- Risk tiers: `none` &lt; `read` &lt; `write` &lt; `high`
- OpenAI-compatible function names for the chat runtime

Gateway: `apps/assistant/mcp/gateway.py` (subscription + seat checks).  
Runtime: `apps/assistant/mcp/runtime.py` (`invoke_tool`, `AgentApproval`).

## Approval policy

Write and high-risk tools create approvals unless policy allows auto-execution. Users resolve approvals in Client Space (Agent UI and Connect-connected clients where applicable).

## MCP server scaffold

`apps/mcp-server/` in this repository is reserved for a future extracted Streamable HTTP worker. Today the protocol for Connect is implemented in `Aimlake API/apps/connect/` per `AIVAS_CONNECT_SPEC.md`.