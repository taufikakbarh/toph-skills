---
name: prd-first
description: >
  Use this skill at the very start of any build — when the user asks to
  create, implement, or scaffold a new feature, app, module, endpoint, or
  system, or says things like "let's build", "start the project", "add a
  feature". Produces a lightweight PRD (Problem / Goal / Key Features / Out
  of Scope) and gets sign-off BEFORE any code or structural decision. Skip
  only if a current PRD for this exact work already exists.
---

# PRD First

No code, no schema, no folder structure until there is a PRD. Documenting at
the start costs minutes; losing the thread costs days.

## The format (lightweight — the default)

Produce exactly these four sections, tight:

- **Problem** — what's broken or missing, in plain language.
- **Goal** — what success looks like, ideally measurable.
- **Key Features** — what's in scope for this build. Bullet list.
- **Out of Scope** — what is explicitly NOT being built, so it can't creep.

Present it, then ask one question: *"Confirm, or adjust?"* Wait for a clear
yes before building.

## If the user wants to skip

Push back once: explain the PRD keeps the work on track and makes it easy to
reference later. If they still want to skip, silently write a minimal version
(Problem + Goal only), tell them you've done it, and proceed.

## Where it goes

Save the PRD as a markdown file next to the work (e.g. `PRD_<name>.md` in the
project folder), so future sessions and other agents can read it.

## After sign-off

Hand control to the build. If a `stack-scaffold`, `tdd-slice`, or
`supabase-guardrails` skill is available, they take over from here. Re-read
the PRD whenever the work drifts from the stated Goal.
