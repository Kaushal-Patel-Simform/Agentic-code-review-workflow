# Agentic code review workflow

Claude Code tools that review your **local changes before you open a PR**,
plus a small React + TypeScript app ("Team Directory") with planted bugs to
try them on.

The repo compares four ways to review the same change:

| Command | How it works | Rules it uses | Speed |
|---|---|---|---|
| `/check-api` | **Multi-agent workflow**: finds every API call site, reviews each one separately, proves each finding with a test, learns from past runs | [`review/checklist.md`](review/checklist.md) (R1–R8, API resilience) | Slow (minutes), most thorough |
| *"Use the api-reviewer agent…"* | **One custom agent**, same checklist as `/check-api` | [`review/checklist.md`](review/checklist.md) | Fast |
| `/review-local` | **One agent, rules split by category** (API, errors, loading, forms). Writes a report with exact fix code, then asks which fixes to apply | [`review/categories/`](review/categories/) | Fast |
| `/review-general` | **One agent, one generic rule list** (the kind of checklist most teams start with). Same report format as `/review-local`, so you can compare the two | [`review/general-review.md`](review/general-review.md) (GEN-1 to GEN-8) | Fast |

None of them commit or push. The two report-based reviewers never edit code
until you pick which fixes to apply.

## Before you start

- **Node.js 18 or later** and npm
- **Claude Code**: the VS Code extension, or the `claude` CLI
- The `/check-api` workflow needs Claude Code's **Workflow** feature. It
  starts several sub-agents, so it costs more tokens than the other reviewers.

## Setup

```bash
git clone https://github.com/Kaushal-Patel-Simform/Agentic-code-review-workflow.git
cd Agentic-code-review-workflow
npm install
```

Open the folder in VS Code (or run `claude` in it). Claude Code picks up the
agents, skills and workflow from `.claude/` on its own. You don't need to
install anything else.

## Try it in 5 minutes

The buggy Users feature is on the `feature/users` branch. Bring it into `main`
as uncommitted changes, review it, then compare with the fixed version on
`solution`.

1. Bring in the buggy feature as **staged** changes:

   ```bash
   git fetch origin
   git checkout origin/feature/users -- src
   ```

   To see them as **unstaged** changes instead, run `git restore --staged src`.

2. In the Claude panel, type one of these:

   ```
   /review-local
   /review-general
   ```

3. Read the report in `.review-output/` (git-ignored). Each finding has a
   severity, what the user sees, and the exact fix code. The reviewer then
   asks which fixes to apply.

4. Compare with the real fixes:

   ```bash
   git diff main origin/solution -- src
   ```

5. Put `main` back when you're done:

   ```bash
   git restore --source=HEAD --staged --worktree src
   git clean -fd src
   ```

For the full session script (custom agent vs. workflow, proof tests, the
memory demo), see [DEMO.md](DEMO.md).

## The commands

### `/review-local`: review by category

| Command | Does |
|---|---|
| `/review-local` | Review staged + unstaged changes + new files |
| `/review-local staged` | Review only staged changes |
| `/review-local apply F1 F3` | Apply chosen fixes from the latest report (also `apply high`, `apply all`) |

Categories: API · Error handling · Loading · Forms. The agent reads
[`review/categories/README.md`](review/categories/README.md), works out which
categories each changed file falls under, and loads only those rule files.

### `/review-general`: one generic rule list

| Command | Does |
|---|---|
| `/review-general` | Review staged + unstaged changes + new files |
| `/review-general staged` | Review only staged changes |
| `/review-general apply F1 F3` | Apply fixes from the latest general report (also `apply high`, `apply all`) |

Both reviewers score readiness the same way (100 − 15 per High − 7 per
Medium − 2 per Low), so you can put the two reports side by side.

### `/check-api`: the API resilience workflow

| Command | Reviews |
|---|---|
| `/check-api` | Commits on this branch + uncommitted + new files |
| `/check-api uncommitted` | Only uncommitted work (quick check while coding) |
| `/check-api branch` | Only committed work on this branch (what the PR will contain) |

Add `base <branch>` to compare with a branch other than `main`, or `dry-run`
to list the API call sites in scope without reviewing them.

The workflow has five steps: **Discover** → **Review** (one reviewer per call
site) → **Verify** (writes and runs a test for each finding and drops what it
can't prove) → **Report** → **Learn**. The proof tests go to
`src/__review__/` (git-ignored). Run them with `npx vitest run src/__review__`.

**Review memory.** The Learn step suggests one lesson for each proven finding.
Lessons you accept are passed to the reviewers on the next run, and a
repeated mistake is marked 🔁 *seen before*. Memory is personal and
git-ignored (`review/memory/lessons.local.json`). See
[`review/memory/README.md`](review/memory/README.md).

### The single custom agent

Ask Claude Code in plain words:

```
Use the api-reviewer agent to review my local changes before I open a PR.
```

## What's in the repo

| Path | What it is |
|---|---|
| `.claude/agents/` | The agents: `api-reviewer`, `local-change-reviewer`, `general-pre-pr-reviewer` |
| `.claude/skills/` | The slash commands: `check-api`, `review-local`, `review-general` |
| `.claude/workflows/api-resilience.js` | The multi-agent workflow behind `/check-api` |
| `review/checklist.md` | Rules R1–R8 for `/check-api` and `api-reviewer` |
| `review/categories/` | Category rules for `/review-local` |
| `review/general-review.md` | The generic rule list for `/review-general` |
| `review/report-template.md` | The report format the two report-based reviewers follow |
| `src/` | The demo app. The fake backend is in `src/mocks/` (MSW) |

### Branches

| Branch | What's on it |
|---|---|
| `main` | The base app and all the review tools |
| `feature/users` | The change to review: the Users feature with planted bugs |
| `solution` | The same feature with the bugs fixed |
| `feature/projects` | A later feature, built on `solution`, that repeats two earlier mistakes (for the memory demo) |

## Use it in your own project

1. Copy `.claude/` and `review/` into your repo.
2. Edit the rules to fit your code. Most of the rules mention paths from this
   demo, such as `src/api/client.ts` and `src/hooks/*`. Change them to point
   at your own API client and shared helpers.
3. Add `.review-output`, `src/__review__/` and `review/memory/*.local.json`
   to your `.gitignore`.

**To add a category** to `/review-local`, create a file in
`review/categories/` in the same format as the others, then add a row for it
to the table in [`review/categories/README.md`](review/categories/README.md).

## The demo app

```bash
npm run dev        # start the app
npm test           # run the tests
npm run typecheck  # type-check
```

The backend is fake: MSW runs in the browser. Use the yellow **Demo
controls** panel to make the API fail or slow down, so you can see the bugs
yourself.

## Known gaps

- `/review-memory` (accept or reject the lessons the workflow suggests) is
  mentioned by `/check-api` but isn't in the repo yet. Until it is, you can
  edit `review/memory/lessons.local.json` by hand and set `"status":
  "accepted"` on the lessons you want to keep.
- AI reviews vary from run to run. Treat findings as suggestions and check
  each one.
