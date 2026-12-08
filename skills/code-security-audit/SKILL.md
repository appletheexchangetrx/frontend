---
name: code-security-audit
description: Audit application code, dependencies, API integrations, secrets handling, Supabase access controls, and release risks before changes or deployment.
---

# Code Security Audit

## Objective
Find and explain actionable security and reliability risks with evidence and scoped remediation.

## Audit workflow
1. Confirm repository, branch, environment, and explicit audit scope.
2. Inspect source, dependency manifests/lockfiles, CI configuration, environment usage, API boundaries, and relevant backend policies/functions.
3. Identify trust boundaries, data sensitivity, user roles, and exposed attack surfaces.
4. Check for secret leakage, unsafe input handling, injection, XSS, CSRF where applicable, insecure redirects, authorization gaps, overly broad data access, insecure file handling, and dependency vulnerabilities.
5. For Supabase, inspect RLS enablement and policies, grants, privileged keys, Edge Function authorization, storage access, and Realtime exposure within the authorized scope.
6. Check resilience: validation, idempotency, rate limiting, timeouts, retries, logging, and error disclosure.
7. Classify findings by severity and exploitability; include file/object, evidence, impact, and minimal fix.
8. Re-test remediations and record residual risk.

## Finding format
- ID and severity (Critical/High/Medium/Low/Info)
- Affected file/object and exact location
- Evidence and realistic impact
- Preconditions/exploit path
- Recommended fix
- Regression test
- Status and residual risk

## Guardrails
Do not run intrusive tests against production without approval. Never print secret values. Do not claim compliance or "secure" based on a limited scan. Respect scope exclusions exactly. Separate confirmed vulnerabilities from hardening suggestions.
