---
name: supabase-guardrails
description: >
  Use this skill whenever working with Supabase in Toph's projects — writing
  or reviewing RLS policies, database schema/migrations, server actions or
  API routes that touch the database, auth, or anything multi-tenant.
  Triggers on mentions of Supabase, RLS, row-level security, service role,
  Postgres policies, or tenant/clinic/workspace isolation.
---

# Supabase Guardrails

Hard-won rules from Tepat and Cruo. These are non-negotiable defaults.

## Multi-tenancy

- Every tenant-scoped table has a tenant key (`clinic_id`, `workspace_id`,
  etc.) and an **RLS policy that filters by it**. No exceptions.
- RLS is ON for every table with real data. A table without a policy is a
  leak, not a convenience.
- Never rely on the client to scope data. The database enforces isolation.

## The service-role key

- **Server-only. Never shipped to the browser.** It bypasses RLS.
- Use it only in server routes / server actions / cron handlers that
  legitimately need to cross tenant boundaries (webhooks, scheduled jobs).
- When using it, resolve the tenant from a trusted correlated record, not
  from client input.

## Migrations

- Every schema change is a migration, and each migration says **why** in a
  comment, not just what.
- No zombie columns. If a migration removes something, remove the code too.
- Run the Supabase advisors after schema changes; treat security advisories
  as blockers, not suggestions.

## Auth

- Supabase Auth for sessions. Middleware guards protected routes.
- Server components/actions read the session server-side; don't trust a
  client-passed user id.

## Review checklist (run before merge on any DB-touching change)

1. Does every new table have RLS on and a tenant policy?
2. Is the service-role key confined to server-only code?
3. Does each migration explain its intent?
4. Are advisors clean?
