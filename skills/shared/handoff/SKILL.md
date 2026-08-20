---
name: handoff
description: >
  Use this skill when the user wants to end or pause a session and continue
  later or in another tool (e.g. hand off to Claude Code) — triggers on
  "handoff", "wrap up", "save context", "continue this later", "pass this to
  Claude Code", or when a session is getting long and needs compacting.
---

# Handoff

Compact the current work into a document another agent (or future you) can
pick up cold, with no lost context.

## Produce a handoff doc with these sections

- **Goal** — what we're building and why (one paragraph, pull from the PRD).
- **State** — what's done, what works, what's half-built. Be honest about
  what's untested or shaky.
- **Key files** — the files that matter, each with a one-line role. Skip
  noise.
- **Decisions** — non-obvious choices made and why, so they aren't relitigated.
- **Next steps** — the concrete next actions, ordered, with the very next one
  first.
- **Gotchas** — traps, blockers, and anything that bit us this session.

## Rules

- Written for an agent that has zero memory of this conversation. No "as we
  discussed" — spell it out.
- Use the project's own vocabulary (from `CONTEXT.md`/PRD) so names stay
  consistent.
- Save it as `HANDOFF.md` in the project root unless told otherwise, then tell
  the user it's ready and where.
