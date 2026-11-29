---
name: lunders-delivery-workflow
description: Manage phased LUNDER'S delivery, progress reports, documentation, owner approvals, evidence, and safe branch or release practices.
---
# Delivery Workflow

## Before work
- Confirm the task, acceptance criteria, current branch, and working tree.
- Inspect uncommitted changes and avoid overwriting them.
- Create or use a dedicated feature branch when appropriate.
- Do not work directly on the production branch unless explicitly instructed.

## After every phase report
- Files changed.
- Features completed.
- Features remaining.
- Known issues and risks.
- Commands and test results.
- Screenshots or other evidence where useful.
- Decisions requiring owner approval.
- Recommended next step.

## Approval gates
- Do not merge into main or production without explicit owner approval.
- Do not deploy to production without explicit approval.
- Do not run destructive database operations without approval and a recovery plan.
- Do not start a dependent phase while blocking issues remain unreported.

## Delivery quality
- Keep docs updated.
- Do not hide incomplete work.
- Do not claim completion without evidence.
- Provide a concise handoff with exact branch and commit references.