---
name: ui-polish
description: >
  Use this skill whenever building, styling, or reviewing UI — React/Next.js
  components, Tailwind layouts, or animations. Applies the small interface
  details that separate "works" from "feels premium".
  Triggers on component work, styling, transitions, forms, buttons, cards,
  lists, or any visible surface.
---

# UI Polish

House style: the details that compound into an interface that feels
considered. Apply them by default; they're cheap and they show.

## Type & numbers

- `text-wrap: balance` on headings, `pretty` on body — no orphans.
- Tabular numbers (`font-variant-numeric: tabular-nums`) for anything that
  changes: counters, timers, prices, stats. Stops layout jitter.

## Shape & depth

- **Small radius**, applied consistently. Slightly softened corners, never
  pill-shaped or heavily rounded.
- Concentric border-radius: a nested element's radius = parent radius minus
  the gap. Nested corners should look concentric, not random.
- **Separate with a subtle border, not a shadow.** A hairline border is the
  default for cards and sections.
- **Shadows sparingly.** One soft, low-opacity shadow, only where elevation is
  genuinely happening (dropdown, modal, floating element). Never stack
  shadows, never put one on every card, never go heavy or dark. Too much
  shadow is worse than none.

## Motion

- Keep it minimal: fast, quiet transitions (~150ms fades). No bouncing, no
  long or attention-seeking animation.
- Interruptible animations: use CSS transitions (not keyframes) for state
  changes so a fast user isn't fighting the animation.
- Exit subtly and quickly. Never block the user waiting for an animation.
- Contextual icon transitions (opacity + scale) beat hard swaps.

## Alignment

- Optical over geometric: nudge icons and glyphs to look centred, not just
  measure centred.

## Form controls

- Never a native `<select>` — its chevron renders differently on every OS and
  always looks off. Use the component library's Select with `appearance-none`,
  an explicit chevron icon, and right-padding so the label can't collide with
  it. Same for checkbox, radio, date, and file inputs.

## Accessibility (non-optional)

- WCAG AA contrast. Focus states visible. Hit targets ≥ 44px. Respect
  `prefers-reduced-motion` — drop or shorten motion when it's set.
