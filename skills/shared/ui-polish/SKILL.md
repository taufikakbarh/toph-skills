---
name: ui-polish
description: >
  Use this skill whenever building, styling, or reviewing UI — React/Next.js
  components, Tailwind layouts, animations, or Jetpack Compose screens. Applies
  the small interface details that separate "works" from "feels premium".
  Triggers on component work, styling, transitions, forms, buttons, cards,
  lists, or any visible surface.
---

# UI Polish

Toph's house style: the details that compound into an interface that feels
considered. Apply them by default; they're cheap and they show.

## Type & numbers

- `text-wrap: balance` on headings, `pretty` on body — no orphans.
- Tabular numbers (`font-variant-numeric: tabular-nums`) for anything that
  changes: counters, timers, prices, stats. Stops layout jitter.

## Shape & depth

- Concentric border-radius: a nested element's radius = parent radius minus
  the gap. Nested corners should look concentric, not random.
- Prefer soft shadows over hard borders for separation. Add a subtle outline
  on images for depth against light backgrounds.

## Motion

- Interruptible animations: use CSS transitions (not keyframes) for state
  changes so a fast user isn't fighting the animation.
- Enter with a small stagger; exit subtly and quickly. Never block the user
  waiting for an animation to finish.
- Contextual icon transitions (opacity + scale + slight blur) beat hard swaps.

## Alignment

- Optical over geometric: nudge icons and glyphs to look centred, not just
  measure centred.

## Accessibility (non-optional)

- WCAG AA contrast. Focus states visible. Hit targets ≥ 44px. Respect
  `prefers-reduced-motion` — drop or shorten motion when it's set.
