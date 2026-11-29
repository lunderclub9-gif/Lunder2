---
name: lunders-testing
description: Plan and execute LUNDER'S quality checks before delivery, including lint, type checking, unit, integration, end-to-end, build, accessibility, performance, and security tests.
---
# Testing Rules

## First inspect
Read package scripts and existing test configuration. Do not assume commands or frameworks. Prefer existing project tooling and avoid adding large dependencies without justification.

## Required checks when supported
- Lint.
- Type checking.
- Unit tests.
- Integration tests.
- Production build.
- Relevant end-to-end tests.
- Accessibility checks.
- Performance checks.
- Security/dependency checks.
- Desktop and mobile responsive checks.

## Critical journeys
- Homepage and navigation.
- Product catalog and product detail.
- Add to cart, cart editing, and checkout.
- Custom request and file upload.
- Order tracking.
- Administrator login and authorization.
- Product and order management.
- Custom request review and manual quotation.

## Reporting
For every check, report exact command, result, and relevant output. Separate passed, failed, skipped, and blocked checks. Do not invent a test result or hide flaky failures.

## Data safety
Use isolated test data. Never run destructive tests against production or modify live customer/order data without explicit approval.