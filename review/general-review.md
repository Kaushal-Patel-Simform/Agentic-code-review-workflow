# General pre-PR review rules · `GEN`

One flat list of generic rules, used by the **general-pre-pr-reviewer** agent
(`/review-general`). This is the kind of PR checklist most teams start with:
short, broad and the same for every project. Unlike `review/categories/`, it
has no routing, no domain knowledge, no failure examples and no fix patterns.
Every rule applies to every changed file.

## How to use these rules

- Review only lines the change adds or modifies.
- Check every rule against every changed file. Mark each rule ✅ Pass,
  ❌ (finding ids) or ➖ N/A.
- Use your judgment for severity.

## Severity

| Severity | Meaning | Score cost |
|----------|---------|-----------|
| High | Bug, data loss, security issue, or the feature does not work | −15 |
| Medium | Likely to cause problems or make the code hard to maintain | −7 |
| Low | Style, naming or polish | −2 |

## Rules

#### GEN-1 · High · No obvious bugs
The code does what it is meant to do. Logic and conditions are correct.

#### GEN-2 · High · Errors are handled
Code that can fail has error handling.

#### GEN-3 · High · No security issues
No hard-coded secrets, no unsafe handling of user input.

#### GEN-4 · Medium · Types are used properly
No `any` or `@ts-ignore` without a reason.

#### GEN-5 · Medium · Tests are included
New behaviour has tests.

#### GEN-6 · Low · Readable code
Clear names, small functions and components, no duplicated logic.

#### GEN-7 · Low · No leftover code
No `console.log`, commented-out code, unused imports or `TODO`s without a ticket.

#### GEN-8 · Low · Follows project conventions
Matches the existing folder structure, naming and formatting.
