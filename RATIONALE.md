# Why each skill exists

This pack is not a clone of a public repo. Each skill is either lifted from
*your* workflow, adapted from a proven public skill and tuned to your stack, or
a mix. It's organized into two tracks plus a shared core — starting a project
and jumping into a running one are different jobs.

You never pick a track. Each skill's **description** decides when it fires:
greenfield skills fire when there's no code yet; running-project skills fire
when code already exists; the shared four fire on the relevant task either way.

---

# Track: Greenfield (starting fresh)

## prd-first  ·  Yours  ·  Auto

**What.** Forces a lightweight PRD (Problem / Goal / Key Features / Out of
Scope) and a sign-off before any code.

**Why.** Your own standing rule from LUNA ("PRD First — Always"). The skill
stops you restating it and stops the agent skipping it.

**Based on.** Your workflow, with the align-before-building shape borrowed from
mattpocock's `grill-me`/`to-spec` and addy's `spec-driven-development` — kept to
your minimal 4-section format and your "push back once, then proceed" rule.

**When.** The moment you start a new feature, app, or module.

---

## stack-scaffold  ·  Yours  ·  Auto

**What.** Applies your default stacks: Next.js + Tailwind + shadcn/ui +
Supabase for web, Kotlin + Jetpack Compose for Android.

**Why.** You re-explain your stack on every greenfield project. This bakes the
defaults in so scaffolding is consistent.

**Based on.** Almost entirely your choices, from the Tepat PRD, Cruo, and your
CV. Only the "stack conventions skill" idea is borrowed from addy.

**When.** Setting up a new project or major module. Not for edits to an
already-structured codebase.

---

# Track: Running project (jumping in)

## orient  ·  Adapted  ·  Auto

**What.** Maps an existing codebase read-only before any edit: entry points,
structure, conventions, data model, how to run and test, and where the change
lands. Builds a `CONTEXT.md` glossary if none exists.

**Why.** Most of your paid work is inside running codebases (MD Now's two React
apps + CMS, client projects like Prodige). Changing code you don't understand
is how bugs and wrong turns happen. This forces orientation first.

**Based on.** mattpocock's `grill-with-docs` (build a shared vocabulary) and
addy's `context-engineering`, plus the code-intelligence idea behind
`codebase-memory-mcp`. Adapted into a lightweight read-first recon pass.

**When.** Joining a project, opening an unfamiliar repo, or being asked to add
to / fix code you didn't scaffold.

---

## match-conventions  ·  Adapted  ·  Auto

**What.** Makes new code follow the project's own patterns — naming, structure,
libraries, established shapes — instead of your personal defaults. Explicitly
overrides `stack-scaffold`.

**Why.** In someone else's code, consistency beats your preferences. New code
should be indistinguishable from the code around it. This is what keeps you a
good citizen in a team codebase.

**Based on.** The "match the codebase" discipline in addy's pack and standard
professional practice, framed as a hard override of your own defaults.

**When.** Editing or extending any code you didn't scaffold.

---

# Shared (both tracks)

## supabase-guardrails  ·  Yours  ·  Auto

**What.** Multi-tenant RLS by tenant key, service-role kept server-side,
migrations that explain their intent.

**Why.** Your hard-won patterns from Tepat (RLS by `clinic_id`, service-role
only in webhook/cron) and Cruo (RLS per workspace). Prevents the classic
multi-tenant data leak.

**Based on.** Your real codebase conventions, cross-checked against addy's
`security-and-hardening` (OWASP, secrets). Your code is the source of truth.

**When.** Any Supabase work — RLS, schema, migrations, auth, DB-touching routes.

---

## tdd-slice  ·  Adapted  ·  Auto

**What.** Build in thin vertical slices with a red-green-refactor loop, one
commit per slice.

**Why.** Agents produce untested walls of code when left alone. A tight feedback
loop keeps output honest.

**Based on.** mattpocock's `tdd` and addy's `incremental-implementation`. Tuned
to your tooling: Vitest/Jest + Testing Library on web, JUnit + Compose tests on
Android, plus a nudge to test the RLS boundary.

**When.** Non-trivial logic or real bug fixes. Not config, copy, or prototypes.

---

## ui-polish  ·  Adapted  ·  Auto

**What.** The details that make a UI feel premium: balanced text wrapping,
concentric radius, tabular numbers, interruptible animations, optical
alignment, accessible defaults.

**Why.** You're a senior frontend engineer — this is your taste made explicit
so the agent builds to your bar, not just "it renders".

**Based on.** jakubkrehel's `make-interfaces-feel-better` (the 1.2k-star skill
you flagged) plus WCAG AA, framed as your house style.

**When.** Any UI work — React/Next components, Tailwind, animations, Compose.

---

## handoff  ·  Adapted  ·  Manual

**What.** Compacts the session into a `HANDOFF.md` another agent can pick up
cold — goal, state, key files, decisions, next steps, gotchas.

**Why.** You bounce between Cowork and Claude Code. This bridges the two without
losing context.

**Based on.** mattpocock's `handoff`, tuned to your PRD/CONTEXT vocabulary.

**When.** Pausing/ending a session or passing work to Claude Code.

**Note.** The only skill that shouldn't self-fire — only you know when a session
is done, so you call it.

---

## At a glance

| Track | Skill | Based on | Fires |
|---|---|---|---|
| Greenfield | prd-first | Your LUNA rule + grill-me shape | Auto |
| Greenfield | stack-scaffold | Your stack (Tepat, Cruo, CV) | Auto |
| Running | orient | grill-with-docs + context-engineering + codebase-memory | Auto |
| Running | match-conventions | addy "match the codebase" + practice | Auto |
| Shared | supabase-guardrails | Your Tepat/Cruo patterns + OWASP | Auto |
| Shared | tdd-slice | mattpocock `tdd` + addy `incremental-implementation` | Auto |
| Shared | ui-polish | jakubkrehel `make-interfaces-feel-better` + WCAG | Auto |
| Shared | handoff | mattpocock `handoff` | Manual |
