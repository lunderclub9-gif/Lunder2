---
name: lunders-ecommerce
description: Build and review LUNDER'S real ecommerce workflows, including catalog, product pages, variants, inventory, cart, checkout, orders, delivery configuration, and tracking.
---
# Ecommerce Rules

## Product experience
- Provide catalog browsing, categories, search, filtering, and sorting where required by the Master Project Prompt.
- Display prices clearly in DZD.
- Show real stock/availability information; never invent inventory.
- Support only product variants and options that the data model and business process genuinely support.
- Show a 3D viewer only when a valid model exists; provide an image gallery fallback.

## Cart and checkout
- Support quantity changes and item removal.
- Recalculate totals on the trusted server side.
- Validate customer and order data on the server.
- Prevent duplicate order submission using a robust idempotency strategy.
- Show clear validation, loading, failure, and confirmation states.
- Do not show an order as placed until the server confirms persistence.

## Business rules
- Delivery methods and fees must be configurable and owner-confirmed.
- Cash on delivery may be offered only when enabled by the owner.
- Do not invent payment providers, delivery companies, taxes, legal terms, or availability.
- Preserve customer privacy and avoid exposing internal notes.

## Verification
Test catalog, product detail, cart, checkout validation, duplicate submissions, order persistence, and customer confirmation using isolated test data.