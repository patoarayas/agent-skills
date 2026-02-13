---
name: ui-design
description: Build distinctive, production-grade interfaces with shadcn/ui and Tailwind CSS v4. Enforces intentional art direction, semantic tokens, accessibility, and anti-generic design execution.
---

# UI Design (shadcn + Tailwind v4)

Use this skill when building or refactoring frontend UI with shadcn/ui and Tailwind CSS v4. The goal is to ship interfaces that feel intentionally designed for the product context, not generic AI output.

## When to use

Use this skill for:

- New pages, sections, dashboards, forms, or component systems
- UI redesigns where visual quality and differentiation matter
- shadcn/ui customization, token mapping, and variant architecture
- Tailwind v4 styling decisions and design-system-level consistency

## When not to use

Do not use this skill for:

- Backend-only work with no user-facing UI changes
- API/data-layer tasks that do not affect interface behavior
- Throwaway prototypes where design quality is explicitly out of scope

## Hard constraints

1. Tailwind CSS v4 only.
2. Use `@import "tailwindcss"`; do not use `@tailwind` directives.
3. Use CSS-first `@theme` tokens; do not rely on `tailwind.config.ts` as the primary customization surface.
4. Define colors in OKLCH for perceptual consistency.
5. Use semantic tokens (`bg-primary`, `text-muted-foreground`, etc.), not hardcoded palette utilities in component code.
6. Compose variants with CVA and explicit variant names; avoid boolean prop sprawl.
7. Use React 19 patterns in new code (avoid `forwardRef`; pass `ref` as a prop).
8. Include keyboard focus states, ARIA semantics, and dark mode parity.
9. Avoid arbitrary values unless there is a strong reason; extract repeated values into `@theme` tokens.
10. Do not ship generic AI-looking layouts, typography, or color choices.

## Instructions

1. Read `resources/design-direction.md` and lock one explicit visual direction before coding.
2. Apply implementation standards from `resources/shadcn-tailwind-v4.md`.
3. Build hierarchy and composition using `resources/layout-color-type.md`.
4. Add purposeful motion and atmosphere from `resources/motion-atmosphere.md`.
5. Validate responsive and accessibility requirements from `resources/accessibility-responsive.md`.
6. Run the quality gate in `resources/review-checklist.md`.
7. Use `resources/examples.md` for copy-ready implementation patterns.

## Resource map

- `resources/design-direction.md` - visual direction system, anti-generic rules, differentiation checks
- `resources/shadcn-tailwind-v4.md` - Tailwind v4 + shadcn implementation standards
- `resources/layout-color-type.md` - typography, layout, and color hierarchy guidance
- `resources/motion-atmosphere.md` - motion strategy and visual atmosphere patterns
- `resources/accessibility-responsive.md` - keyboard, ARIA, contrast, and responsive quality rules
- `resources/review-checklist.md` - pass/fail delivery gate before final output
- `resources/examples.md` - token, CVA, and React 19 snippets

## Expected agent output behavior

When this skill is active, agents should:

- State the chosen visual direction in one sentence before implementation.
- Build with semantic tokens and coherent variant architecture.
- Explain key design choices briefly (type, color, spacing, motion).
- Confirm checklist completion before presenting final UI changes.
