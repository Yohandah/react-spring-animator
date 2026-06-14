# Motion quality guide

## Taste hierarchy

1. Purpose: explain what changed, where it came from, or what the user caused.
2. Continuity: preserve spatial direction and object identity.
3. Responsiveness: give immediate feedback for direct manipulation.
4. Restraint: reduce travel distance, duration, and bounce until it feels premium.
5. Consistency: use shared motion tokens/configs across the app.

## Motion personalities

| Personality | Use for | Starting config/state |
| --- | --- | --- |
| crisp | buttons, tabs, toggles, menus | `config.stiff`, small `scale`, `y` 2-6px |
| gentle | cards, dialogs, reveals | `config.gentle`, `opacity`, `y` 8-24px |
| playful | onboarding, empty states, celebrations | `config.wobbly`, small overshoot, short-lived |
| heavy | drawers, large panels, hero media | higher `mass`, higher `friction`, small overshoot |
| luxurious | marketing/landing pages | subtle parallax, stagger 40-80ms, slow opacity/transform |

## Entrance and exit rules

- Entering elements can decelerate into place: start slightly lower/smaller/faded.
- Exiting elements should often be faster and less attention-seeking than entries.
- Preserve direction: if a drawer enters from the right, it leaves to the right.
- Use `exitBeforeEnter` for swaps where two items should not overlap.
- Use opacity with transform; avoid opacity-only motion for important spatial changes because it can feel like a teleport.

## Stagger rules

- Use `trail: 35-80` for normal lists.
- Keep total cascade under about 400-600ms for interactive UI.
- Stagger children after the container starts, not long after the container finishes, unless you want theatrical motion.
- For long lists, animate only visible or newly inserted rows.

## Gesture rules

- During drag, values should track the pointer directly. Use `immediate: down` or set active values directly.
- On release, spring to the nearest valid resting state.
- Use velocity/decay for tossable objects, carousels, and cards.
- Do not use big bounce on critical controls or destructive actions.

## Scroll and parallax rules

- Use scroll motion to reinforce depth or reveal structure, not to distract from reading.
- Keep text movement subtle; images and decorative layers tolerate more motion.
- Map scroll progress with interpolation and clamp outputs when needed.
- Disable or reduce scroll-linked movement under reduced motion.

## Visual polish details

- Compose transforms in one string when multiple values affect the same element.
- Use `translate3d` for spatial transforms when building transform strings.
- Prefer changing brightness/scale/position over animating expensive shadows and filters.
- Add a tiny delay only when it improves causality; avoid arbitrary delays.
- Keep animation states named and colocated with the component when possible.
