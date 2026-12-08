---
name: atomic-design
description: Structure reusable UI systems using Atomic Design. Use when defining or refactoring atoms, molecules, organisms, templates, pages, shared tokens, or component reuse rules.
---

# Atomic Design

## Objective
Create a coherent component hierarchy that maximizes reuse without hiding feature-specific behavior.

## Component levels
- **Atoms:** primitive controls and visual elements (Button, Icon, Input, Badge, Typography).
- **Molecules:** small combinations with one responsibility (SearchField, FormField, ProductPrice).
- **Organisms:** substantial interface sections (Header, ProductCardGrid, ConversationList, CheckoutSummary).
- **Templates:** page-level layout and composition without route-specific data.
- **Pages:** route-level composition with real data, permissions, and feature behavior.

## Workflow
1. Inspect current components and identify existing conventions before restructuring.
2. Define design tokens and primitive contracts.
3. Classify components by responsibility, complexity, and reuse scope.
4. Define props, variants, state ownership, accessibility, and responsive behavior.
5. Keep domain logic in feature modules/hooks/services; keep visual components focused.
6. Avoid both duplication and over-abstraction. Extract only when reuse, consistency, or testability benefits.
7. Document dependencies and prevent circular imports.

## Suggested organization
Use the repository's conventions. A possible structure:
- src/components/atoms/
- src/components/molecules/
- src/components/organisms/
- src/components/templates/
- src/features/<feature>/
- src/pages/
- src/shared/

## Acceptance criteria
- Each component has one clear responsibility.
- Props and variants are typed and documented.
- Components support required states and responsive behavior.
- Semantic HTML and accessible names are present.
- Domain-specific behavior does not leak into unrelated primitives.
- No unnecessary wrapper components or abstraction layers.

## Guardrails
Do not force every component into a global shared folder. Feature-local components may remain inside their feature. Do not rename or move existing components without a migration plan and approval when public imports or routes may break.
