---
name: react-spring-animator
description: Guidance for designing, coding, refactoring, and reviewing React animations with react-spring (@react-spring/web, @react-spring/three) and @use-gesture/react. Use whenever a task involves animating React UI — fade/slide/scale entrances, mounting/unmounting elements (modals, toasts), staggered or add/remove lists, scroll reveals, parallax, hover/press microinteractions, drag & gesture motion, accordions, page transitions, or React Three Fiber objects. Trigger on informal phrasing too, like "make this fade in", "animate this list one by one", "the transition feels janky", or "make this motion feel more premium". Also use when choosing between hooks (useSpring vs useTransition vs useTrail vs useChain), tuning spring feel (mass/tension/friction, clamp, easing), handling reduced-motion/accessibility, or fixing jank in existing react-spring code. Prefer over CSS keyframes or setInterval in React. Do NOT use for non-React animation, pure CSS-only requests, or framer-motion/GSAP projects unless asked to switch.
---

# React Spring Animator

Produce production-quality React animation that feels intentional, polished, accessible, and fast. The bar is not "an element that moves" but "an element that behaves like it has mass and belongs in the interface." Prefer small, purposeful motion over decorative noise.

## Why react-spring (and when it earns its place)

react-spring animates with **spring physics** instead of fixed durations and easing curves. A spring has no set duration — it moves toward a target and settles naturally, the way real objects do. The payoff: interrupt it mid-flight (hover off before hover-on finished, reverse a drag) and it redirects smoothly from its current velocity instead of snapping or restarting. That interruptibility is the reason to choose it.

Reach for react-spring when motion is **physics-based, interruptible, gesture-driven, or tied to UI state / shared across values**. For a trivial static hover color change, a plain CSS transition is lighter and fine — don't make everything a spring.

## The two primitives — internalize these and the rest is detail

1. **`SpringValues`** — live, self-updating animated values returned by a hook (`useSpring`, etc.). Not plain numbers.
2. **`animated` components** — `animated.div`, `animated.span`, `animated.mesh`… A higher-order wrapper that reads `SpringValues` from `style` (or props, on three) and writes them to the node every frame **without triggering a React re-render**. This is the whole performance story: animation runs outside React's render cycle.

```tsx
import { useSpring, animated } from '@react-spring/web'

function FadeIn() {
  const styles = useSpring({ from: { opacity: 0 }, to: { opacity: 1 } })
  return <animated.div style={styles}>Hello</animated.div>
}
```

Pass `SpringValues` to a plain `<div>` and nothing animates. Wrap a third-party component with `animated(Component)` and it only works if that component forwards `style` to a real node.

## Install & imports

```bash
npm i @react-spring/web        # React >= 19  → react-spring v10
npm i @react-spring/web@9      # React  < 19  → react-spring v9 (unless the project already pins a compatible version)
npm i @react-spring/three      # React Three Fiber objects
npm i @use-gesture/react       # drag / pinch / wheel gestures, pairs with react-spring
```

Import `animated`, the hooks, `config`, `to`, `easings`, and utilities from the **same target package**. Never import the DOM package inside an R3F scene or vice-versa.

## Default workflow

1. **Name the animation job first**, before any code: single stateful element · mounted/unmounted element · independent multi-item · staggered homogeneous list · gesture/drag · scroll-progress · viewport reveal · parallax · R3F object.
2. **Pick the smallest API that fits** (matrix below). Load `references/hook-selection.md` when unsure or when you need the pitfalls/cheat-sheet detail.
3. **Design the motion states explicitly**: `from` / `enter` / `leave` / `to`, plus interaction states (idle, hover, pressed, dragging) and the reduced-motion fallback.
4. **Implement** with TypeScript-friendly code, stable keys, stable refs, transform/opacity properties, and correct target imports. Start from `references/patterns.md`.
5. **Review** against `references/performance-accessibility.md`: reduced motion, compositor-safe properties, SSR safety, keyboard/focus/ARIA, visual restraint.

## Hook decision matrix

