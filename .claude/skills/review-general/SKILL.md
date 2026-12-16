---
name: review-general
description: Review local staged and uncommitted changes before a PR with the general-pre-pr-reviewer agent, using one general rule list (review/general-review.md) instead of the specialized categories. Saves a report with KPIs and fix code to .review-output/, then asks which fixes to apply. Also applies fixes from the latest general report.
---

## Arguments

| User typed | Do |
|---|---|
| `/review-general` or `/review-general all` | Review staged + unstaged changes + new files |
| `/review-general staged` | Review only staged changes |
| `/review-general apply <F1 F3 …>` / `apply high` / `apply all` | Apply fixes from the latest general report, skip the review |

If the arguments match none of these, list the valid ones instead of guessing.

## Review

1. Run the **general-pre-pr-reviewer** agent (Agent tool,
   `subagent_type: "general-pre-pr-reviewer"`) with the prompt
   `Scope: all` or `Scope: staged`.
2. Show the user the agent's summary as is, including the report path.
   If the tool result reports duration or tokens, add one line:
   `Cost: <tokens> tokens · <duration>`.
3. If a categorized report (`.review-output/local-review-*.md`) exists for
   the same branch and scope, offer in one line to compare the two.
4. If there are no findings, stop.
5. Ask with AskUserQuestion which fixes to apply. Options:
   "Apply all", "Apply High only", "Choose specific fixes" (the user types
   IDs), "Don't apply anything". Never apply a fix without an answer.

## Apply

Only after the user chose fixes (in step 5, or with `apply …`):

1. Read the latest `.review-output/general-review-*.md` (newest by name).
2. For each chosen fix, in order, re-read the target file and apply each
   replace/with pair with the Edit tool. If the "replace" text is no longer
   in the file, skip that fix and say so. Skip fixes marked "manual" and
   say what the user should do instead. Do not improvise a different fix.
3. Do not stage, commit or run anything. Fixes stay as unstaged changes.
4. Append to the report: `## Applied <date>` with one line per fix:
   applied, or skipped and why.
5. Tell the user which fixes were applied and which were skipped, and offer
   to run `npm run typecheck` and `npm test` (do not run them unasked).
