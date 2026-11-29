---
name: mcp-builder
description: Design or implement Model Context Protocol tools and external integrations when a specific integration is explicitly required and approved.
---
# MCP Builder

## Approval gate
Do not add an external integration, paid API, hosted service, or data-sharing destination unless the project owner explicitly approved the provider, purpose, cost, and data categories.

## Design workflow
1. Define the exact user need and the smallest tool surface.
2. Identify authentication, permissions, data retention, rate limits, and failure modes.
3. Keep credentials in server-side secret storage; never commit or expose them.
4. Validate all tool inputs and outputs with explicit schemas.
5. Apply least privilege, timeouts, and retries where safe, plus audit logging.
6. Avoid sending customer files, contact details, or order data to unapproved services.
7. Document setup, permissions, cost implications, and removal steps.

## Safety rules
- No paid services without approval.
- No secret or token logging.
- No broad permissions when narrower scopes work.
- No silent data export.
- No hidden background actions.
- Provide a manual fallback when a provider is unavailable.

## Verification
Test successful responses, invalid input, denied permissions, provider outage, and timeout behavior. Clearly identify what was tested.