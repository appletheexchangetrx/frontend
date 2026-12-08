# Quality Gates

Each gate has a status: **PASS**, **BLOCKED**, or **NEEDS APPROVAL**. A status must be supported by artifacts or tool evidence.

## G0 — Requirements
Required: problem statement, scope, user journeys, prioritized requirements, acceptance criteria, assumptions, and definition of done.
Pass when the user-approved scope is testable.

## G1 — UX/UI
Required: flows, navigation, mobile-first screen specs, design tokens, responsive behavior, interaction states, accessibility checks.
Pass when primary journeys and key states are specified.

## G2 — Architecture
Required: repository audit, module/folder plan, data flow, API contracts, state strategy, dependency boundaries, migration impact.
Pass when implementation boundaries are clear and compatible with the existing project.

## G3 — Data design
Required when a database is involved: schema, relationships, constraints, indexes, access model, migration/backfill/rollback plan.
Pass when data integrity and access requirements are reviewed. Production execution still requires explicit approval.

## G4 — Implementation
Required: scoped changes, traceability to acceptance criteria, typed contracts, error/empty/loading states, no unrelated modifications.
Pass when code changes are complete and reviewed locally/in repository.

## G5 — QA
Required: build/typecheck/lint as configured, relevant automated tests, integration and critical journey checks, responsive/accessibility review.
Pass only for checks actually run and successful. Document skipped checks.

## G6 — Security and code audit
Required: dependency/secrets review, authorization/data access review, input validation, error handling, reliability and maintainability findings.
Pass when no unresolved Critical or High blockers remain, or the user explicitly accepts documented risk.

## G7 — Release
Required: release notes, target environment, commit/version, configuration readiness, migration plan, monitoring, rollback, and user approval.
Production deployment/publishing requires explicit approval even if all prior gates pass.

## Approval boundaries
Explicit approval is mandatory before:
- Destructive schema or data operations.
- Production migrations or broad access-policy changes.
- Deleting or replacing existing project functionality outside the agreed scope.
- Publishing, merging when merge approval is not already granted, or production deployment.

## Evidence standard
Record exact commands, tool results, commit/PR identifiers, object names, and timestamps where available. Never infer success from an attempted operation. Distinguish not run, failed, passed, and blocked.
