# Architecture Standards

## Default baseline
- React + Vite + TypeScript for browser applications unless the project specifies another stack.
- Feature-oriented modules; shared UI and utilities only for genuinely cross-feature concerns.
- Atomic Design for reusable UI composition, without forcing domain logic into global components.
- Supabase for backend capabilities when selected by the project; use only required services.
- GitHub for source code, review, and change history.

## Boundaries
1. Presentation components render and emit user intent; they should not own persistence details.
2. Feature/application modules coordinate use cases and domain behavior.
3. Data-access modules encapsulate Supabase and external API calls.
4. Backend secrets and privileged operations remain server-side.
5. Contracts between browser, Edge Functions, database, and external providers are typed and documented.

## Maintainability
- Prefer explicit types and narrow interfaces.
- Avoid circular dependencies and hidden global state.
- Keep configuration separate from code.
- Add dependencies only for a concrete need.
- Preserve established conventions unless a migration is approved.
- Design observable errors and meaningful logs without sensitive payloads.

## Delivery
Every architecture decision should state context, decision, alternatives, consequences, and migration impact.
