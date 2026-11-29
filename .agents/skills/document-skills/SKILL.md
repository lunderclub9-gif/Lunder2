---
name: document-skills
description: Write and maintain clear technical documentation, implementation plans, architecture notes, user guides, deployment instructions, and phase reports.
---
# Documentation

## Principles
- Explain purpose and audience before implementation details.
- Keep documentation aligned with actual code and configuration.
- Prefer concise, task-oriented steps.
- Distinguish verified behavior from assumptions and planned work.
- Never include secrets, private customer data, or production tokens.

## Documents to maintain when relevant
- README and local setup.
- Architecture and data-flow overview.
- Environment variable reference with names and safe placeholders only.
- Database schema and migration notes.
- API and integration behavior.
- Admin and customer workflows.
- Backup, restore, deployment, and rollback instructions.
- Known limitations and operational runbooks.

## Update workflow
1. Inspect the current implementation and existing docs.
2. Update the smallest relevant document.
3. Verify commands, paths, routes, and names against the repository.
4. Mark unverified steps as unverified rather than guessing.
5. Summarize documentation changes in the delivery report.