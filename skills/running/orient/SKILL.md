---
name: orient
description: >
  Use this skill when starting work in an existing, unfamiliar, or running
  codebase — joining a project, opening a repo you didn't scaffold, or being
  asked to add a feature or fix a bug in code you don't yet understand.
  Triggers on "jump into", "existing project", "this codebase", "add X to the
  app", "fix the bug in", when there is no PRD for the current work and the
  code already exists. Maps the codebase before changing anything.
---

# Orient

Do not change code you don't understand. Before the first edit in a running
project, build a map. Ten minutes of orientation saves hours of wrong turns.

## Recon pass (read-only, no edits)

Work out and note:

- **Entry points** — how the app starts, the main routes/screens, the request
  or navigation flow.
- **Structure** — the folder layout and what lives where. Where do features,
  shared UI, data access, and config sit?
- **Stack & conventions** — framework, language, libraries, naming patterns,
  state approach. What does *this* project do, regardless of the defaults you'd pick?
- **Data model** — the schema, the key tables/entities, how data is fetched
  and mutated. For Supabase, note the RLS/tenant model.
- **How to run & test** — the dev command, the test command, the lint command.
  Confirm they work before touching anything.
- **Where the change lands** — the specific files the requested work will
  touch, and what depends on them.

## Build a shared vocabulary

Capture the project's real terms (its jargon, entity names, module names) in a
short `CONTEXT.md` if one doesn't exist. Use those terms from then on so names
stay consistent and future sessions spend fewer tokens decoding jargon.

## Then, and only then

- Confirm your understanding with the user in a few lines before building.
- If the work is non-trivial, produce a mini-plan scoped to the files you
  identified.
- Hand off to `match-conventions` (follow the project's patterns) and
  `tdd-slice` (build in tested slices). Do NOT impose `stack-scaffold`
  defaults on an existing project.
