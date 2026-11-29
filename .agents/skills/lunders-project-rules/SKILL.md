---
name: lunders-project-rules
description: Apply the non-negotiable LUNDER'S 3D STUDIO requirements during every planning, architecture, implementation, ecommerce, 3D, security, testing, and delivery task.
---
# LUNDER'S Project Rules

## Source of truth
1. Read the current LUNDER Master Project Prompt before implementing a feature.
2. Inspect the actual repository, current branch, existing architecture, and current behavior.
3. Treat the Master Project Prompt as product requirements and this skill set as working-method guidance.
4. If the master prompt is missing, do not invent its contents; ask the owner to provide it.

## Non-negotiable rules
- Do not invent products, reviews, prices, payment providers, delivery services, legal policies, taxes, or manufacturing capabilities.
- Do not create fake functionality, dead buttons, fake success messages, or placeholders presented as finished work.
- Do not expose secrets in client-side code, commits, logs, screenshots, or reports.
- Do not perform destructive database migrations or production data changes silently.
- Do not merge into the production/main branch without explicit owner approval.
- Do not overwrite existing work without inspecting it and explaining the impact.

## Customer-facing rules
- Public website language: French only.
- Customer-facing currency: DZD.
- Payment, delivery, and business policies must be configurable and based on owner-provided facts.
- Do not add automatic pricing or automatic 3D file analysis. Uploaded 3D files are references for manual review unless the owner explicitly changes this requirement.

## Working method
- Plan before coding; work in reviewable phases.
- Ask focused questions when a business or architectural decision is unclear.
- Prefer the smallest complete implementation.
- Preserve existing useful behavior.
- Test real user flows and report evidence.
- After each phase, list changed files, completed work, remaining work, known issues, test results, risks, and approvals needed.