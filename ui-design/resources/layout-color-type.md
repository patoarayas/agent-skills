# Layout, Color, and Typography

Use these guidelines to make interfaces feel deliberate, not template-driven.

## Typography

- Choose a type system with personality and a rationale.
- Pair a distinctive display face with a readable body face.
- Avoid defaulting to Inter/Arial/system as the primary visual voice.
- Build a clear scale (display, title, heading, body, meta) and stick to it.
- Use spacing and line-height to create rhythm, not just larger font sizes.

If the existing product already uses a fixed font system, preserve it and improve hierarchy through scale/weight/spacing.

## Color system

- Build color tokens in OKLCH for predictable perceptual behavior.
- Choose one dominant family, one support family, and controlled accents.
- Use semantic roles so components stay stable when themes change.
- Reserve high-saturation accents for interaction and emphasis.
- Keep destructive/warning/success roles clearly differentiated.

Avoid:

- Hardcoded palette classes spread across components
- Too many equal-strength accent colors
- Low-contrast text for secondary UI

## Layout composition

- Establish a primary reading path per screen.
- Use asymmetry or offset rhythm where appropriate to avoid generic blocks.
- Mix dense and sparse regions intentionally to create hierarchy.
- Keep spacing cadence consistent (for example 4/8-based rhythm).
- Use container widths and line lengths that support readability.

Avoid:

- Repeating identical card blocks with no hierarchy
- Centering everything by default
- Filling all space with components and no breathing room

## Component hierarchy

- Make primary actions obvious at a glance.
- Demote secondary actions visually but keep them discoverable.
- Use border, elevation, and contrast intentionally, not simultaneously everywhere.
- Keep state cues consistent across all components.

## Content-aware design

- Long-form text surfaces need strong typographic rhythm and line length control.
- Data-heavy surfaces need scanability: grouping, labels, and visual anchors.
- Empty states should still reinforce product personality and guidance.
