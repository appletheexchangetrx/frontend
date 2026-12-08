---
name: app-architecture
description: Design or evaluate application architecture, folder structure, routing, state management, module boundaries, API contracts, and maintainability.
---

# Application Architecture

## Objective
Translate approved requirements and UX into a practical architecture that fits the existing codebase.

## Workflow
1. Inspect repository structure, entry points, package scripts, dependencies, routes, state, API clients, and deployment configuration.
2. Identify current architecture and constraints; do not assume a greenfield project.
3. Define layers and ownership: presentation, feature/domain, application orchestration, data access, and infrastructure as appropriate.
4. Design routing, state ownership, data fetching/cache, error handling, and module boundaries.
5. Define typed contracts between frontend, backend, and external services.
6. Define environment configuration and secret boundaries.
7. Record dependency direction, shared utilities, and testing seams.
8. Produce an incremental migration plan if the current architecture needs change.

## Default frontend guidance
For React + Vite + TypeScript, prefer feature-oriented modules with shared UI primitives. Keep route/page composition separate from data access. Use typed API boundaries and avoid global state until shared cross-feature state justifies it. Follow existing framework conventions when the project differs.

## Required artifacts
- Architecture overview and rationale
- Folder/module map
- Data-flow and dependency description
- Routing and state strategy
- API/interface contracts
- Environment/configuration plan
- Scalability and failure considerations
- Migration steps and risks

## Guardrails
Do not add dependencies without a reason and compatibility check. Do not move the entire codebase to a new architecture in one pass unless explicitly approved. Preserve public routes and integration contracts. Avoid premature microservices and unnecessary abstractions.
