---
name: mobile-ui-ux
description: Design mobile-first user experiences and responsive interfaces for web apps and PWAs, including navigation, interaction states, accessibility, and design tokens.
---

# Mobile UI/UX

## Objective
Design interfaces that work naturally on touch devices first and scale cleanly to larger screens.

## Principles
- Start with the smallest supported viewport; progressively enhance for tablet and desktop.
- Prioritize the primary task, clear hierarchy, readable typography, and touch-friendly controls.
- Use responsive layouts, fluid sizing, safe-area insets, and content-driven breakpoints.
- Avoid horizontal overflow, accidental zoom traps, hover-only interactions, and tiny tap targets.
- Include keyboard navigation, visible focus, semantic controls, sufficient contrast, and reduced-motion support.
- Design loading, empty, error, success, disabled, offline, and permission states.

## Workflow
1. Identify user goals, device context, network conditions, accessibility needs, and key journeys.
2. Define navigation model and information hierarchy.
3. Specify mobile layouts before larger breakpoints.
4. Define spacing, typography, color, radius, elevation, icon, and motion tokens.
5. Specify component behavior and states, not only static appearance.
6. Validate at narrow phone, large phone, tablet, and desktop widths.
7. Review keyboard, screen-reader semantics, contrast, focus, and touch interactions.

## Deliverables
- User-flow and navigation description
- Responsive behavior by breakpoint (use content-based breakpoints)
- Design tokens and typography scale
- Screen/component specifications
- Interaction and state matrix
- Accessibility checklist
- Visual QA checklist

## Defaults
Use a comfortable touch target (typically about 44 CSS px where practical), readable body text, and a mobile content width that avoids dense desktop patterns. These are starting points, not rigid requirements. Follow an existing product design system when present.

## Guardrails
Do not introduce a new visual language when the project already has one without approval. Do not rely on color alone to communicate status. Never sacrifice accessibility or core functionality for visual similarity.
