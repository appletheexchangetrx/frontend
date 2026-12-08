---
name: technical-research
description: Verify current technical facts, APIs, SDKs, platform capabilities, versions, and integration requirements using official documentation before implementation.
---

# Technical Research

## Objective
Produce implementation-ready research grounded in current primary sources.

## Source policy
1. Prefer official product documentation, API references, changelogs, standards, and vendor repositories.
2. Use community sources only for practical context, not as authority for API behavior or security requirements.
3. Record source title, URL, version/date where available, and the exact claim supported.
4. Distinguish documented behavior, observed behavior, inference, and unresolved uncertainty.
5. Check deprecations, version compatibility, quotas, pricing/licensing, platform restrictions, and breaking changes.

## Workflow
1. Convert the engineering question into verifiable research questions.
2. Identify the exact product, API, SDK, runtime, and version in use.
3. Retrieve the relevant official documentation and inspect surrounding context.
4. Verify request/response schemas, authentication, permissions, errors, limits, retries, idempotency, webhooks, and lifecycle rules as applicable.
5. Compare documented requirements with the existing implementation.
6. Produce a decision record with alternatives and trade-offs.

## Required output
- Question and scope
- Environment/version assumptions
- Findings with official source links
- Verified API contracts and examples (only when source-backed)
- Compatibility/deprecation notes
- Risks and unknowns
- Recommendation and implementation checklist

## Guardrails
Never fabricate endpoints, fields, scopes, limits, or SDK methods. Never infer that an undocumented behavior is supported. Do not copy secrets or personal data into research notes. If official documentation is unavailable or ambiguous, label the uncertainty and stop short of claiming compliance.
