---
name: preflight:status
description: Show operational readiness dashboard with scores and trends
allowed-tools:
  - Read
  - Glob
  - Grep
---

<objective>
Display a dashboard of the current operational readiness status based on existing Preflight audit reports and fix plans.

Conversational output only — no files written.

**Creates:** Nothing (output to conversation only)

**Does NOT:** Edit or modify any files. Does NOT run a new audit.
</objective>

<process>

## Step 1: Check for Preflight Data

Scan for `.preflight/` directory using Glob. If it does not exist:
```
No Preflight data found.

Run /preflight to perform your first operational readiness audit.
```
Exit.

## Step 2: Load Reports

Use Glob to find all report files: `.preflight/reports/*.md`

If no reports found:
```
Preflight directory exists but no reports found.

Run /preflight to perform your first audit.
```
Exit.

For each report found:
1. Read the report
2. Extract: date, scope, overall score, verdict, domain scores, blocker/warning/info counts
3. Sort by date (most recent first)

Identify the **most recent report** as the primary display.

## Step 3: Calculate Trends

If multiple reports exist:
- Compare domain scores between the two most recent reports
- Calculate trend per domain: improved (+X.X), declined (-X.X), or unchanged (=)
- Calculate overall trend

If only one report exists, no trends available.

## Step 4: Load Fix Plans

Use Glob to find fix plan files: `.preflight/fix-plans/*.md`

For each fix plan found:
1. Read the fix plan
2. Extract: source report path, generation date, fix counts
3. Check if the fix plan references the most recent report (stale if it doesn't)

## Step 5: Present Dashboard

```
# Preflight Status

## Latest Audit

Date: [YYYY-MM-DD]
Scope: [scope description]
Overall: [X.X / 10] [verdict]

## Domain Scores

| Domain | Score | Status | Trend |
|--------|-------|--------|-------|
| Observability | X.X | [PASS/WARN/FAIL/N/A] | [+X.X / -X.X / = / —] |
| Resilience | X.X | [PASS/WARN/FAIL/N/A] | [trend] |
| Testing | X.X | [PASS/WARN/FAIL/N/A] | [trend] |
| Deployment | X.X | [PASS/WARN/FAIL/N/A] | [trend] |
| Security | X.X | [PASS/WARN/FAIL/N/A] | [trend] |
| Documentation | X.X | [PASS/WARN/FAIL/N/A] | [trend] |
| Discipline | X.X | [PASS/WARN/FAIL/N/A] | [trend] |

Domain status: PASS (7+), WARN (5-6.9), FAIL (< 5), N/A (not applicable)
Trend: — (no previous audit to compare)

## Outstanding Issues

Blockers: [count]
Warnings: [count]
Info: [count]

[If blockers > 0: list each blocker with domain and one-line summary]

## Fix Plans

[If fix plans exist:]
Latest fix plan: [path] ([date])
Source report: [path]
[If stale: "This fix plan references an older report. Run /preflight:fix to generate a new plan."]
Fixes planned: [X blockers, Y warnings]

[If no fix plans:]
No fix plans generated. Run /preflight:fix to create one from the latest report.

## Audit History

| Date | Scope | Score | Verdict |
|------|-------|-------|---------|
| [date] | [scope] | [X.X] | [verdict] |
| [date] | [scope] | [X.X] | [verdict] |

Total audits: [count]

## Next Steps

[Route based on status:]
- If blockers exist: "Fix [N] blockers before shipping. Run /preflight:fix to generate a fix plan."
- If warnings but no blockers: "Review [N] warnings. Run /preflight:fix to prioritize fixes."
- If all clear: "Operational readiness looks good. Continue with /forge:ship-prep."
- If report is older than 7 days: "Last audit was [N] days ago. Run /preflight for a fresh check."
- If fix plan is stale: "Fix plan is from an older audit. Run /preflight:fix to regenerate."
```

</process>

<success_criteria>
- [ ] .preflight/ directory scanned
- [ ] Most recent report loaded and parsed
- [ ] Domain scores displayed with status indicators
- [ ] Trends calculated if multiple reports exist
- [ ] Outstanding blockers listed individually
- [ ] Fix plan status reported (exists, stale, missing)
- [ ] Audit history shown
- [ ] Actionable next steps provided based on current state
- [ ] No files written or modified
- [ ] Graceful handling of missing data (no reports, no fix plans, first run)
</success_criteria>
