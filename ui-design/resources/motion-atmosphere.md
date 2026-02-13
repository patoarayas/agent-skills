# Motion and Atmosphere

Use motion and background treatment to reinforce hierarchy and tone.

## Motion principles

- Prefer a few meaningful animations over many tiny effects.
- Anchor motion to user intent (enter, reveal, confirm, transition).
- Create one high-impact sequence (page load or section reveal).
- Keep timing consistent across components.
- Respect reduced-motion preferences.

## Recommended motion system

- Entrance: short fade/translate with stagger for grouped content.
- Interaction: crisp hover/focus feedback for actionable elements.
- State change: clear transitions for loading, success, and error.
- Navigation: smooth context-preserving transitions when appropriate.

## Timing and easing guidance

- Micro feedback: fast and subtle.
- Structural transitions: slightly slower, but still responsive.
- Use a small easing set and reuse it.

## Atmosphere and depth

- Avoid flat single-color backgrounds by default.
- Introduce depth via gradients, subtle texture, soft patterns, or layered surfaces.
- Keep decorative layers low-contrast so content remains dominant.
- Match atmosphere to direction (editorial, industrial, playful, etc.).

## Performance guardrails

- Favor opacity/transform animations for smoother rendering.
- Avoid animating expensive properties at scale.
- Keep blur/shadow effects controlled on mobile.
- Test lower-powered devices before finalizing heavy visual effects.

## Reduced motion support

- Provide equivalent non-animated state changes.
- Disable non-essential motion when reduced motion is requested.
- Preserve clarity of hierarchy even without animation.
