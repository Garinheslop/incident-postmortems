# Orphan userIds + the 159-FK migration trap

**Date:** 2026-05-06
**Severity:** P0 (data integrity for 18 active members; one member visibly crashing on every page load)
**Impact window:** ~6 months of silent drift; ~6 hours of acute pain on the day of detection

## Summary

For roughly six months the platform had been silently maintaining two parallel Clerk identities for ~18 members — an original userId where ~7,000 rows of behavioral data had accumulated, and a replacement userId that was the live login. All server-side queries keyed on session userId returned empty for these members. Most members didn't notice because the surface UX still worked. One member's browser held a JWT for a Clerk user that had since been deleted; every page load called `currentUser()`, which threw, which propagated to the error boundary, which crashed the entire `/today` route. Visible on a Zoom screen-share. P0.

## Root cause

Two compounding mechanisms.

**Mechanism 1 — Replacement Clerk users.** The setup script for new members had this logic:

```ts
const existing = await clerk.users.getUserList({ emailAddress: [data.email] })
if (existing.totalCount > 0) return existing.data[0].id  // reuse
// else: create new Clerk user
```

Sound enough on its face. The trap: when the script ran in a context where prior Clerk users had been deleted (test cleanup, invitation flows that auto-rotate, environment switches), `existing.totalCount` returned 0 and the script created a *new* Clerk user with a fresh userId. The customer row got the new userId. But the member's prior behavioral data (ARIA conversations, mood decisions, cost events) had been written under the old userId by other systems — ATHENA, admin scripts, the members themselves. The two stayed out of sync forever.

**Mechanism 2 — Deleted Clerk users + valid JWTs.** When a Clerk user is deleted server-side, the JWT in the user's browser cookie remains *signature-valid* (Clerk doesn't rotate the signing key on user deletion). `auth().userId` returns the deleted id without throwing. `currentUser()` does an API lookup and *does* throw. Server components calling `currentUser()` without a try/catch propagate the throw to `error.tsx`. If the user refreshes, same crash. Loop.

## Why it survived six months

Because nothing measured it.

- Cron job to check whether every active `customer.userId` resolves in Clerk: didn't exist.
- Try/catch around `currentUser()` in the seven server-component layouts that called it: didn't exist.
- Schema constraint making `customer.userId` a foreign key into a verified Clerk-mirror table: didn't exist.
- The greeting flash bug ("Welcome back, Leader" for 200ms-2s on cold loads) had been live for weeks and *was* a visible symptom — but it presented as a UX polish issue, not a data integrity issue, so it got triaged that way.

The incident only surfaced when one member's browser ended up holding a JWT for a *deleted* Clerk user (rather than just a *stale* one). That edge case threw an exception loud enough to reach the error boundary.

## The migration trap

Once the data drift was diagnosed, the fix looked simple: rewrite the orphaned `customer.userId` values to point at the live Clerk userIds. Standard `UPDATE`.

The first attempt failed immediately. `customer.user_id` is the target of **159 foreign keys** from other tables. The default `ON UPDATE` action is `NO ACTION` — naïve UPDATE on the parent fails because dependent rows still reference the old value. Update the dependents first? That fails because the new parent value doesn't exist yet. Chicken and egg.

The correct migration approach turned out to require:

1. Enumerate every FK referencing the column via `pg_constraint`
2. ALTER each FK to `DEFERRABLE INITIALLY IMMEDIATE` (no behavior change in normal ops)
3. Inside a single transaction, `SET CONSTRAINTS ALL DEFERRED`, then update parent and children in any order
4. Verify constraints at commit time

This is well-known to anyone who's done a userId migration before. It was not well-known to me at hour zero. The wasted attempts cost about two hours of cycle time and one false sense of confidence.

## Compounding mistake: dev vs prod Clerk

The initial discovery script that found "orphan userIds" had been run against the `.env.local` `CLERK_SECRET_KEY` — which on the dev machine was `sk_test_*` pointing at the dev Clerk instance. The dev Clerk instance has ~28 users; prod has ~37. Different populations, different userIds, no sync. The first ~6 hours of "we have 18 phantom orphans" were spent debugging an artifact that didn't exist in production.

Detected when a sign-in token minted for a member came back as a `*.accounts.dev` URL instead of the prod Clerk subdomain. Embarrassing. Recoverable. Expensive.

## Fix

Three things shipped:

1. **PR (defensive):** Wrapped `currentUser()` in try/catch across seven server-component layouts. Falls back to `null` and redirects to sign-in. Stops the visible crash inside the hour.
2. **PR (data fix):** The full migration following the deferrable-FK approach above, executed inside a transaction with pre-snapshot rows preserved to a `migration_audit_log` table.
3. **Cron:** Daily check that every active `customer.userId` resolves in Clerk; any orphan escalates to the team-agent reports table within 24 hours.

## Guardrails installed

Three rules, each machine-enforced:

1. **`sk_live_` prefix check** on any script that touches production Clerk. The script refuses to run if the key prefix is `sk_test_`. Cannot be bypassed by env-var name confusion.
2. **`pg_constraint` enumeration required** before any data migration on a column referenced by foreign keys. Documented in the project's CLAUDE.md as a hard stop; the migration template includes the SQL.
3. **Pre-image snapshot required** for any merge that deletes a row in favor of a stale duplicate. Either via a `migration_audit_log` write or a one-shot `INSERT INTO snapshot_archive SELECT * FROM target_table WHERE <condition>` before the delete. No exceptions, including "the row looked empty anyway."

## Lessons

- **Data drift hides in places nothing measures.** If you don't have a job that asserts "every active customer resolves in the auth provider," you don't actually know that they do.
- **JWT signature validity outlives the user record.** Plan for the asymmetry — every server-side identity call needs a try/catch and a graceful fallback path.
- **The thing that looks like a UX bug may be a data bug wearing UX clothes.** The greeting flash was triaged as polish for weeks. It was an early symptom of the same underlying race.
- **Dev/prod environment confusion is the most expensive class of bug because debugging it produces correct-looking output.** Any production-touching script needs a hard prefix check.
