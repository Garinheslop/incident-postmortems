# Codemod sweep coverage gaps — discovery from filesystem, not narrative

**Date:** 2026-05-08
**Severity:** P2 (no production impact; ~366 files quietly missed across a 24-PR design-system migration; coverage gaps surfaced post-merge)

## Summary

A large design-system migration over ~24 PRs was supposed to sweep raw color values (`text-red-500`, `bg-zinc-900`, hex literals) and replace them with semantic tokens (`text-destructive`, `bg-surface-muted`). The migration was structured around "buckets" — categories of files to sweep — listed in the kickoff document. After 24 PRs merged, two separate residual audits found gaps: first 180 files in unswept top-level `app/` directories, then 186 more in unswept `components/` subdirectories. The migration was 95% done by line count and ~70% done by directory coverage. Nobody had measured the second number.

## Root cause

The kickoff document listed buckets — narrative descriptions of "areas to sweep" — but never enumerated the candidate set from the filesystem. The buckets sounded comprehensive: "marketing pages, member portal, admin, components/ui, components/forms, components/charts." In reality the project had:

- 15 top-level directories under `app/`
- ~50 subdirectories under `components/`

The buckets named six. Coverage looked complete because every PR could honestly claim "I swept the directories I was assigned." Nobody had a job that said "list the directories we haven't touched yet."

The lesson is mechanical: when you describe a code sweep by narrative ("the marketing pages, the portal, the admin"), you guarantee scope drift because narrative doesn't enumerate. The kickoff felt rigorous because each bucket had a sub-plan. The rigor was inside each bucket; the rigor *across* buckets was missing.

## Why it survived

It survived because every individual PR passed its own review. Each PR had clean diffs, passing tests, and reviewers nodding "yes, this directory looks well swept." The failure mode wasn't "PR quality slipped" — it was "the meta-question 'are we done?' was being answered by reading the kickoff doc instead of running `find components -type d`."

Residual audits run *post-merge* found the gaps in minutes. That same audit could have been run *before* any sweep began, would have shown the full directory tree, and would have forced the kickoff to enumerate either "we'll sweep these 50 directories" or "we'll defer these 12 directories explicitly with reasons."

## Fix

The fix isn't human discipline. The fix is a discovery gate that fails closed.

A preflight script: `npm run codemod:discover` enumerates the full candidate set from the filesystem, cross-references it against a JSON file recording which directories have been swept (or explicitly deferred with a reason), and refuses to apply the codemod if any directory is in the "undecided" state. The codemod's `apply` script invokes the preflight as a prerequisite — there is no way to run the apply step without producing a green discovery report first.

After a sweep PR merges, a one-line CLI command marks the swept directory:

```bash
npx tsx scripts/codemods/preflight.ts mark-swept "components/onboarding" 282
```

For explicitly out-of-scope directories:

```bash
npx tsx scripts/codemods/preflight.ts mark-deferred "app/marketing" "Phase 0 freeze" "Phase 8"
```

The gate doesn't trust memory. It reads the filesystem on every run.

## Guardrail installed

Any codemod, migration script, or large refactor that operates over a candidate set must cite the *deterministic enumeration* that produced the set. The kickoff document for any future migration includes a section called "Candidate set" containing the literal output of the `find` command that enumerated every file or directory in scope. The set is the contract. Buckets are descriptions of the set, not substitutes for it.

This generalizes beyond codemods. Any future cross-cutting change — a rename, a refactor, a data backfill — requires the same: filesystem-derived enumeration, not narrative.

## Lessons

- **Filesystems enumerate. Narratives don't.** A list of "areas to cover" feels rigorous and is not. If you can't produce the exact set of files in scope as the output of a command, you don't have a scope.
- **Coverage measured by line count is the wrong measurement.** Coverage measured by directory completeness is closer. Coverage measured by *the gate refusing to let you ship until every directory is decided* is the only measurement that survives multi-PR work over multiple weeks.
- **The audit that finds the gap post-merge could have been the preflight that prevented it.** Whenever you find yourself running a discovery script after the fact, write the version that runs before the fact and wire it into the workflow that produced the gap.
- **The instruction "be thorough" produces less coverage than the instruction "enumerate before you start."** One is aspiration, the other is procedure.
