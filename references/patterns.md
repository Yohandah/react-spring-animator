# React Spring — implementation patterns

Copy-paste starting points. Adapt naming, styling, accessibility primitives, and project conventions. Every pattern animates transform/opacity (compositor-friendly) and, where motion is spatial, respects reduced motion.

## Contents
1. [Hover / press card](#1-hover--press-card)
2. [Modal / dialog presence (useTransition)](#2-modal--dialog-presence-usetransition)
3. [Animated list add/remove/reorder](#3-animated-list-addremovereorder)
4. [Reveal on viewport intersection](#4-reveal-on-viewport-intersection)
5. [Toast / notification hub](#5-toast--notification-hub)
6. [Staggered reveal (useTrail)](#6-staggered-reveal-usetrail)
7. [Async sequence in one spring](#7-async-sequence-in-one-spring)
8. [Accordion with measured height](#8-accordion-with-measured-height)
9. [Drag card (@use-gesture + decay)](#9-drag-card-use-gesture--decay)
10. [Scroll progress bar](#10-scroll-progress-bar)
11. [Scroll-linked parallax](#11-scroll-linked-parallax)
12. [Flip card (3D transform)](#12-flip-card-3d-transform)
13. [Animated number counter](#13-animated-number-counter)
14. [Chained sequence (useChain)](#14-chained-sequence-usechain)
15. [React Three Fiber spring](#15-react-three-fiber-spring)

---

## 1. Hover / press card

```tsx
import type { PropsWithChildren } from 'react'
import { animated, config, to, useReducedMotion, useSpring } from '@react-spring/web'

type AnimatedCardProps = PropsWithChildren<{ className?: string }>

export function AnimatedCard({ children, className }: AnimatedCardProps) {
  const reducedMotion = useReducedMotion()
  const [springs, api] = useSpring(
    () => ({
      y: 0,
      scale: 1,
      config: key => (key === 'scale' ? config.stiff : config.gentle),
    }),
    []
  )

  const setActive = (active: boolean) => {
    if (reducedMotion) return
    api.start({ y: active ? -4 : 0, scale: active ? 1.015 : 1 })
  }

  return (
    <animated.div
      className={className}
      onMouseEnter={() => setActive(true)}
      onMouseLeave={() => setActive(false)}
      onFocus={() => setActive(true)}
      onBlur={() => setActive(false)}
      style={{
        transform: to([springs.y, springs.scale], (y, s) => `translate3d(0, ${y}px, 0) scale(${s})`),
        willChange: reducedMotion ? undefined : 'transform',
      }}
    >
      {children}
    </animated.div>
  )
}
```

## 2. Modal / dialog presence (useTransition)

Use a real dialog/focus primitive (Radix, your design system) for semantics; animate the visual shell.

```tsx
import type { ReactNode } from 'react'
import { animated, config, to, useReducedMotion, useTransition } from '@react-spring/web'

type AnimatedModalProps = { open: boolean; onClose: () => void; children: ReactNode }

export function AnimatedModal({ open, onClose, children }: AnimatedModalProps) {
  const reducedMotion = useReducedMotion()
  const transitions = useTransition(open, {
    from:  { opacity: 0, y: reducedMotion ? 0 : 18, scale: reducedMotion ? 1 : 0.98 },
    enter: { opacity: 1, y: 0, scale: 1 },
    leave: { opacity: 0, y: reducedMotion ? 0 : 12, scale: reducedMotion ? 1 : 0.98 },
    config: key => (key === 'opacity' ? { tension: 260, friction: 32 } : config.gentle),
    immediate: reducedMotion,
  })

  return transitions((style, isOpen) =>
    isOpen ? (
      <animated.div
        role="dialog"
        aria-modal="true"
        className="modal-backdrop"
        onMouseDown={onClose}
        style={{ opacity: style.opacity }}
      >
        <animated.div
          className="modal-panel"
          onMouseDown={e => e.stopPropagation()}
          style={{ transform: to([style.y, style.scale], (y, s) => `translate3d(0, ${y}px, 0) scale(${s})`) }}
        >
          {children}
        </animated.div>
      </animated.div>
    ) : null
  )
}
```

## 3. Animated list add/remove/reorder

```tsx
import { animated, config, to, useTransition } from '@react-spring/web'

type Item = { id: string; label: string }

export function AnimatedList({ items }: { items: Item[] }) {
  const transitions = useTransition(items, {
    keys: item => item.id,
    from:  { opacity: 0, y: 10, scale: 0.98 },
    enter: { opacity: 1, y: 0, scale: 1 },
    leave: { opacity: 0, y: -6, scale: 0.98 },
    trail: 45,
    config: config.stiff,
  })

  return (
    <ul className="list">
      {transitions((style, item) => (
        <animated.li
          style={{
            opacity: style.opacity,
            transform: to([style.y, style.scale], (y, s) => `translate3d(0, ${y}px, 0) scale(${s})`),
          }}
        >
          {item.label}
        </animated.li>
      ))}
    </ul>
  )
}
```

## 4. Reveal on viewport intersection

```tsx
import type { ReactNode } from 'react'
import { animated, config, useInView, useReducedMotion } from '@react-spring/web'

export function Reveal({ children, className }: { children: ReactNode; className?: string }) {
  const reducedMotion = useReducedMotion()
  const [ref, springs] = useInView(
    () => ({
      from: { opacity: 0, y: reducedMotion ? 0 : 20 },
      to:   { opacity: 1, y: 0 },
      config: config.gentle,
      immediate: reducedMotion,
    }),
    { once: true, rootMargin: '-12% 0%' } // amount: 0.3 also works to fire at 30% visible
  )

  return (
    <animated.div ref={ref} className={className} style={springs}>
      {children}
    </animated.div>
  )
}
```

## 5. Toast / notification hub

Removing a toast from state triggers its leave animation. Stagger keeps a burst readable.

```tsx
import { animated, config, to, useReducedMotion, useTransition } from '@react-spring/web'

type Toast = { id: string; message: string }

export function Toasts({ toasts }: { toasts: Toast[] }) {
  const reducedMotion = useReducedMotion()
  const transitions = useTransition(toasts, {
    keys: t => t.id,
    from:  { opacity: 0, x: reducedMotion ? 0 : 80 },
    enter: { opacity: 1, x: 0 },
    leave: { opacity: 0, x: reducedMotion ? 0 : 80 },
    trail: reducedMotion ? 0 : 70,
    config: config.gentle,
    immediate: reducedMotion,
  })

  return (
    <div style={{ position: 'fixed', top: 16, right: 16, display: 'grid', gap: 8 }}>
      {transitions((style, t) => (
        <animated.div
          role="status"
          className="toast"
          style={{ opacity: style.opacity, transform: style.x.to(x => `translate3d(${x}px,0,0)`) }}
        >
          {t.message}
        </animated.div>
      ))}
    </div>
  )
}
```

## 6. Staggered reveal (useTrail)

Same animation across N items, cascading. Reach for this over `useTransition` when items are always mounted and you just want them to appear in sequence.

```tsx
import { animated, config, to, useReducedMotion, useTrail } from '@react-spring/web'

export function StaggerList({ items }: { items: { id: string; label: string }[] }) {
  const reducedMotion = useReducedMotion()
  const trail = useTrail(items.length, {
    from: { opacity: 0, x: reducedMotion ? 0 : -16 },
    to:   { opacity: 1, x: 0 },
    config: config.stiff,
    immediate: reducedMotion,
  })

  return (
    <ul>
      {trail.map((style, i) => (
        <animated.li
          key={items[i].id}
          style={{ opacity: style.opacity, transform: style.x.to(x => `translate3d(${x}px,0,0)`) }}
        >
          {items[i].label}
        </animated.li>
      ))}
    </ul>
  )
}
```

## 7. Async sequence in one spring

Preferred over `useChain` for keyframes within a single element.

```tsx
import { animated, config, useSpring } from '@react-spring/web'

export function PulseOnce() {
  const springs = useSpring({
    from: { scale: 0.96, opacity: 0 },
    to: async next => {
      await next({ opacity: 1, scale: 1.04 })
      await next({ scale: 1 })
    },
    config: config.stiff,
  })
  return (
    <animated.div style={{ opacity: springs.opacity, transform: springs.scale.to(s => `scale(${s})`) }}>
      Saved
    </animated.div>
  )
}
```

## 8. Accordion with measured height

Use only when transform/opacity can't express the design. Keep the region small; flag the layout cost.

```tsx
import type { ReactNode } from 'react'
import useMeasure from 'react-use-measure'
import { animated, config, useReducedMotion, useSpring } from '@react-spring/web'

export function Accordion({ open, children }: { open: boolean; children: ReactNode }) {
  const reducedMotion = useReducedMotion()
  const [ref, bounds] = useMeasure()
  const springs = useSpring({
    height: open ? bounds.height : 0,
    opacity: open ? 1 : 0,
    config: { ...config.stiff, clamp: true },
    immediate: reducedMotion,
  })

  return (
    <animated.div style={{ overflow: 'hidden', ...springs }}>
      <div ref={ref}>{children}</div>
    </animated.div>
  )
}
```

## 9. Drag card (@use-gesture + decay)

Track the pointer 1:1 while down (`immediate: down`); spring/decay back on release with the fling velocity.

```tsx
import { useDrag } from '@use-gesture/react'
import { animated, config, to, useSpring } from '@react-spring/web'

export function DraggableCard() {
  const [{ x, y, scale }, api] = useSpring(() => ({ x: 0, y: 0, scale: 1 }))

  const bind = useDrag(({ down, movement: [mx, my], velocity: [vx, vy] }) => {
    api.start({
      x: down ? mx : 0,
      y: down ? my : 0,
      scale: down ? 1.03 : 1,
      immediate: down,
      config: down ? { tension: 800, friction: 40 } : { ...config.wobbly, velocity: Math.max(vx, vy) },
    })
  })

  return (
    <animated.div
      {...bind()}
      style={{
        touchAction: 'none',
        transform: to([x, y, scale], (xv, yv, s) => `translate3d(${xv}px, ${yv}px, 0) scale(${s})`),
      }}
    />
  )
}
```

## 10. Scroll progress bar

```tsx
import { animated, useReducedMotion, useScroll } from '@react-spring/web'

export function ScrollProgressBar() {
  const reducedMotion = useReducedMotion()
  const { scrollYProgress } = useScroll()
  return (
    <animated.div
      aria-hidden="true"
      className="scroll-progress"
      style={{
        transformOrigin: 'left center',
        transform: scrollYProgress.to(v => `scaleX(${reducedMotion ? 1 : v})`),
      }}
    />
  )
}
```

## 11. Scroll-linked parallax

Layer depth by mapping the same `scrollYProgress` to different translate amounts.

```tsx
import { animated, useReducedMotion, useScroll } from '@react-spring/web'

export function ParallaxHero() {
  const reducedMotion = useReducedMotion()
  const { scrollYProgress } = useScroll()
  const drift = (amount: number) =>
    scrollYProgress.to(p => `translate3d(0, ${reducedMotion ? 0 : p * amount}px, 0)`)

  return (
    <div style={{ position: 'relative', height: '100vh', overflow: 'hidden' }}>
      <animated.div style={{ transform: drift(200) }}>{/* background drifts slowly */}</animated.div>
      <animated.div style={{ transform: drift(-80) }}>{/* foreground moves opposite */}</animated.div>
    </div>
  )
}
```

## 12. Flip card (3D transform)

```tsx
import { useState } from 'react'
import type { ReactNode } from 'react'
import { animated, useReducedMotion, useSpring } from '@react-spring/web'

export function FlipCard({ front, back }: { front: ReactNode; back: ReactNode }) {
  const reducedMotion = useReducedMotion()
  const [flipped, setFlipped] = useState(false)
  const { t } = useSpring({
    t: flipped ? 1 : 0,
    config: { mass: 5, tension: 500, friction: 80 },
    immediate: reducedMotion,
  })
  const face = { position: 'absolute', inset: 0, backfaceVisibility: 'hidden' } as const

  return (
    <div onClick={() => setFlipped(f => !f)} style={{ perspective: 1200, width: 200, height: 280 }}>
      <animated.div style={{ ...face, transform: t.to(v => `rotateY(${v * 180}deg)`) }}>{front}</animated.div>
      <animated.div style={{ ...face, transform: t.to(v => `rotateY(${v * 180 + 180}deg)`) }}>{back}</animated.div>
    </div>
  )
}
```

## 13. Animated number counter

Animate the underlying number, render its rounded value.

```tsx
import { animated, useSpring } from '@react-spring/web'

export function Counter({ value }: { value: number }) {
  const { n } = useSpring({ n: value, from: { n: 0 }, config: { duration: 1200 } })
  return <animated.span>{n.to(v => Math.round(v).toLocaleString())}</animated.span>
}
```

## 14. Chained sequence (useChain)

Orchestrate *different* hook families: a container expands, then a list pops in.

```tsx
import { animated, useChain, useSpring, useSpringRef, useTransition } from '@react-spring/web'

export function Sequence({ items }: { items: string[] }) {
  const boxRef = useSpringRef()
  const box = useSpring({ ref: boxRef, from: { size: 0 }, to: { size: 200 } })

  const listRef = useSpringRef()
  const transitions = useTransition(items, {
    ref: listRef,
    from: { opacity: 0, scale: 0 },
    enter: { opacity: 1, scale: 1 },
    trail: 60,
  })

  // box first; list starts 60% of the way through (timesteps 0 → 0.6 over the default 1000ms)
  useChain([boxRef, listRef], [0, 0.6])

  return (
    <animated.div style={{ width: box.size, height: box.size }}>
      {transitions((style, item) => (
        <animated.span style={{ opacity: style.opacity, transform: style.scale.to(s => `scale(${s})`) }}>
          {item}
        </animated.span>
      ))}
    </animated.div>
  )
}
```

## 15. React Three Fiber spring

```tsx
import { animated, config, useSpring } from '@react-spring/three'

export function FloatingMesh() {
  const springs = useSpring({
    from: { position: [0, -0.2, 0] as [number, number, number], scale: 0.9 },
    to:   { position: [0, 0, 0] as [number, number, number], scale: 1 },
    config: { ...config.gentle, precision: 0.0001 },
  })

  return (
    <animated.mesh position={springs.position} scale={springs.scale}>
      <boxGeometry />
      <meshStandardMaterial />
    </animated.mesh>
  )
}
```
