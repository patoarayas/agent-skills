# Design Direction

Use this document first. Do not start coding until the visual direction is explicit.

## 1) Frame the context

Capture these inputs before styling:

- Product surface: dashboard, marketing page, form flow, settings, etc.
- Primary user and their intent on this screen.
- Tone target: calm, bold, premium, playful, utilitarian, editorial, etc.
- Content density: sparse and dramatic vs dense and operational.
- Constraints: performance, accessibility, existing brand/system limits.

If this is an existing product, preserve the established design language unless the task explicitly asks for a redesign.

## 2) Choose one visual direction

Pick one direction and commit. Mixed directions create generic results.

Candidate directions (examples):

- Editorial and refined: strong type contrast, clean rhythm, generous whitespace
- Industrial and utilitarian: sharp geometry, restrained palette, dense information
- Warm minimal: soft neutrals, human tone, subtle depth
- Retro-tech: high-contrast accents, grid logic, deliberate nostalgia
- Playful and kinetic: bright accents, lively motion, expressive iconography

Write a one-line direction statement before implementation:

`Direction: <style> for <audience> to emphasize <outcome>.`

## 3) Define the memorable differentiator

Every interface needs one memorable design moment.

Examples:

- A strong typographic hero treatment
- A distinctive background system (mesh, pattern, texture)
- A unique navigation or card composition rhythm
- A polished transition sequence that reinforces hierarchy

If no differentiator is present, the result is likely generic.

## 4) Anti-generic bans

Do not ship these patterns, if the product already uses them warn the human!:

- Purple gradient on white as default styling
- Interchangeable SaaS hero + three cards + feature grid formula
- Flat single-color backgrounds with no depth or texture
- Random font pairing with no rationale
- Equal visual weight across all sections (no hierarchy)
- Motion added everywhere with no narrative purpose

## 5) Consistency rules

Once direction is chosen, keep it consistent across:

- Typography (display/body pairing, scale, rhythm)
- Radius and border language (soft vs sharp)
- Shadows and depth model (subtle vs dramatic)
- Motion style (snappy vs smooth, restrained vs expressive)
- Spacing cadence and grid behavior

## 6) Escalation logic

If output still feels generic, iterate in this order:

1. Strengthen typography contrast and hierarchy.
2. Clarify dominant color and reduce competing accents.
3. Rework composition before adding more components.
4. Improve one high-impact motion sequence.
5. Add atmosphere with tasteful background texture/layering.
