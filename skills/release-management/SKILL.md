---
name: release-management
description: Prepare, validate, and coordinate application builds and releases, including GitHub workflows, hosting configuration, rollout, monitoring, and rollback.
---

# Release Management

## Objective
Make releases reproducible, reviewable, and explicitly authorized.

## Workflow
1. Verify G0-G6 gate status and unresolved blockers.
2. Confirm target environment, version/tag, branch, commit, release scope, and owner.
3. Inspect CI/CD workflow, build scripts, environment variables, hosting configuration, and migration dependencies.
4. Run the repository's production build and required checks; capture actual results.
5. Prepare release notes, changed paths, compatibility notes, migration order, and known issues.
6. Define rollout steps, health checks, monitoring signals, and rollback procedure.
7. Obtain explicit user approval before production deployment, publishing, or irreversible release actions.
8. Execute only approved actions and verify the resulting deployment/health state.
9. Report release identifier, commit, environment, checks, deployment evidence, and rollback readiness.

## Release checklist
- [ ] Scope and commit reviewed
- [ ] Required tests/build checks passed
- [ ] No unresolved Critical/High findings
- [ ] Configuration and secrets are present without exposing values
- [ ] Database migration and rollback reviewed
- [ ] User approval recorded for production release
- [ ] Deployment result verified
- [ ] Monitoring and rollback plan documented

## Guardrails
A successful CI run is not proof that the production site works. A merged PR is not proof of deployment. Never deploy or publish without explicit approval. Clearly distinguish prepared, approved, deployed, and verified states.
