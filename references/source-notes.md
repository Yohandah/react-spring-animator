# Source notes & research basis

Load only when a user asks where the guidance comes from or wants to verify it. The API details in this skill were checked against the official react-spring v10 docs.

## Official react-spring docs (verified)

- Overview: https://www.react-spring.dev/docs
- Getting started / install: https://www.react-spring.dev/docs/getting-started
- Animated elements (the `animated` HOC): https://www.react-spring.dev/docs/concepts/animated-elements
- Imperative API / SpringRef: https://www.react-spring.dev/docs/concepts/imperative-api
- `useSpring`: https://www.react-spring.dev/docs/components/use-spring
- `useSprings`: https://www.react-spring.dev/docs/components/use-springs
- `useTrail`: https://www.react-spring.dev/docs/components/use-trail
- `useTransition`: https://www.react-spring.dev/docs/components/use-transition
- `useChain`: https://www.react-spring.dev/docs/components/use-chain
- Spring configs & presets: https://www.react-spring.dev/docs/advanced/config
- Interpolation: https://www.react-spring.dev/docs/advanced/interpolation
- Async animations: https://www.react-spring.dev/docs/advanced/async-animations
- SpringRef methods: https://www.react-spring.dev/docs/advanced/spring-ref
- `useReducedMotion`: https://www.react-spring.dev/docs/utilities/use-reduced-motion
- `useScroll`: https://www.react-spring.dev/docs/utilities/use-scroll
- `useInView`: https://www.react-spring.dev/docs/utilities/use-in-view
- React Three Fiber guide: https://www.react-spring.dev/docs/guides/react-three-fiber
- TypeScript: https://www.react-spring.dev/docs/typescript

Package versions: react-spring v10 moved to React 19 (and changed the `SpringContext` API). For React < 19, pin `@react-spring/web@9`.

## Gesture library

- `@use-gesture/react` docs: https://use-gesture.netlify.app/

## Animation quality & performance references

- web.dev — high-performance animations (compositor properties): https://web.dev/articles/animations-guide
- MDN — `prefers-reduced-motion`: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- Josh W. Comeau — interactive guide to CSS transitions (motion feel intuition): https://www.joshwcomeau.com/animation/css-transitions/
- Material Design 3 — motion overview: https://m3.material.io/styles/motion/overview

## What community articles/videos add over the docs

The official docs are authoritative for API. External material is most useful for *feel and judgement*:
- Use transform/opacity (GPU-composited); avoid animating `width`/`height`/`top`/`left`/`box-shadow`/`filter` which trigger layout/paint every frame.
- Minimize React re-renders during animation — keep mutable animation state in the imperative `api`/refs, not `useState`.
- Profile with Chrome DevTools / React Profiler; check FPS on low-end devices for production work.
- Restraint reads as premium: subtle fades/slides over big springy wobbles; not everything needs to bounce.

When summarizing a specific video or article for a user, only cite a page if it was actually opened in the current conversation.
