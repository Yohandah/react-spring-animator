# React Spring — API reference

Source-verified against react-spring v10 (`@react-spring/web`). All hooks import from the relevant target package.

## Contents
- [Hook signatures](#hook-signatures)
- [Config (spring physics)](#config-spring-physics)
- [Presets](#presets)
- [Easings (duration-based only)](#easings-duration-based-only)
- [Interpolation](#interpolation)
- [Async animations (`to`)](#async-animations-to)
- [Imperative API — SpringRef methods](#imperative-api--springref-methods)
- [useTransition in depth](#usetransition-in-depth)
- [Utility hooks](#utility-hooks)
- [Events / lifecycle](#events--lifecycle)
- [React Three Fiber](#react-three-fiber)
- [TypeScript](#typescript)

---

## Hook signatures

### useSpring
```ts
function useSpring(config: ConfigObject): SpringValues
function useSpring(configFn: () => ConfigObject, deps?: any[]): [SpringValues, SpringRef]
```
`ConfigObject` props: `from`, `to` (object | object[] | function), `loop` (boolean | object | function), `delay`, `immediate`, `reset`, `reverse`, `pause`, `cancel`, `ref`, `config`, plus event handlers. You can also pass target keys at the top level (`useSpring({ x: 100 })`) instead of `from`/`to`.

### useSprings — N independent controllers
```ts
function useSprings(count: number, config: ConfigObject[] | ((i: number) => ConfigObject)):
  SpringValues[] | [SpringValues[], SpringRef]
```

### useTrail — identical to useSprings, auto-staggered
```ts
function useTrail(count: number, config: ConfigObject): SpringValues[]
function useTrail(count: number, configFn: (i: number) => ConfigObject, deps?: any[]): [SpringValues[], SpringRef]
```

### useSpringValue — single animated value
```ts
const x = useSpringValue(0, { config: config.stiff })
x.start(100)   // animate · x.set(100) jump · x.get() read · x.to(fn) interpolate
```

### useChain — sequence multiple refs
```ts
useChain([springRef, transRef])                 // each after the previous rests
useChain([springRef, transRef], [0, 0.4])       // transRef starts at 400ms (timestep × default 1000ms timeframe)
useChain([refA, refB], [0, 1], 1000)             // explicit timeframe
```
Each referenced hook must receive its matching `useSpringRef()` via the `ref` prop.

---

## Config (spring physics)

`config` may be an object, or a **function of the spring key** (`config: key => …`) so different keys feel different. Returning `{}` uses defaults `{ mass: 1, tension: 170, friction: 26 }`.

| Prop | Type | Default | Notes |
|---|---|---|---|
| `mass` | number | `1` | Heavier = slower to start/stop. |
| `tension` | number | `170` | Stiffness; higher = faster, more eager. |
| `friction` | number | `26` | Damping; higher = less oscillation. |
| `bounce` | number | – | Alternative bouncy parameterization. |
| `clamp` | boolean | `false` | Stop exactly at target, no overshoot. |
| `precision` | number | `0.01` | Rest threshold. Lower (`0.0001`) fixes "skips last frames" on three.js. |
| `round` | boolean | – | Round the animated value. |
| `frequency` | number | – | Oscillation-period parameterization (with `damping`). |
| `damping` | number | `1` | Used with `frequency`. |
| `velocity` | number | `0` | Initial velocity (great for gesture flings). |
| `restVelocity` | number | – | Velocity below which it's considered at rest. |
| `decay` | number \| boolean | `false` | Inertia/decay animation. |
| `duration` | number | – | Switches to **time-based**; enables `easing`. |
| `easing` | function | `t => t` | Only with `duration`. |
| `progress` | number | `0` | Start offset along the easing (0–1). |

Partial config merges: `api.start({ y: 20, config: { friction: 10 } })` keeps the rest of the original.

---

## Presets

`import { config } from '@react-spring/web'`

| Preset | tension | friction |
|---|---|---|
| `config.default` | 170 | 26 |
| `config.gentle` | 120 | 14 |
| `config.wobbly` | 180 | 12 |
| `config.stiff` | 210 | 20 |
| `config.slow` | 280 | 60 |
| `config.molasses` | 280 | 120 |

---

## Easings (duration-based only)

`import { easings } from '@react-spring/web'` — use only with `config.duration`.

Each available as `easeIn*`, `easeOut*`, `easeInOut*`: `Back`, `Bounce`, `Circ`, `Cubic`, `Elastic`, `Expo`, `Quad`, `Quart`, `Quint`, `Sine`. Plus `linear`.

Steps easing: `easings.steps(count, 'start' | 'end')` returns an `EasingFunction`:
```ts
config: { duration: 1000, easing: easings.steps(5) }
```

---

## Interpolation

Two equivalent forms: the `.to()` method on a SpringValue, or the imported `to()` function. Needed to add units, build transform strings, or combine values.

```ts
import { useSpring, animated, to } from '@react-spring/web'
```

**Map a value to a string (units / transform):**
```jsx
const { x } = useSpring({ from: { x: 0 }, to: { x: 360 } })
<animated.div style={{ transform: x.to(v => `rotateZ(${v}deg)`) }} />
```

**Map an input range → output range, then chain:**
```jsx
const { x } = useSpring({ from: { x: 0 }, to: { x: 1 } })
<animated.div style={{ transform: x.to([0, 1], [0, 360]).to(v => `rotateZ(${v}deg)`) }} />
```

**Combine multiple values** (requires the `to()` function):
```jsx
const p = useSpring({ from: { x: 0, y: 0, z: 0 }, to: { x: 1, y: 1, z: 1 } })
<animated.div style={{ transform: to([p.x, p.y, p.z], (x, y, z) => `rotate3d(${x},${y},${z},45deg)`) }} />
```

Interpolation config (2nd arg): `range` (default `[0,1]`), `output`, `extrapolate` / `extrapolateLeft` / `extrapolateRight` (`'extend' | 'clamp' | 'identity'`, default `extend`), `map`.

---

## Async animations (`to`)

`to` can be an **array** of keyframes or an **async function** — the lightweight way to sequence within one hook (prefer over `useChain` unless coordinating multiple hooks).

```jsx
// array of keyframes, runs in order
useSpring({ from: { x: 0 }, to: [{ x: 100 }, { x: 50 }, { x: 80 }] })

// async function: full control, awaitable, cancellable
useSpring({
  from: { opacity: 0, scale: 0.96 },
  to: async (next, cancel) => {
    await next({ opacity: 1, scale: 1.04 })
    await next({ scale: 1 })
  },
})
```

`loop` repeats: `loop: true`, or `loop: { reverse: true }`, or a function returning `true`/`false`/a loop object to decide each iteration.

---

## Imperative API — SpringRef methods

Create with `useSpringRef()` and pass to a hook's `ref`, or use the `api` returned by the function-form hook. Either way the component doesn't re-render when animations run.

```jsx
const api = useSpringRef()
const styles = useSpring({ ref: api, from: { x: 0 } })
// or: const [styles, api] = useSpring(() => ({ x: 0 }), [])
```

| Method | Effect |
|---|---|
| `api.start(props?)` | Start/queue. `props` is a `to`-style object or `(i, ctrl) => props`. Returns promises. |
| `api.set(values)` | Jump instantly (= `start` with `immediate: true`). |
| `api.stop(keys?)` / `api.stop(cancel, keys?)` | Stop (optionally cancel) some/all springs. |
| `api.pause(keys?)` / `api.resume(keys?)` | Pause / resume. |
| `api.update(props)` | Queue without starting; call `start()` to flush. |
| `api.current` | Array of underlying `Controller`s. |

Read a live value any time: `styles.x.get()`. **Warning:** changing a hook's config object while using a ref does not auto-run; call `api.start()` to flush.

---

## useTransition in depth

The only hook that animates **unmount** — it keeps leaving items mounted until their `leave` completes.

```jsx
const transitions = useTransition(items, {
  keys: item => item.id,        // stable keys for non-primitive items
  from:  { opacity: 0, y: 20 },
  enter: { opacity: 1, y: 0 },
  leave: { opacity: 0, y: -20 },
  trail: 60,                    // ms stagger between items
  config: config.gentle,
})
return transitions((style, item) => <animated.li style={style}>{item.label}</animated.li>)
```

| Prop | Notes |
|---|---|
| `from` | Initial state for entering items. |
| `initial` | First-mount-only state (set `= enter` to skip the first entrance). |
| `enter` | Target when entering. Array (multi-stage) or function allowed. |
| `update` | Applied when an existing item's data changes. |
| `leave` | The unmount animation. |
| `keys` | `Array | function | null`. Required for object items. |
| `sort` | Comparator to control order. |
| `trail` | ms delay between consecutive items (stagger). |
| `reverse` | Reverse iteration order. |
| `exitBeforeEnter` | Wait for leave to finish before entering (wipe/cross-fade swaps). |
| `expires` | When removed items are dropped from internal state. |
| `ref` | For `useChain` orchestration. |

Render callback: `(style, item, transitionState, index) => ReactNode`.

---

## Utility hooks

### useInView — animate on scroll into view
```jsx
const [ref, inView] = useInView({ once: true, amount: 0.3 })          // boolean form
const [ref, springs] = useInView(                                     // animation form — MUST use from/to
  () => ({ from: { opacity: 0, y: 100 }, to: { opacity: 1, y: 0 } }),
  { once: true, rootMargin: '-40% 0%' }
)
```
`IntersectionArgs`: `amount` (`'any' | 'all' | number | number[]`, default `'any'`), `root` (ref), `rootMargin` (string), `once` (boolean, default false).

### useScroll — scroll-linked progress
```jsx
const { scrollYProgress } = useScroll()                                // document, 0→1 SpringValue
const { scrollY, scrollYProgress } = useScroll({ container: ref })     // a scroll container
```
Also `scrollX` / `scrollXProgress`. Accepts standard config to smooth the link.

### useReducedMotion — accessibility
```jsx
const reduced = useReducedMotion()   // boolean; also flips global skipAnimation
```
Call once at app root. When OS "Reduce motion" is on, springs jump to target. Manual override: `Globals.assign({ skipAnimation: true })`.

### useResize — element/window size driven (returns animated width/height)
### useIsomorphicLayout — SSR-safe layout effect coordination

---

## Events / lifecycle

Pass in config (top-level or per-key): `onStart(result, ctrl, item)`, `onChange(result, ctrl, item)` (every frame — use sparingly), `onRest(result, ctrl, item)` (`result.finished` distinguishes completed vs cancelled), plus `onPause`/`onResume`/`onProps`/`onDestroyed`.

```jsx
useSpring({ x: 100, onRest: () => console.log('arrived') })
```

---

## React Three Fiber

Import from `@react-spring/three`. SpringValues map onto Three object props (`position`, `rotation`, `scale`) rather than `style`. Use `animated.mesh`, `animated.group`, etc. Lower `config.precision` to `0.0001` if the last frames appear to jump. See `patterns.md` → "React Three Fiber spring".

---

## TypeScript

- `SpringValues<T>` — each entry is a `SpringValue`, not the raw primitive. When forwarding spring styles into a component you authored, type the prop as `SpringValues<{ opacity: number }>`, not `React.CSSProperties`.
- `SpringRef` — the imperative handle type.
- `useTransition<Item>` infers `Item` from the data array.
- `animated(Component)` types the resulting `style` prop for you.
- For R3F position/scale tuples, annotate as `[number, number, number]` to satisfy Three's prop types.
