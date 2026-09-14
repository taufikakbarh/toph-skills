---
name: stack-scaffold
description: >
  Use this skill when scaffolding or setting up a new project, app, or major
  module — when choosing a stack, creating initial folder structure,
  wiring up a framework, or starting a fresh codebase. Encodes the default
  web stack (Next.js + Tailwind + shadcn/ui + Supabase) and the baseline UI
  conventions — minimal, light by default, subtle borders over shadows, small
  radius, never a native select. Do not use for one-off scripts or edits to an
  existing, already-structured codebase.
---

# Stack Scaffold

Default stack. Follow these unless the PRD or the user says otherwise. When
the choice is obvious from an existing project, match the project — don't
re-impose these.

## Web

- **Framework:** Next.js (App Router), TypeScript strict.
- **Styling:** Tailwind CSS + shadcn/ui. No CSS-in-JS.
- **State:** React Query for server state, Zustand or Context for UI state.
  Don't reach for Redux unless asked.
- **Backend/data:** Supabase (Postgres, Auth, RLS). See the
  `supabase-guardrails` skill for the multi-tenant and security rules.
- **Deploy:** Vercel. Cron via Vercel Cron.
- **Structure:** route groups under `app/`, server actions in `actions.ts`
  co-located with the route, shared UI in `components/`, lib/helpers in
  `lib/`.

## UI conventions (defaults)

Set these up at scaffold time so the look is right from the first screen. The
`ui-polish` skill handles the fine details; these are the structural defaults.

- **Minimal.** Whitespace does the work. Don't add visual weight — borders,
  shadows, fills, dividers — unless it earns its place.
- **Light mode by default.** Do not build dark mode unless it is asked for.
  Don't scaffold a theme toggle "just in case."
- **Separation via subtle borders**, not shadows. A hairline border (e.g.
  `border-neutral-200`) is the default way to set a card or section apart.
- **Shadows are a garnish, not a layer.** At most one soft, low-opacity
  shadow, and only where elevation is real (a dropdown, a modal, a floating
  element). Never stack shadows, never use them on every card, never use a
  heavy or dark shadow. If a border does the job, use the border.
- **Small radius.** Slightly softened corners, not pill-shaped or heavily
  rounded. Pick one radius and apply it consistently.
- **Minimal motion.** Fast, quiet transitions (~150ms fades). No bouncing, no
  long or attention-seeking animations. Respect `prefers-reduced-motion`.

### Form controls

- **Never ship a native `<select>`.** The browser chevron renders differently
  on every OS and always looks off. Use a proper component (shadcn/Radix
  Select) with `appearance-none`, an explicit chevron icon, and enough
  right-padding that the label can never collide with the icon.
- Apply the same rule to other native controls that look wrong out of the box
  (checkbox, radio, date, file) — use the component library's versions.

## Rules

- Ask before deviating from the default stack on a greenfield build; proceed
  without asking when the context makes the choice obvious.
- No new dependency without a reason. Prefer the platform and the stack above.
- TypeScript strict everywhere; no `any` without a comment justifying it.
- Set up the feedback loops early: types, lint, and a test runner, so the
  `tdd-slice` skill has something to drive.
