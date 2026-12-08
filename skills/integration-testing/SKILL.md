---
name: integration-testing
description: Plan and execute unit, component, API, integration, browser, and end-to-end tests; diagnose failures and verify acceptance criteria.
---

# Integration Testing

## Objective
Prove that implemented behavior works across component, service, backend, and user-journey boundaries.

## Workflow
1. Convert acceptance criteria into a traceable test matrix.
2. Inspect existing test framework, scripts, fixtures, and CI workflow.
3. Prioritize critical paths, data integrity, permission boundaries, failure handling, and regression risk.
4. Add tests at the lowest useful level: unit, component, contract/API, integration, then end-to-end.
5. Include negative cases: invalid input, unauthorized access, missing data, duplicate requests, network failure, timeout, retries, stale responses, and rate limits as applicable.
6. Verify responsive and accessible interactions on representative viewports.
7. Run tests and record exact commands, environment, exit status, and failures.
8. Triage failures as product defect, test defect, environment issue, or unknown.

## Test matrix
For each requirement record: ID, scenario, setup, action, expected result, actual result, status, and evidence.

## Quality bar
- Critical user journeys pass.
- Data contracts and error states are validated.
- No unexplained flaky or skipped critical tests.
- Build/typecheck/lint pass when configured.
- Regressions are checked for touched and dependent modules.

## Guardrails
Never fabricate test output or mark unrun tests as passed. Do not use production customer data in fixtures. Avoid destructive tests against production. Report environmental limitations explicitly.
