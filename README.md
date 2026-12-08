# Mobile-First App Builder

A reusable ChatGPT/Codex plugin built around 12 specialist Skills for planning, designing, implementing, testing, auditing, and releasing applications.

## Default technology stack
- Frontend: React + Vite + TypeScript
- Backend: Supabase (PostgreSQL, Auth only when required, Storage, Realtime, Edge Functions)
- UI: mobile-first, responsive across phone, tablet, and desktop
- Architecture: Atomic Design with feature-oriented modules
- Source control: GitHub
- Runtime: ChatGPT / Codex workflows

These are defaults, not hard constraints. The orchestrator must adapt to the user's requested stack and never force Supabase or React when the project specifies otherwise.

## Skills
1. `app-orchestrator` — workflow routing, state, handoffs, approvals, and gates
2. `product-analysis` — discovery, PRD, stories, and acceptance criteria
3. `technical-research` — official documentation and compatibility research
4. `mobile-ui-ux` — mobile-first interaction and responsive design
5. `atomic-design` — reusable design-system component hierarchy
6. `app-architecture` — frontend architecture, contracts, and boundaries
7. `frontend-development` — React/Vite/TypeScript implementation
8. `supabase-backend` — Supabase services and Edge Functions
9. `database-engineering` — PostgreSQL schema, migrations, and data integrity
10. `integration-testing` — unit, integration, browser, and end-to-end validation
11. `code-security-audit` — code, dependency, API, and backend access review
12. `release-management` — build, deployment, rollback, and release evidence

## Workflow
G0 Requirements → G1 UX/UI → G2 Architecture → G3 Data design → G4 Implementation → G5 QA → G6 Security/code audit → G7 Release.

Each gate produces evidence and a decision: PASS, BLOCKED, or NEEDS APPROVAL. Destructive data changes and production deployments require explicit user approval.

## Integrations
Use the user's already-connected GitHub and Supabase apps/connectors where available. Skills define the workflow; connected apps provide live repository/database access. Do not create duplicate integrations or claim an operation succeeded without tool confirmation.

## Installation / usage
Package this repository as a plugin with the supported Plugin Creator workflow. Invoke the orchestrator for new projects or route a focused task to the relevant specialist Skill. See `references/quality-gates.md` for mandatory controls.

## Repository policy
- Inspect the existing project before changing it.
- Preserve unrelated files and established conventions.
- Keep changes scoped to the user's request.
- Never expose secrets in source code, logs, commits, or generated documentation.
- Report changed paths, test commands/results, unresolved risks, and approvals still required.
