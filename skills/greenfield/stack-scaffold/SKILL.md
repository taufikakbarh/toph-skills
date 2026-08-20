---
name: stack-scaffold
description: >
  Use this skill when scaffolding or setting up a new project, app, or major
  module for Toph — when choosing a stack, creating initial folder structure,
  wiring up a framework, or starting a fresh codebase. Encodes Toph's default
  web stack (Next.js + Tailwind + shadcn/ui + Supabase) and Android stack
  (Kotlin + Jetpack Compose). Do not use for one-off scripts or edits to an
  existing, already-structured codebase.
---

# Stack Scaffold

Toph's defaults. Follow these unless the PRD or the user says otherwise. When
the choice is obvious from an existing project, match the project — don't
re-impose these.

## Web (default)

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

## Android

- **Language:** Kotlin. Never start new work in Java.
- **UI:** Jetpack Compose (think React components + unidirectional state —
  the mental model carries over from Toph's frontend background).
- **Architecture:** ViewModel + state hoisting, repository pattern for data.
- **Tooling:** Android Studio (bundled JDK/SDK), Gradle Kotlin DSL.

## Rules

- Ask before deviating from the default stack on a greenfield build; proceed
  without asking when the context makes the choice obvious.
- No new dependency without a reason. Prefer the platform and the stack above.
- TypeScript strict everywhere; no `any` without a comment justifying it.
- Set up the feedback loops early: types, lint, and a test runner, so the
  `tdd-slice` skill has something to drive.
