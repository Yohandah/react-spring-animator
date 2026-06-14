# React Spring — hook selection

## Install & imports

- `@react-spring/web` for DOM/SVG apps · `@react-spring/three` for React Three Fiber · `@use-gesture/react` for gestures.
- React 19 → current `@react-spring/web` (v10). React < 19 → `@react-spring/web@9`, unless the project already pins a compatible version.
- Import `animated`, hooks, `config`, `to`, `easings`, and utilities from the **same** target package.

## Choosing the right API

| Job | Prefer | Why | Avoid |
| --- | --- | --- | --- |
| One stateful element | `useSpring` | Simplest one-controller model | `useTransition` just to toggle CSS values |
| One imperative bare value | `useSpringValue` | Low overhead, reusable primitive | A full object spring for one number |
| Several independent items | `useSprings` | One API for indexed springs | Many repeated `useSpring` calls inside a map |
| Staggered homogeneous items | `useTrail` | Auto-orchestrates a trail | Manual delays unless each item differs |
| Mount/unmount/list presence | `useTransition` | Keeps leaving items rendered until exit finishes | Conditional render with `useSpring` that cuts the exit short |
| Multiple-hook orchestration | `useChain` + `useSpringRef` | Orders different hook families | Using it for one simple sequence |
| Sequential keyframes in one spring | `to: [...]` or `to: async next => …` | Compact and cancellable | A complicated `useChain` setup |
| Reveal on viewport intersection | `useInView` | IntersectionObserver + springs in one | Manual observer boilerplate |
| Scroll progress mapping | `useScroll` | Exposes distance/progress SpringValues | Scroll listeners writing React state |
| Full-page parallax | `Parallax`/`ParallaxLayer` | Built for page-layer choreography | Manual scroll math per layer |
| 3D scene motion | `@react-spring/three` | SpringValues map to Three objects | DOM-package imports inside R3F |

## Common pitfalls

- Don't use `useTransition` for simple style changes on an always-mounted element — that's `useSpring`.
- Don't remove an element with `{isOpen && <X/>}` if you need an exit animation; drive presence with `useTransition`.
- Don't use array indexes as transition keys for dynamic lists; use stable ids.
- Don't make `useChain` your default sequencing tool; prefer async `to` arrays/functions unless coordinating multiple hooks.
- Don't pass arbitrary returned props to a `useInView` animation function — return explicit `from` and `to`.
- Don't animate `height` blindly from `auto`; measure the content height first, or redesign with transform/opacity.
- Don't make every animation a spring. CSS transitions are fine for static hover effects; react-spring earns its place when motion is interactive, interruptible, physics-based, or shared across values.
- Don't drive high-frequency input (drag/scroll/mouse) through `useState`; use the imperative `api`.

## Config tuning cheat-sheet

| Desired feel | Starting point | Notes |
| --- | --- | --- |
| Neutral | `config.default` | `{ tension: 170, friction: 26 }` |
| Gentle reveal | `config.gentle` | Cards, sections, modals |
| Snappy control | `config.stiff` | Buttons, tabs, toggles |
| Playful bounce | `config.wobbly` | Use sparingly; can feel toy-like |
| Slow / heavy | `config.slow` or custom high mass/friction | Large panels, not microinteractions |
| No overshoot | `{ ...config.stiff, clamp: true }` | Drawers, accordions, precise panels |
| Very precise small values | `{ precision: 0.0001 }` | three.js or tiny numeric ranges |
| Pointer-following drag | High tension/friction while down, normal spring after release | Often pair with `immediate: down` |

Full numeric `config` table (mass/tension/friction/bounce/damping/velocity/decay/duration/easing/progress) and presets live in `api-reference.md`.

## Per-key config pattern

Use a config function when opacity, transform, and scale should feel different:

```tsx
const springs = useSpring({
  opacity: open ? 1 : 0,
  y: open ? 0 : 16,
  scale: open ? 1 : 0.98,
  config: key => {
    if (key === 'opacity') return { tension: 220, friction: 30 }
    if (key === 'scale') return config.stiff
    return config.gentle
  },
})
```
