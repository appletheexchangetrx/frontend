---
name: frontend-development
description: Implement and maintain frontend features, especially React, Vite, and TypeScript, using accessible responsive components and project conventions.
---

# Frontend Development

## Objective
Deliver scoped frontend changes that satisfy approved acceptance criteria and fit the repository's established patterns.

## Before coding
- Inspect relevant files, scripts, routes, component patterns, styling system, tests, and build configuration.
- Confirm the active branch and working scope.
- Read applicable product, UX, architecture, and research decisions.
- Identify existing behavior that must remain unchanged.

## Implementation workflow
1. Break work into small, reviewable tasks.
2. Build typed components and feature modules with clear responsibilities.
3. Use semantic HTML and accessible interaction patterns.
4. Implement loading, empty, error, success, disabled, and offline states where applicable.
5. Keep API calls behind typed service/hooks boundaries.
6. Handle cancellation, stale requests, retries, and optimistic updates deliberately.
7. Avoid hardcoded secrets, fragile selectors, and unnecessary dependencies.
8. Add or update tests alongside behavior.
9. Run lint, typecheck, tests, and production build using scripts actually defined by the repository.

## React + Vite + TypeScript defaults
- Prefer function components and explicit prop types.
- Keep state close to its owner; lift only when shared.
- Use stable keys and avoid effects for derivable state.
- Use environment variables only for public configuration; frontend variables are not secret storage.
- Respect Vite base paths and deployment routing.
- Ensure responsive behavior from small screens upward.

## Delivery report
List changed files, behavior implemented, commands run with actual results, screenshots/browser checks if performed, and known limitations.

## Guardrails
Do not overwrite unrelated work. Do not claim tests passed unless run. Do not deploy unless the release gate and explicit approval are satisfied.
