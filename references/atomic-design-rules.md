# Atomic Design Rules

## Hierarchy
- Atoms: single-purpose primitives.
- Molecules: small combinations of atoms.
- Organisms: feature or page sections.
- Templates: reusable page structure.
- Pages: route-level, data-aware composition.

## Placement
- Global shared components belong in shared UI only when multiple features need them.
- Feature-specific components remain in their feature module.
- Tokens are centralized and documented.
- Avoid duplicate components with equivalent behavior; consolidate only after checking import and behavior impact.

## Component contract
Document purpose, typed props, variants, states, responsive behavior, accessibility semantics, and dependencies.

## Review questions
- Is this abstraction reused or likely to be reused?
- Does it have one clear responsibility?
- Is domain behavior leaking into a primitive?
- Can it be tested in isolation?
- Does it preserve keyboard, screen-reader, and touch behavior?
- Is the abstraction simpler than the duplication it replaces?
