# Skills Index

This package contains **23 skills**: the 19 skills in the supplied LUNDER package plus 4 additional operational skills.

## Phase 1 — Foundation
1. lunders-project-rules — source of truth, constraints, safe implementation.
2. lunders-design-system — visual identity and reusable UI.
3. web-artifacts-builder — interface implementation.
4. webapp-testing — browser-based user-flow testing.

## Phase 2 — 3D Experience
5. lunders-cinematic-3d — cinematic scenes and product viewers.
6. lunders-threejs-performance — WebGL and GPU performance.
7. lunders-accessibility — accessibility across UI and 3D.

## Phase 3 — Commerce and Security
8. lunders-ecommerce — catalog, cart, checkout, orders.
9. lunders-custom-orders — custom requests and manual quotations.
10. lunders-security — authentication, authorization, uploads, privacy.

## Phase 4 — Administration and Content
11. lunders-admin-dashboard — private admin workflows.
12. lunders-content-management — editable site content and settings.

## Phase 5 — Quality and Delivery
13. lunders-mobile-performance — modest devices and slow networks.
14. lunders-testing — quality gates and test reporting.
15. lunders-delivery-workflow — phased handoff and approvals.
16. code-review-skill — code review.
17. document-skills — technical documentation.
18. skill-creator — authoring and auditing skills.
19. mcp-builder — approved MCP integrations only.

## Additional LUNDER skills
20. lunders-database-architecture — schemas, migrations, integrity, RLS.
21. lunders-visual-qa — screenshot-based visual review.
22. lunders-seo-growth — technical SEO and measured conversion.
23. lunders-deployment-ops — deployment, backups, smoke tests, rollback.

## Minimum starter set
For an initial website build, begin with lunders-project-rules, lunders-design-system, web-artifacts-builder, webapp-testing, skill-creator, and lunders-cinematic-3d.

Add remaining skills when the task enters their domain. This is an activation sequence, not a requirement to load all 23 into every prompt.

## Naming and structure
Every skill uses .agents/skills/<name>/SKILL.md. The YAML name must exactly match its folder name. Descriptions identify the intended activation context.