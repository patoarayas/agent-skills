# shadcn + Tailwind v4 Standards

This skill is Tailwind CSS v4 only.

## Core setup rules

- Use `@import "tailwindcss"` in CSS entry files.
- Use CSS-first `@theme` blocks for customization.
- Keep design tokens semantic and reusable.
- Favor component-level composition with shadcn patterns.

Do not use:

- `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;`
- `tailwind.config.ts` as the main theme customization layer
- ad-hoc hardcoded color classes in component markup

## Required Do list

- Use `@theme` blocks (v4 core pattern).
- Use OKLCH color tokens.
- Compose variants with CVA.
- Use semantic tokens (`bg-primary`, not `bg-blue-500`).
- Use `size-*` for square controls/icons.
- Add accessibility metadata (labels, ARIA, focus states).

## Required Do not list

- Do not use `tailwind.config.ts` as your primary token source.
- Do not use `@tailwind` directives.
- Do not use `forwardRef` in new React 19 component code.
- Do not overuse arbitrary values; extract repeat values into `@theme`.
- Do not hardcode colors in component classes when a semantic token exists.
- Do not skip dark mode parity checks.

## Token strategy

Use three token layers:

1. Foundations: raw color, spacing, type, radius, shadow scales.
2. Semantic roles: background, foreground, card, primary, muted, destructive, border, ring.
3. Component variants: intent/size/state combinations via CVA.

Prefer semantic classes in markup:

- `bg-background text-foreground`
- `bg-card text-card-foreground`
- `bg-primary text-primary-foreground`
- `border-border ring-ring`

## shadcn implementation rules

- Keep primitives reusable; customize through tokens and variants.
- Avoid one-off utility chains that fight the design system.
- Standardize state handling: default, hover, active, focus-visible, disabled, loading, error.
- Prefer explicit variant names (`intent="primary"`) over booleans (`primary={true}`).

## React 19 component pattern

- Pass `ref` as a regular prop in new components.
- If editing legacy code, do not refactor `forwardRef` unless needed for the task.

## Dark mode parity

- Define both light and dark semantic token values.
- Validate contrast and hierarchy in both themes.
- Ensure interactive states remain distinguishable in dark mode.

## Utility discipline

- Use arbitrary values only for genuinely unique cases.
- If a value appears more than once, promote it into a token.
- Keep class strings readable: structure -> spacing -> typography -> color -> state.