| The job | Use | Why |
|---|---|---|
| One element / a few values driven by one state (hover, button, panel, accordion, counter) | `useSpring` | Simplest one-controller model. ~70% of cases. |
| One reusable bare animated value, controlled imperatively | `useSpringValue` | Low overhead; a full object spring for one number is overkill. |
| N elements animating **independently** (draggable/reorderable lists, card stacks, grids, carousels) | `useSprings` | One API for indexed springs; beats N `useSpring` calls in a map. |
| N elements, **same** animation, **staggered** | `useTrail` | Auto-cascades the trail. |
| Elements **entering/leaving the DOM** (modal, toast, conditional panel, list add/remove, image/page swap) | `useTransition` | The only hook that keeps a leaving element mounted long enough to animate it **out**. |
| **Sequence different hook families** (a `useSpring` container, then a `useTransition` list) | `useChain` + `useSpringRef` | Orchestration across hooks. |
| **Sequential keyframes inside one spring** | async `to` array / `to: async next => …` | Compact and cancellable — prefer this over `useChain` for single-hook sequences. |
| Reveal **when scrolled into view** | `useInView` | Wraps IntersectionObserver. Return explicit `from`/`to` when passing a function. |
| Animate **as a function of scroll position** | `useScroll` | Gives `scrollYProgress` (0→1) as a SpringValue. |
| Full-page narrative **parallax** | `Parallax` / `ParallaxLayer` | Built for layered page choreography; overkill for a single section reveal. |
| **3D / React Three Fiber** object motion | `@react-spring/three` | SpringValues map onto Three object props. |

The classic mistake: fading something **out** with `useSpring` + `{open && <X/>}`. Once the condition flips false the element is already gone — nothing left to animate. **Unmount animations require `useTransition`.**

## Declarative vs imperative — the other key choice

**Config object** — declarative; re-runs when the values you pass change. Good when state drives the animation.
```tsx
const styles = useSpring({ x: open ? 100 : 0 })
```

**Function + deps → `[styles, api]`** — imperative; the component does **not** re-render when the animation runs.
```tsx
const [styles, api] = useSpring(() => ({ x: 0 }), [])
// in an event handler:
api.start({ x: 100 })   // animates
api.set({ x: 100 })     // jumps instantly (= start with immediate: true)
```

Use the imperative `api` whenever the driver is **high-frequency or event-based** — mouse move, drag, scroll, rapid toggles. Routing those through `useState` causes a re-render per frame and throws away react-spring's main advantage.

## Tuning the feel

Defaults are `tension: 170, friction: 26, mass: 1`. Adjust via `config`; reach for **presets** before hand-tuning numbers (`import { config } from '@react-spring/web'`):

- `config.stiff` — snappy controls (buttons, tabs, toggles).
- `config.gentle` — reveals, cards, dialogs, panels.
- `config.default` — neutral state changes.
- `config.wobbly` — playful moments only; can feel toy-like.
- `config.slow` / `config.molasses` — large/heavy panels; rarely for microinteractions.
- `clamp: true` — stop dead at target, no overshoot. The fix for drawers/accordions and any spring that bounces when you just want it to *arrive*.
- `precision: 0.0001` — when the last frames appear to jump (common in three.js / tiny ranges).
- `config: { duration, easing }` — switch to time-based only when motion is genuinely clock-driven (loading bars). Easings apply **only** with `duration`, never with spring physics.

**Per-key config** — pass `config` as a function of the key when properties should feel different (smooth opacity, bouncy scale):
```tsx
config: key => (key === 'scale' ? config.stiff : config.gentle)
```

## Motion taste (the difference between "moves" and "feels designed")

- **Restraint wins.** Spend boldness in one place. A confident fade + small slide reads as more premium than a wobble on every element.
- **Start subtle.** Entrances: `opacity: 0`, `y: 8–24`, `scale: 0.96–0.99` — not giant travel. Hover/press: `y: -2…-6`, `scale: 1.01–1.04`, press `scale: 0.96–0.99`. Make feedback fast and small.
- **Stagger for rhythm.** ~35–80ms per item (`useTrail`, or `trail` on `useTransition`). Keep total cascade under ~400–600ms in interactive UI. Animate only visible/newly-inserted rows in long lists.
- **Enter and exit rhyme but don't mirror.** Exits are usually faster and less attention-seeking. Preserve direction: a drawer that enters from the right leaves to the right. Use `exitBeforeEnter` for one-at-a-time swaps.
- **Movement needs a reason** — guide the eye, confirm a click, show what changed. Decorative motion with no job is the fastest way to look amateurish.

