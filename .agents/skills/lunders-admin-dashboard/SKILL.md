---
name: lunders-admin-dashboard
description: Build and review LUNDER'S private administration dashboard for products, inventory, orders, custom requests, quotations, content, SEO, settings, analytics, and operational workflows.
---
# Administration Dashboard

## Scope
Use the Master Project Prompt to determine which modules are in scope. Candidate areas include:
- Dashboard overview and analytics.
- Products, categories, images, 3D models, variants, materials, and inventory.
- Orders, customers, custom printing requests, quotations, production, and delivery.
- Reviews and customer-visible content.
- Homepage sections, brand identity, SEO, contact, and social settings.
- Media library, backups, administrator settings, and activity log.

Do not build every listed module automatically if the master specification excludes it.

## UX
- Keep navigation clear and operations fast.
- Provide search, filtering, pagination, and useful empty states.
- Use clear forms, validation, save feedback, and error recovery.
- Require confirmation for destructive actions.
- Provide edit/delete/download controls only when the operation is implemented and authorized.
- Avoid requiring source-code edits for normal content management.

## Security
- Require authenticated administrator access.
- Enforce authorization on the server for every operation.
- Protect customer and order data.
- Log sensitive administrative actions.
- Do not permit public administrator registration.
- Never rely only on hidden UI controls for authorization.

## Verification
Test role restrictions, CRUD flows, destructive confirmations, uploads/downloads, audit records, and failure states.