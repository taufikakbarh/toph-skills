---
name: tdd-slice
description: >
  Use this skill when implementing a feature or fixing a bug in a codebase
  that has (or should have) tests — especially in Toph's Next.js/TypeScript
  and Kotlin projects. Drives thin vertical slices with a red-green-refactor
  loop and one commit per slice. Reach for it when writing non-trivial logic,
  not for pure config, copy, or throwaway prototypes.
---

# TDD Slice

Build in thin vertical slices. Each slice: red → green → refactor → commit.
The rate of feedback is the speed limit — small steps, real signal.

## The loop

1. **Red.** Write one failing test that describes the next small behaviour.
   Watch it fail for the right reason.
2. **Green.** Write the minimum code to pass it. No gold-plating.
3. **Refactor.** Clean up with the test as a safety net. Behaviour unchanged.
4. **Commit.** One slice, one commit, with a message that states the intent.

Repeat until the feature is done. Never take on a slice too big to hold.

## What makes a good test

- Tests behaviour, not implementation. Renaming an internal helper shouldn't
  break it.
- DAMP over DRY — a readable test that repeats itself beats a clever one you
  can't follow.
- One reason to fail per test.

## Tooling (Toph's stacks)

- **Web:** Vitest or Jest + Testing Library. For DB-touching logic, test the
  RLS boundary too (see `supabase-guardrails`).
- **Android:** JUnit + Compose UI tests; ViewModels are unit-testable by
  design — keep logic out of composables.

## When NOT to TDD

Pure config, static copy, one-off prototypes to answer a design question.
For those, just build; add tests when the shape settles.
