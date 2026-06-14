# Performance and accessibility checklist

## Reduced motion

Use `useReducedMotion()` whenever an animation includes large movement, parallax, looping, scroll-linked motion, or vestibular-risky transforms.

```tsx
import { useReducedMotion } from '@react-spring/web'

const reducedMotion = useReducedMotion()
const springs = useSpring({
  opacity: open ? 1 : 0,
  y: reducedMotion ? 0 : open ? 0 : 16,
  immediate: reducedMotion,
})
```

Recommended behavior:

- Replace large `x/y/scale/rotate` motion with instant state changes or short opacity-only changes.
- Stop decorative loops.
- Avoid parallax and scroll-linked transforms.
- Keep essential state feedback visible without relying on movement.

## Compositor-safe animation

Prefer:

- `opacity`
- `transform` via `x`, `y`, `scale`, `rotate`, or interpolated transform strings

Use cautiously:

- `height`, `width`, `top`, `left`, `margin`, `padding`
- `box-shadow`, `filter`, `backdrop-filter`, `blur`
- `background-color` on large surfaces
- SVG filter animations

When layout animation is necessary:

- Keep the animated region small.
- Use `overflow: hidden` for accordions.
- Measure content instead of animating to/from `auto`.
- Explain the tradeoff and suggest testing on low-end devices.

## `will-change`

Use `will-change: transform, opacity` only on elements likely to animate soon or frequently. Do not apply it globally or to large lists by default. Remove it after one-off animations if the app is sensitive to memory usage.

## SSR and hydration

- In Next.js or SSR contexts, keep initial rendered markup stable.
- Avoid reading `window`, layout measurements, or media queries outside effects/hooks that support SSR.
- Use React Spring utilities such as `useIsomorphicLayout` when code must coordinate layout effects across server/client environments.
- For first-load reveal animations, avoid causing content layout shift. Reserve space with CSS.

## Interaction semantics

- Keep keyboard equivalents for hover/drag interactions where possible.
- For modals/dialogs, preserve focus management, escape handling, inert/backdrop semantics, and ARIA roles. React Spring should animate presentation, not replace accessibility primitives.
- During exit animations, do not leave invisible interactive elements focusable. Manage `pointer-events`, focus trap state, or unmount timing intentionally.
- For toasts/notifications, avoid motion that prevents users from reading or acting. Respect user pause/hover expectations.

## Review checklist

Before returning code, check:

- Correct hook selected.
- Stable transition keys.
- Exit animation preserved.
- Reduced motion handled.
- Transform/opacity preferred.
- No uncontrolled layout thrash.
- Imports match target package.
- TypeScript props and item ids typed.
- No hook calls inside maps/conditions.
- No endless loop unless purposeful and reducible.
- Visual states map cleanly to UI states.
