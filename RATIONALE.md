# Why each skill exists

This pack isn't a clone of a public repo. Each skill is either drawn from
hard-won working practice, adapted from a proven public skill and tuned to this
stack, or a mix. It's organized into two tracks plus a shared core — starting a
project and jumping into a running one are different jobs.

You never pick a track. Each skill's **description** decides when it fires:
greenfield skills fire when there's no code yet; running-project skills fire
when code already exists; the shared four fire on the relevant task either way.

---

# Track: Greenfield (starting fresh)

## prd-first · Auto

**What.** Forces a lightweight PRD (Problem / Goal / Key Features / Out of
Scope) and a sign-off before any code.

**Why.** Misalignment is the most common failure mode in software. Documenting
at the start costs minutes; losing the thread costs days. The skill stops the
agent skipping the step when momentum is tempting.

**Based on.** The align-before-building shape from mattpocock's
`grill-me`/`to-spec` and addyosmani's `spec-driven-development`, kept to a
minimal 4-section format with a "push back once, then proceed" escape hatch.

**When.** The moment a new feature, app, or module starts.

---

## stack-scaffold · Auto

**What.** Applies the default stack — Next.js + Tailwind + shadcn/ui +
Supabase — plus the baseline UI conventions.

**Why.** Re-explaining the same stack and the same look on every greenfield
project is wasted breath. This bakes the defaults in so scaffolding is
consistent and the first screen already looks right.

**UI defaults it encodes.** Minimal, whitespace-led. Light mode by default,
dark only on request. Separation via subtle borders rather than shadows.
Shadows used sparingly — one soft layer, only where elevation is real, never
stacked or heavy. Small radius, applied consistently. Minimal motion (~150ms
fades). And never a native `<select>`: the browser chevron renders differently
on every OS and always looks off, so form controls come from the component
library with `appearance-none` and an explicit icon.

**Based on.** Mostly direct working preference; the idea of a "stack
conventions" skill is borrowed from addyosmani's pack.

**When.** Setting up a new project or major module. Not for edits to an
already-structured codebase.

---

# Track: Running project (jumping in)

## orient · Auto

**What.** Maps an existing codebase read-only before any edit: entry points,
structure, conventions, data model, how to run and test, and where the change
lands. Builds a `CONTEXT.md` glossary if none exists.

**Why.** Most real work happens inside running codebases. Changing code you
don't understand is how bugs and wrong turns happen. This forces orientation
first.

**Based on.** mattpocock's `grill-with-docs` (build a shared vocabulary) and
addyosmani's `context-engineering`, plus the code-intelligence idea behind
`codebase-memory-mcp`. Adapted into a lightweight read-first recon pass.

**When.** Joining a project, opening an unfamiliar repo, or being asked to add
to / fix code you didn't scaffold.

---

## match-conventions · Auto

**What.** Makes new code follow the project's own patterns — naming, structure,
libraries, established shapes — instead of personal defaults. Explicitly
overrides `stack-scaffold`.

**Why.** In someone else's code, consistency beats preference. New code should
be indistinguishable from the code around it.

**Based on.** The "match the codebase" discipline in addyosmani's pack and
standard professional practice, framed as a hard override of the pack's own
defaults.

**When.** Editing or extending any code you didn't scaffold.

---

# Shared (both tracks)

## supabase-guardrails · Auto

**What.** Multi-tenant RLS by tenant key, service-role kept server-side,
migrations that explain their intent.

**Why.** Real multi-tenant SaaS patterns, learned the hard way. Prevents the
classic cross-tenant data leak.

**Based on.** Production conventions, cross-checked against addyosmani's
`security-and-hardening` (OWASP, secrets management).

**When.** Any Supabase work — RLS, schema, migrations, auth, DB-touching routes.

---

## tdd-slice · Auto

**What.** Build in thin vertical slices with a red-green-refactor loop, one
commit per slice.

**Why.** Agents produce untested walls of code when left alone. A tight
feedback loop keeps output honest.

**Based on.** mattpocock's `tdd` and addyosmani's `incremental-implementation`.
Tuned to Vitest/Jest + Testing Library, plus a nudge to test the RLS
boundary.

**When.** Non-trivial logic or real bug fixes. Not config, copy, or prototypes.

---

## ui-polish · Auto

**What.** The details that make an interface feel considered: balanced text
wrapping, tabular numbers, concentric radius, restrained shadows, quiet motion,
optical alignment, accessible defaults, and non-native form controls.

**Why.** It encodes a specific taste so the agent builds to a bar rather than
to "it renders." Kept deliberately consistent with `stack-scaffold` — borders
over shadows, small radius, minimal motion — so the two never contradict.

**Based on.** jakubkrehel's `make-interfaces-feel-better` plus WCAG AA, with
the shadow and separation guidance inverted to match this pack's house style.

**When.** Any UI work — React/Next components, Tailwind, animations.

---

## handoff · Manual

**What.** Compacts the session into a `HANDOFF.md` another agent can pick up
cold — goal, state, key files, decisions, next steps, gotchas.

**Why.** Work moves between tools and sessions. This bridges them without
losing context.

**Based on.** mattpocock's `handoff`, tuned to reuse the project's PRD/CONTEXT
vocabulary.

**When.** Pausing/ending a session or passing work to another agent.

**Note.** The only skill that shouldn't self-fire — only a human knows when a
session is done, so it's invoked explicitly.

---

## At a glance

| Track | Skill | Based on | Fires |
|---|---|---|---|
| Greenfield | prd-first | grill-me / spec-driven shape | Auto |
| Greenfield | stack-scaffold | Working stack + UI conventions | Auto |
| Running | orient | grill-with-docs + context-engineering + codebase-memory | Auto |
| Running | match-conventions | addy "match the codebase" + practice | Auto |
| Shared | supabase-guardrails | Production RLS patterns + OWASP | Auto |
| Shared | tdd-slice | mattpocock `tdd` + addy `incremental-implementation` | Auto |
| Shared | ui-polish | jakubkrehel `make-interfaces-feel-better` + WCAG | Auto |
| Shared | handoff | mattpocock `handoff` | Manual |