Pick a **motion personality** (crisp / gentle / playful / heavy / luxurious) per surface and keep it consistent. Full taxonomy and choreography rules in `references/motion-quality.md`.

## Accessibility — required, not polish

Some users get motion sickness (vestibular disorders) from UI animation and enable "Reduce motion." Honor it. Call `useReducedMotion()` once near the app root — it flips react-spring's global `skipAnimation`, so springs jump to target instead of animating. For per-component nuance, also gate large spatial motion behind the boolean and set `immediate` for that element.

```tsx
import { useReducedMotion } from '@react-spring/web'
function App() {
  useReducedMotion()   // global: animations now respect the OS setting
  return <Routes />
}
```

react-spring animates *presentation*; it never replaces accessibility primitives. Preserve focus management, Escape handling, ARIA roles, and backdrop/`inert` semantics on modals/menus/toasts. During exit animations, don't leave invisible interactive elements focusable — manage `pointer-events`, focus-trap state, or unmount timing.

## Gotchas

- **Units & transforms.** The web target auto-adds `px` for `x`/`y`/`z` and degrees for `rotate`, so `x: 100` and `rotate: 45` work directly. For anything else (`%`, a built-up transform string, combined values) you must **interpolate** — e.g. `x.to(v => 'translateX(' + v + '%)')`, or compose with `to([a, b], (a, b) => ...)`. Prefer `translate3d(...)` in transform strings to stay on the compositor.
- **`useTransition` keys.** Inferred from items; for objects pass `keys={item => item.id}`. Never use array index for dynamic/reordering lists.
- **The deps array is real.** `useSpring(() => ({...}), [deps])` re-evaluates only when deps change, exactly like `useEffect`. Forgetting deps → stale targets.
- **Don't drive 60fps input through state.** Mouse/drag/scroll → imperative `api`, not `useState`.
- **Don't animate layout.** Avoid `top`/`left`/`width`/`height`/`margin`/`box-shadow`/`filter` unless the design truly needs it and the region is small (then `overflow: hidden`, measure don't go to `auto`, and flag the tradeoff).
- **Don't reach for `useChain` by default.** Async `to` arrays/functions handle most single-hook sequences more simply.
- **Don't loop forever** unless it communicates state; pause/reduce/remove loops under reduced motion.
- **`set` ≠ `start`.** `set` jumps, `start` animates.

## Reference files (load as needed — details matter, don't reconstruct from memory)

- **`references/hook-selection.md`** — fuller decision matrix, common pitfalls, config-tuning cheat-sheet, per-key config pattern. Read when choosing an API or debugging hook behavior.
- **`references/patterns.md`** — copy-paste, TypeScript, production-ready components: hover/press card, modal, animated list, viewport reveal, async pulse, accordion (measured height), drag card (gesture + decay), scroll progress bar, R3F mesh, flip card, animated counter, scroll parallax, toast hub, chained sequence. Start here when building.
- **`references/motion-quality.md`** — taste hierarchy, motion personalities, entrance/exit, stagger, gesture, scroll/parallax choreography, polish details.
- **`references/api-reference.md`** — precise lookup: hook signatures, full `config` table, presets, easings, interpolation API, async `to`, imperative `SpringRef` methods, `useTransition` props, utility hooks, events, TypeScript notes.
- **`references/performance-accessibility.md`** — reduced motion, compositor-safe properties, `will-change`, SSR/hydration, interaction semantics, and the pre-return review checklist.
- **`references/source-notes.md`** — official docs & article links; load only when provenance matters.

## Output expectations

- **Generating/refactoring code:** give complete imports, the component, and the minimum CSS/class assumptions. Default to TypeScript and respect reduced motion in the code you ship.
- **Reviewing existing code:** return prioritized fixes — correctness first, then accessibility, performance, polish — and run the checklist in `references/performance-accessibility.md`.
- **Proposing ideas:** describe the visual result, then give implementation-ready states/configs.

## Source

Maintained at [github.com/Yohandah/react-spring-animator](https://github.com/Yohandah/react-spring-animator).
