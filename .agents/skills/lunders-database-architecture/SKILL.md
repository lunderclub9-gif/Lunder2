---
name: lunders-database-architecture
description: Design, inspect, and evolve LUNDER'S database schemas, relations, indexes, constraints, migrations, and data lifecycle safely.
---
# Database Architecture

## Inspect before changing
- Identify the actual database provider, schema, migration tool, migration history, and current production/staging targets.
- Read existing migrations and schema definitions before proposing changes.
- Trace application queries and data ownership before changing tables or columns.
- Identify duplicated tables, columns, policies, triggers, indexes, and overlapping migrations using evidence.

## Schema design
- Model entities and relationships explicitly.
- Use primary keys, foreign keys, unique constraints, check constraints, and indexes where justified.
- Define nullability and defaults intentionally.
- Preserve referential integrity and customer/tenant boundaries.
- Avoid storing derived data unless there is a clear consistency strategy.
- Avoid duplicating business rules across database and application layers without a source of truth.

## Migration safety
- Never edit an already-applied production migration to change historical behavior.
- Prefer forward-only, reversible or compensating migrations.
- Check migration ordering, dependencies, idempotency, and environment compatibility.
- Identify data backfills, locks, downtime, and rollback limits.
- Do not run destructive production migrations without explicit approval, backup verification, and a recovery plan.
- Do not assume a migration is safe because it succeeds locally.

## Verification
- Compare expected and actual schema.
- Test constraints and representative queries.
- Verify RLS/policies and permissions when applicable.
- Report migration count, purpose, dependencies, duplicates found, and changes made.