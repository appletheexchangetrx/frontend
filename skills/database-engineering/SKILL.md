---
name: database-engineering
description: Design, review, optimize, and migrate PostgreSQL schemas, SQL queries, indexes, constraints, and data models, especially for Supabase.
---

# Database Engineering

## Objective
Deliver reliable, evolvable relational data models with explicit integrity and migration safety.

## Workflow
1. Inspect the current schema, data shape, constraints, indexes, policies, views, triggers, and dependent functions.
2. Translate approved product requirements into entities, relationships, lifecycle, and access patterns.
3. Define types, nullability, defaults, primary/foreign keys, uniqueness, check constraints, and delete/update behavior.
4. Design indexes from actual query patterns; avoid speculative indexing.
5. Review query plans and row counts when performance is the concern.
6. Write reversible, ordered migrations with preconditions and postconditions.
7. Define backfill, dual-read/write, verification, and rollback for risky transformations.
8. Test against representative data and verify dependent application/API contracts.

## Migration safety
- Back up or snapshot when appropriate and verify the backup exists before destructive work.
- Prefer additive migrations and staged transitions.
- Never drop/rename columns or tables without dependency analysis and explicit approval.
- Make migrations idempotent only when that is semantically safe; do not hide partial failures.
- Consider locks, table size, transaction duration, and production traffic.
- Validate row counts, null rates, uniqueness, and referential integrity after changes.

## Required artifacts
- ERD or relationship summary
- Schema/table/column specification
- Index and constraint rationale
- Migration SQL and execution plan
- Backfill/rollback strategy
- Validation queries and observed results

## Guardrails
Do not execute production migrations without explicit approval. Do not infer that an empty query result means the object does not exist. Keep schema changes within the user's named scope.
