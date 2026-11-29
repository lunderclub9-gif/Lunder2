---
name: lunders-deployment-ops
description: Prepare and operate safe LUNDER'S deployments, environment configuration, backups, health checks, release notes, and rollback procedures.
---
# Deployment Operations

## Pre-deployment inspection
- Identify hosting provider, production branch, build command, root directory, runtime, environment variables, database, storage, and external integrations.
- Inspect current deployment configuration and recent failures.
- Never print or commit secret values. Report variable names and whether they appear configured only when safely observable.

## Release workflow
1. Confirm target environment and approved branch/commit.
2. Run lint, type checks, tests, and production build supported by the project.
3. Review migrations and data changes separately.
4. Verify required environment variable names and safe configuration.
5. Confirm backup and recovery readiness for stateful changes.
6. Deploy to preview/staging first when available.
7. Smoke-test critical public and admin routes.
8. Request explicit owner approval before production promotion.

## Operations
- Provide health checks and meaningful logs without secrets or customer data.
- Document deployment steps, environment requirements, and rollback limits.
- Prefer rollback to a known-good deployment when safe.
- Never claim a rollback restores database state unless database recovery was also performed and verified.

## Reporting
Record target, branch, commit, build/test results, deployment URL when returned by the provider, smoke-test results, known risks, and approval status.