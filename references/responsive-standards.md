# Responsive Standards

## Mobile-first requirements
- Design and implement the narrow viewport first.
- Scale layouts with content-driven breakpoints, not device-brand assumptions.
- Avoid horizontal scrolling unless it is an intentional, accessible interaction.
- Respect safe-area insets on devices with display cutouts.
- Ensure forms, dialogs, navigation, tables, and media remain usable on touch screens.

## Layout
- Use fluid containers and sensible max-widths.
- Prefer CSS Grid/Flexbox and intrinsic sizing over fixed page widths.
- Avoid fixed heights for content-heavy regions.
- Keep primary actions reachable and visible without obscuring content.
- Account for virtual keyboards and viewport changes.

## Interaction
- Do not rely on hover.
- Provide visible focus and keyboard operation.
- Use sufficiently large touch targets (about 44 CSS px is a useful baseline).
- Prevent accidental double submission and provide pending/disabled feedback.
- Respect reduced-motion preferences.

## Validation matrix
Test at least: narrow phone (~320 CSS px), common phone (~390 CSS px), large phone, tablet (~768 CSS px), and desktop (~1280 CSS px). Also test zoom, long localized text, empty states, and slow/offline network behavior where relevant.

## Accessibility
Use semantic landmarks, labels, headings, contrast, focus order, and accessible names. Color must not be the only status indicator.
