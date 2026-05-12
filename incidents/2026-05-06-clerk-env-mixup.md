# Dev/prod Clerk key mix-up — six hours of phantom debugging

**Date:** 2026-05-06
**Severity:** P1 (no production impact; six hours of engineering time lost; one false alarm raised to "we have orphan accounts in production")

## Summary

The codebase carries two Clerk auth-provider environments — a development instance (`sk_test_*`, ~28 users) and a production instance (`sk_live_*`, ~37 users). They have different user populations and different userIds, with no sync between them. The default `.env.local` convention assigns the development key to `CLERK_SECRET_KEY` (for local dev) and the production key to a separate `CLERK_SECRET_KEY_PROD`. Any script that reads `process.env.CLERK_SECRET_KEY` from `.env.local` silently gets the dev key — and silently returns wrong data when querying about production users.

In a single day this caused: (1) a discovery script to report 18 nonexistent orphan accounts, (2) a sign-in token to be minted against the wrong Clerk instance, (3) a falsified "your hardcoded ID list is stale" report, and (4) about six hours of debugging things that didn't exist.

## Root cause

The bug isn't in any one line of code. It's in the *convention*: a developer reading the local env file sees `CLERK_SECRET_KEY` and assumes it's "the Clerk key for this project." It is — it's the dev one. The production one is a sibling variable with a longer name. A script written to "use the Clerk key" reads the obvious one and proceeds without complaint.

The two environments returned plausible-looking results to every probe:

- "Does user X exist?" → returns true against dev, false against prod, or vice versa
- "Mint a sign-in token for email Y" → mints successfully against dev, even when the actual user lives in prod
- "What's user Z's first name?" → returns dev's value, looking like a real answer

There is no error. There is no warning. The script "works." The output is just for a parallel universe.

## Why it survived

Nothing was checking the *prefix* of the key the script was using. Adding that check turned out to be a five-line guard. Until the day this exploded, the convention had been "be careful when running scripts" — which is to say, nothing.

## The acute incident

The proximate trigger was an attempt to mint a sign-in token for a member who couldn't log in. The script ran. The token was issued. The member pasted the link. The Clerk frontend at `clerk.production.subdomain` returned `ticket_invalid_code`.

The token had been minted against the dev Clerk. The frontend was prod. The ticket-signing keys differ. The frontend rejected the signature as invalid. The error message offered no clue that the issue was cross-environment.

The same script run, with the same parameters, also returned a list of "orphan userIds" — userIds present in our database that did not match any current Clerk user. The list contained 18 names. None of them were actually orphans. They were prod-database userIds, looked up against the dev Clerk instance, which of course didn't recognize them.

Six hours of "we have data corruption in production" turned out to be six hours of "we are asking the wrong Clerk instance."

## Detection

The detection mechanism was accidental: while debugging the sign-in token issue, the engineer (me, in this case) pasted the full sign-in URL into a terminal. The hostname in the URL was `*.accounts.dev` — Clerk's development subdomain. Production should have been `clerk.production.subdomain`. The hostname mismatch was the first thing in six hours that wasn't ambiguous.

A second confirmation came from comparing the JWT `sub` of a real production session against the codebase's hardcoded owner-userId. They matched exactly. The "stale userId list" wasn't stale; the comparison had been against the wrong universe.

## Fix

A five-line guard at the top of every script that touches production Clerk:

```ts
const key = process.env.CLERK_SECRET_KEY_PROD ?? process.env.CLERK_SECRET_KEY
if (!key?.startsWith("sk_live_")) {
  throw new Error("Refusing to run — need sk_live_ prefix")
}
```

Plus a one-line sanity check the engineer (or agent) can run before any Clerk operation:

```bash
node -e "console.log(process.env.CLERK_SECRET_KEY?.slice(0,7))"
# Expected: sk_live_   (not sk_test_)
```

## Guardrails installed

1. **Prefix guard** on every Clerk-touching script. Cannot be silently bypassed by environment confusion.
2. **CLAUDE.md entry** documenting this incident, the failure mode, and the required guard. Future agents writing new Clerk scripts read this before writing.
3. **Member-health-check script** that runs the full per-member verification against the production Clerk instance and outputs green/yellow/red status. Forces explicit prod auth.

## Lessons

- **The worst class of bug is one where the wrong answer is well-formatted.** Outputs from the dev environment look identical in structure to outputs from prod. Identical schema. Identical types. Different planet.
- **Environment confusion is a category, not an incident.** It will happen again with a different service — Stripe, Plaid, Supabase. Any time a project has parallel dev/prod credentials with similar names, write the prefix guard *before* writing the script that uses them. The cost is five lines. The cost of finding out the hard way is six hours per incident.
- **Hostname is the most reliable disambiguator.** Subdomains differ between environments in a way that internal keys often don't. When in doubt about which environment you're querying, look at the URL.
