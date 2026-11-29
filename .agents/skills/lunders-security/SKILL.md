---
name: lunders-security
description: Apply security controls to LUNDER'S authentication, authorization, uploads, forms, APIs, database access, sessions, administrator tools, and customer data.
---
# Security Rules

## Threat-aware implementation
- Map sensitive assets, trust boundaries, entry points, and roles before changing security-sensitive code.
- Validate all input on the server; client validation is only a usability aid.
- Apply authentication and authorization checks to every protected resource and operation.
- Enforce ownership and role permissions server-side.
- Protect against XSS, CSRF, SQL injection, injection flaws, and insecure direct object references.
- Use parameterized database queries and context-appropriate output encoding.
- Store passwords with a suitable password hashing algorithm.
- Secure sessions and cookies using framework-supported protections.
- Rate-limit login, password recovery, uploads, and other abuse-prone endpoints.
- Keep secrets server-side and out of logs, commits, screenshots, and client bundles.
- Avoid exposing customer records, private notes, or private file URLs.

## File uploads
- Enforce file size, extension, content type/signature, and safe generated filenames.
- Store uploads outside executable/public paths where possible.
- Apply private access controls and expiring download URLs.
- Never execute uploaded files or trust embedded metadata.

## Change safety
- Review dependencies and permissions before adding them.
- Do not weaken security to bypass a failing test.
- Do not perform destructive migrations or account changes without an approved recovery plan.

## Verification
Test unauthenticated access, wrong roles, cross-customer access, malformed input, upload abuse, rate limits, and secret leakage. Report any untested areas.