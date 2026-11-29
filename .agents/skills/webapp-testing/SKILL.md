---
name: webapp-testing
description: Test real web applications and user journeys with browser automation. Use when verifying pages, forms, navigation, checkout, admin workflows, responsive behavior, browser errors, or screenshots.
---
# Web Application Testing

## Goal
Verify the running application as a user would experience it. Prefer the repository's existing test framework and browser tooling. Use Playwright when installed or available through an approved environment.

## Workflow
1. Inspect package scripts, test configuration, routes, and current implementation before choosing commands.
2. Start the app using its documented command and wait for a confirmed ready state.
3. Test real flows, not only isolated component rendering.
4. Capture desktop and mobile screenshots for visually important changes.
5. Inspect console errors, failed network requests, and server logs.
6. Report exact commands, pass/fail results, skipped checks, and environmental limitations.

## LUNDER critical journeys
- Homepage navigation and entry points.
- Product catalog, search, filters, and sorting.
- Product detail, gallery, and 3D-viewer fallback.
- Add to cart, edit quantity, remove item, checkout, and confirmation.
- Custom printing request, validation, upload, and submission.
- Order tracking and customer-facing status.
- Administrator login, product management, order management, quotations, and content settings.

## Assertions
- Buttons and links perform the action their labels promise.
- Forms validate invalid and valid inputs and show understandable feedback.
- Loading, empty, error, success, and disabled states are handled.
- Duplicate submissions do not create duplicate orders or requests.
- Customer-private information and admin-only controls are not exposed publicly.
- Keyboard navigation and responsive layouts work.

## Rules
- Never claim a flow passed if it was not executed.
- Do not silently alter production data to make tests pass.
- Use test accounts and isolated test data.
- Do not upload customer files to unapproved services.
- If browser automation is unavailable, state that limitation and perform the strongest available checks.