---
name: match-conventions
description: >
  Use this skill when editing or extending an existing codebase — any time you
  add to or modify code you didn't scaffold. Makes new code follow the
  project's own patterns instead of your personal defaults. Triggers whenever
  work happens in a running project (pairs with orient). This skill overrides
  stack-scaffold: in someone else's code, their conventions win.
---

# Match Conventions

In a running project, the codebase's existing patterns beat your own defaults.
Consistency with what's there matters more than what you'd have chosen. New
code should be indistinguishable from the code around it.

## Before writing, detect

- **Naming** — how are files, components, functions, and variables named?
  Mirror it exactly (camelCase vs kebab, `Button.tsx` vs `button.tsx`, etc.).
- **Structure** — where do similar things already live? Put new code beside
  its peers, not in a new folder of your own design.
- **Libraries** — what does the project already use for state, styling, data
  fetching, forms, dates? Use those. Don't introduce a new dependency to do a
  job an existing one already does.
- **Patterns** — copy the established shape: how components are composed, how
  errors are handled, how API calls are made, how tests are written.

## Rules

- Do not refactor unrelated code to your taste. Match, don't "improve",
  unless improving is the actual task.
- If the project's convention is genuinely harmful (e.g. a real security or
  correctness bug), flag it to the user instead of silently diverging.
- No new formatting, lint rules, or structure conventions without asking.
- When in doubt, find the nearest similar file and follow it.

## The test

Could a reviewer tell which lines you added purely from style? If yes, you
haven't matched the conventions yet.
