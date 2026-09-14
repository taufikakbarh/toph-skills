# toph-skills

A development skill pack for AI coding agents. It encodes engineering discipline
so you don't re-explain it every session.

Organized into two tracks plus a shared core, because starting a project and
jumping into a running one are different jobs.

## Greenfield — starting fresh

| Skill | Fires when | Does |
|---|---|---|
| **prd-first** | Starting any build | Produces a lightweight PRD (Problem / Goal / Key Features / Out of Scope) and gets sign-off before code. |
| **stack-scaffold** | Scaffolding a new project | Applies the default stack and UI conventions: Next.js + Tailwind + shadcn/ui + Supabase. |

## Running project — jumping in

| Skill | Fires when | Does |
|---|---|---|
| **orient** | Opening an existing/unfamiliar repo | Maps the codebase read-only before any edit: entry points, structure, conventions, data model, how to run/test. |
| **match-conventions** | Editing existing code | Makes new code follow the project's own patterns, not the pack's defaults. Overrides stack-scaffold. |

## Shared — both tracks

| Skill | Fires when | Does |
|---|---|---|
| **supabase-guardrails** | Touching Supabase / RLS | Multi-tenant RLS, service-role kept server-side, migrations explained. |
| **tdd-slice** | Implementing non-trivial logic | Thin vertical slices, red-green-refactor, one commit per slice. |
| **ui-polish** | Building or styling UI | The details that make interfaces feel premium — type, shape, motion, a11y. |
| **handoff** | Ending / passing off a session | Compacts the work into a HANDOFF.md another agent can pick up cold. |

## How the tracks self-select

You don't pick a track — the skills do, via their descriptions. `prd-first` and
`stack-scaffold` fire when there's no code yet. `orient` and `match-conventions`
fire when code already exists. The shared four fire on the relevant task in
either case. `handoff` is the only manual one.

## Install

**Claude Code (global — recommended):**

```
/plugin marketplace add taufikakbarh/toph-skills
/plugin install toph-skills
```

**Any agent via the skills CLI:**

```
npx skills add taufikakbarh/toph-skills        # this project only
npx skills add taufikakbarh/toph-skills -g      # global, every project
```

## Layout

```
skills/
  greenfield/   prd-first, stack-scaffold
  running/      orient, match-conventions
  shared/       supabase-guardrails, tdd-slice, ui-polish, handoff
```

Skills are discovered recursively, so the folders are organization only — they
don't affect how skills load. See RATIONALE.md for why each skill exists.

## Making it yours

Each `SKILL.md`'s **description** decides when it fires — edit that to tune
triggering, edit the body to change behaviour. Keep the global set lean; push
project-specific skills to a repo's own `.claude/skills/` instead of here.
