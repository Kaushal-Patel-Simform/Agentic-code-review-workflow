# Local change review · {{branch}} · {{scope}} · {{date time}}

**Report file:** `{{file name}}` · **Reviewed:** {{the topic files, e.g. UserList, AddUserForm, users API}}

| Verdict | Readiness | Scope | Files | Categories matched |
|---------|-----------|-------|-------|--------------------|
| {{✅ Ready for PR \| ⚠️ Ready, fixes recommended \| ❌ Fix before PR}} | **{{score}}/100** | {{staged + unstaged + new files \| staged only}} | {{n}} | {{API, ERR, …}} |

## Findings overview

| Fix | Severity | Rule | File:line | Problem |
|-----|----------|------|-----------|---------|
| [F1](#f1) | 🔴 High | {{LOAD-1}} | {{src/…:24}} | {{one line}} |

{{If there are no findings, write "No findings." instead of the table.}}

## KPIs

### Rules by category

| Category | Rules checked | ✅ Passed | ❌ Failed | ➖ N/A |
|----------|---------------|-----------|-----------|--------|
| API | | | | |
| ERR | | | | |
| LOAD | | | | |
| FORM | | | | |
| **Total** | | | | |

{{If one finding fails more than one rule, add one line under the table saying so.}}

### Findings by severity

| 🔴 High | 🟠 Medium | 🟡 Low | Total |
|---------|-----------|--------|-------|
| | | | |

### User impact

| Impact type | Count | Fixes |
|-------------|-------|-------|
| {{Stuck UI}} | {{n}} | {{F1, F3}} |

{{One row per impact type that has at least one finding, most findings first. If there are no findings, write "No user impact." instead of the table.}}

### Estimated fix effort

| Size | Time per fix | Fixes | Count | Minutes |
|------|--------------|-------|-------|---------|
| S | ≈ 5 min | {{F1, F2}} | {{n}} | {{n × 5}} |
| M | ≈ 15 min | | | |
| L | ≈ 45 min | | | |
| **Total** | | | **{{n}}** | **~{{sum}} min** |

### Coverage

| Review coverage | Reviewed lines | Changed lines | Finding density |
|-----------------|----------------|---------------|-----------------|
| {{82%}} | {{240}} | {{293}} | {{2.5 per 100 changed lines \| n/a}} |

### Unmatched files (not reviewed)

| File | Reason |
|------|--------|
| {{src/App.tsx}} | {{only wiring: no API call, async state or form}} |
| {{src/…test.tsx}} | test file |

{{If every file was reviewed, write "None." instead of the table.}}

### Hotspot files

| File | Findings | 🔴 High | 🟠 Medium | 🟡 Low | Fixes |
|------|----------|---------|-----------|--------|-------|
| {{src/…}} | {{n}} | | | | {{F1, F2}} |

{{If no file has a finding, write "No hotspots." instead of the table.}}

## What changed → which categories

| File | Changed lines | Status | Categories |
|------|---------------|--------|------------|
| src/… | 12–40 | staged / unstaged / new | API, LOAD |

## Findings

<a id="f1"></a>
### 🔴 F1 · {{RULE-ID}} · {{rule title}}

| | |
|---|---|
| **Severity** | 🔴 High |
| **Location** | `{{file}}:{{line}}` |
| **User impact** | {{impact type}} |
| **Confidence** | {{Confirmed (traced in code) \| Likely (depends on runtime behaviour)}} |
| **Effort** | {{S ≈ 5 min \| M ≈ 15 min \| L ≈ 45 min}} |
| **Also relates to** | {{other rule IDs, or "—"}} |

**Problem:** {{one line}}

**What the user sees:** {{what the user sees}}

**Scenario**

1. {{What the user does}}
2. {{What the API returns or how it behaves}}
3. {{What happens in the UI}}

<details>
<summary><b>Fix</b>: {{one-line description of the fix}}</summary>

`{{file}}`, replace:
```tsx
{{exact current code, copied verbatim}}
```
with:
```tsx
{{new code}}
```
{{If the fix needs more than one edit, add more replace/with pairs, each with its file.}}

</details>

---

{{Repeat for every finding, in ID order. Severity badges: 🔴 High · 🟠 Medium · 🟡 Low.}}

## Rule checklist

Every rule of every matched category, so nothing is skipped silently.
One table per matched category, in the order API, ERR, LOAD, FORM.

### API · API integration · {{passed}}/{{checked}} passed

| Rule | Title | Result | Evidence |
|------|-------|--------|----------|
| API-1 | No stale responses | ❌ [F2](#f2) | src/components/UserList.tsx:18 |
| API-2 | Go through the shared client | ✅ Pass | all calls go through src/api/users.ts |
| API-5 | Request input is encoded | ➖ N/A | no URL parameters in the change |

### ERR · Error handling · {{passed}}/{{checked}} passed

| Rule | Title | Result | Evidence |
|------|-------|--------|----------|
| ERR-1 | {{title}} | | |

{{Same table for LOAD and FORM. Leave out categories that matched no change.}}

## Apply fixes

Nothing has been changed. To apply, answer the question in chat, or run
`/review-local apply F1 F3` (or `apply all`, `apply high`).
