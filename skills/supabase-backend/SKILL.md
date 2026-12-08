---
name: supabase-backend
description: Design, integrate, audit, and operate Supabase services including Postgres, Auth when required, Storage, Realtime, and Edge Functions.
---

# Supabase Backend

## Objective
Implement backend behavior that follows official Supabase capabilities and the project's approved access model.

## Before changes
1. Inspect the connected Supabase project, relevant tables, policies, functions, secrets configuration metadata, and current deployment state as permitted.
2. Read the official documentation for the feature and version in use.
3. Compare live backend state with migrations and repository source.
4. Confirm scope: named tables, schemas, functions, buckets, policies, and environments.
5. Identify production impact and rollback requirements.

## Service guidance
- **Database:** use migrations as reviewed source changes; preserve existing data and constraints.
- **RLS:** define least-privilege policies based on actual user roles and access requirements. Do not enable broad public access by default.
- **Auth:** include only when required by product requirements; do not add it merely by habit.
- **Storage:** define bucket visibility, object path strategy, MIME/size limits, and access rules.
- **Realtime:** subscribe only to required tables/events; consider authorization, filtering, cleanup, and reconnect behavior.
- **Edge Functions:** validate inputs, handle CORS deliberately, keep secrets server-side, use bounded timeouts, and return consistent errors.
- **Webhooks:** verify signatures where the provider supports them; design idempotency and retry handling.

## Workflow
Audit → findings → proposed design → approval → implementation → tests → deployment approval. Keep audit read-only until the user authorizes writes.

## Required output
- Project/environment identity (non-secret)
- Objects inspected and scope boundaries
- Current state vs desired state
- API/function contracts and data flow
- Migration/policy plan and rollback
- Test evidence and deployment status

## Guardrails
Never reveal or request service-role keys or provider secrets. Never claim a database change or function deployment without a confirmed tool result. Destructive SQL, data deletion, broad policy changes, and production deployment require explicit approval. Respect user instructions not to touch named objects.
