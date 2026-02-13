# Final Review Checklist

Run this checklist before presenting UI output. If any item fails, iterate.

## A. Direction and originality

- [ ] A clear visual direction is stated in one sentence.
- [ ] The interface has at least one memorable differentiator.
- [ ] The result does not look like a generic AI template.
- [ ] Typography, color, and spacing reflect one cohesive point of view.

## B. Tailwind v4 and token discipline

- [ ] Uses Tailwind v4 patterns (`@import "tailwindcss"`, `@theme`).
- [ ] Semantic tokens are used in components instead of hardcoded palette classes.
- [ ] Colors are tokenized in OKLCH.
- [ ] Repeated arbitrary values were promoted to tokens.

## C. shadcn component quality

- [ ] Variants are composed with CVA and explicit variant names.
- [ ] Components cover key interaction states.
- [ ] No unnecessary boolean prop sprawl.
- [ ] New React 19 code avoids `forwardRef`.

## D. Accessibility and responsive behavior

- [ ] Keyboard navigation works for primary interactions.
- [ ] Focus-visible states are obvious and consistent.
- [ ] Labels/ARIA semantics are present where needed.
- [ ] Light and dark themes both meet contrast and hierarchy goals.
- [ ] Layout works cleanly on mobile and desktop.

## E. Performance and polish

- [ ] Motion is purposeful and not excessive.
- [ ] Decorative effects do not harm readability or performance.
- [ ] Visual density is intentional for the product context.
- [ ] Final output explains major design decisions briefly.

## Delivery rule

Only deliver when all critical sections pass: A, B, and D.
