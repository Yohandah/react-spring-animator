# React Spring Animator

An [Agent Skill](https://skills.sh/) that teaches AI coding agents to design, implement, refactor, and review **production-quality React animations** with [react-spring](https://react-spring.dev/) and [@use-gesture/react](https://use-gesture.netlify.app/).

Works with any agent that supports the open `SKILL.md` format — Cursor, Claude Code, Codex, OpenCode, and [60+ others](https://github.com/vercel-labs/skills#supported-agents) via the [Skills CLI](https://github.com/vercel-labs/skills).

Motion should feel intentional — like elements have mass and belong in the interface. This skill raises the bar from "something that moves" to motion that is polished, accessible, interruptible, and fast.

## What it covers

- **Hook selection** — `useSpring`, `useSprings`, `useTrail`, `useTransition`, `useChain`, `useSpringValue`, `useInView`, `useScroll`, and React Three Fiber via `@react-spring/three`
- **Motion design** — entrances, exits, stagger, hover/press microinteractions, drag & gesture, accordions, modals, toasts, scroll reveals, parallax, page transitions
- **Spring tuning** — presets (`stiff`, `gentle`, `wobbly`), `clamp`, per-key config, async `to` sequences
- **Production patterns** — copy-paste TypeScript components for common UI motion jobs
- **Performance & accessibility** — compositor-safe properties, reduced motion, SSR, focus/ARIA semantics

## When the agent uses it

The skill triggers on tasks like:

- "Make this fade in" / "animate this list one by one"
- "The transition feels janky" / "make this motion feel more premium"
- Choosing between hooks, tuning spring feel, or fixing existing react-spring code
- Any React UI animation involving `@react-spring/web`, `@react-spring/three`, or `@use-gesture/react`

It prefers react-spring over CSS keyframes or `setInterval` in React, and does **not** apply to Framer Motion, GSAP, or non-React animation unless you ask to switch.

## Install

### Skills CLI (recommended)

Install with [npx skills](https://github.com/vercel-labs/skills):

```bash
npx skills add Yohandah/react-spring-animator
```

The CLI detects your installed agents and prompts where to install. Common options:

```bash
# Install globally (available in all projects)
npx skills add Yohandah/react-spring-animator -g -y

# Install to specific agents
npx skills add Yohandah/react-spring-animator -a cursor -a claude-code -y

# Install into the current project (./.skills/ — shareable with your team)
npx skills add Yohandah/react-spring-animator -y
```

Other useful commands:

```bash
npx skills find react spring      # search the skills ecosystem
npx skills list                   # list installed skills
npx skills update                 # update installed skills
npx skills remove react-spring-animator
```

Browse skills at [skills.sh](https://skills.sh/).

### Manual install

Clone into your agent's skills directory if you prefer to manage files yourself:

```bash
git clone https://github.com/Yohandah/react-spring-animator.git ~/.agents/skills/react-spring-animator
```

Restart your agent or start a new session so the skill is picked up.

## Structure

```
react-spring-animator/
├── SKILL.md                              # Main agent instructions & decision matrix
└── references/
    ├── hook-selection.md                 # API choice, pitfalls, config cheat-sheet
    ├── patterns.md                       # Production-ready component patterns
    ├── motion-quality.md                 # Taste, choreography, motion personalities
    ├── api-reference.md                  # Hook signatures, config table, TypeScript notes
    ├── performance-accessibility.md      # Reduced motion, compositor, review checklist
    └── source-notes.md                   # Official docs & article links
```

`SKILL.md` stays concise; detailed material lives in `references/` for progressive loading.

## Quick example

The skill steers agents toward the two core primitives — `SpringValues` and `animated` components — so animation runs outside React's render cycle:

```tsx
import { useSpring, animated } from '@react-spring/web'

function FadeIn() {
  const styles = useSpring({ from: { opacity: 0 }, to: { opacity: 1 } })
  return <animated.div style={styles}>Hello</animated.div>
}
```

For unmount animations (modals, toasts, list removals), it enforces `useTransition` instead of conditional render + `useSpring` — the classic mistake that kills exit animations.

## Dependencies (in your React project)

These are the libraries your **application** needs — not the skill itself:

```bash
npm i @react-spring/web        # React >= 19 → v10
npm i @react-spring/web@9      # React < 19  → v9
npm i @react-spring/three      # React Three Fiber
npm i @use-gesture/react       # drag, pinch, wheel gestures
```

## Contributing

Issues and PRs are welcome — especially new patterns, hook-selection edge cases, and accessibility improvements.

## License

MIT
