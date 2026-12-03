# Deployment — AIVAS Agent

## Aimlake Cloud (supported)

AIVAS Agent is **hosted only** on Aimlake Cloud.

1. Sign in to https://app.aimlake.com
2. Subscribe to **AIVAS Agent** ($49 CAD/month) and any applications Agent should orchestrate
3. Open https://app.aimlake.com/aivas-agent

No on-premise or self-hosted Agent runtime is offered under the standard product SKU (see G2 / marketplace listing: deployment = hosted).

## Self-hosted alternatives

Teams running **open-source AIVAS apps** (Forms, Tasks, Bookings) on their own infrastructure may:

- Use REST and MCP from those repositories directly
- Connect external AI platforms via their own MCP client and API keys
- Evaluate **AIVAS Connect** when using Aimlake-managed products with third-party AI clients

Those paths do **not** include Aimlake-managed Agent inference, the Client Space operator UI, or Aimlake’s unified approval queue.

## Local development

This repository’s `docker-compose.yml` is a **future extraction scaffold**, not a production self-host kit. For today’s Agent behaviour, run **Aimlake API** + **Client Space** from the main Aimlake workspace.