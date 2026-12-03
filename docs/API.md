# AIVAS Agent — Customer API

**Production** (session-authenticated via Client Space proxy):

Base: `https://api.aimlake.com`

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/assistant/aivas/chat/` | Send messages; receive assistant replies and tool proposals |
| GET | `/api/assistant/aivas/tools/` | List tools available to the user/org |
| GET | `/api/assistant/aivas/approvals/` | List pending and recent approvals |
| POST | `/api/assistant/aivas/approvals/<id>/` | Approve or reject a queued action |

Billing:

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/applications/aivas-agent/checkout/` | Start Stripe checkout |
| POST | `/api/applications/aivas-agent/checkout/confirm/` | Confirm subscription after payment |

Requires:

- Active organization membership
- **`aivas-agent`** subscription for chat and agentic execution
- Per-application entitlements for tools that touch each product

Implementation reference: `Aimlake API/apps/assistant/views.py`, `urls.py`.

OpenAPI: included in Aimlake API schema where exposed; this repo will publish a dedicated `openapi.json` when services are extracted.