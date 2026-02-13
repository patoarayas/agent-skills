# Accessibility and Responsive Quality

Design quality is incomplete without accessibility and reliable responsive behavior.

## Responsive requirements

- Build mobile-first and scale up intentionally.
- Validate at small phone, large phone, tablet, laptop, and wide desktop widths.
- Ensure critical flows work without horizontal scrolling.
- Keep touch targets large enough for comfortable interaction.
- Prevent text clipping and overlap at high zoom levels.

## Keyboard and focus

- All interactive controls must be keyboard reachable.
- Use visible `focus-visible` styles with sufficient contrast.
- Preserve logical tab order.
- Ensure dialogs, popovers, and menus manage focus correctly.

## Semantics and ARIA

- Prefer semantic HTML first (`button`, `nav`, `main`, `label`, etc.).
- Add ARIA only when native semantics are insufficient.
- Ensure icon-only buttons have accessible names.
- Associate labels, descriptions, and errors with form controls.

## Contrast and readability

- Verify text/background contrast for both light and dark themes.
- Ensure muted text remains readable, not decorative-only.
- Keep line lengths and spacing comfortable for scanning.

## State coverage

Every important component should cover:

- Default
- Hover
- Active/pressed
- Focus-visible
- Disabled
- Loading
- Error
- Success (when relevant)

## Dark mode parity

- Dark mode must preserve hierarchy, contrast, and affordances.
- Do not invert colors blindly; retune semantic tokens.
- Re-check borders, separators, and elevated surfaces.

## Assistive and motion checks

- Respect reduced motion preferences.
- Use descriptive text for critical status feedback.
- Ensure status changes are perceivable without color alone.
