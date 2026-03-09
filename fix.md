---
name: preflight:fix
description: Generate a prioritized fix plan from a Preflight audit report
argument-hint: "<report path or empty for latest>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
---

<objective>
Read a Preflight audit report and generate a specific, actionable fix plan for all BLOCKER and WARNING findings. Each fix includes the file to modify, what to change, a code pattern or snippet, and estimated complexity.

**Creates:** .preflight/fix-plans/[slug]-[date].md

**Does NOT:** Edit or modify any source files. The user applies fixes from the plan.
</objective>

<context>
Arguments: $ARGUMENTS
</context>

<process>

## Step 1: Locate Report

### If $ARGUMENTS specifies a report path:
- Read the specified file
- Verify it's a Preflight report (contains "Preflight Audit Report" header or domain scores table)
- If not found or not a valid report, tell the user and exit

### If $ARGUMENTS is empty:
- Use Glob to find all files in .preflight/reports/*.md
- Sort by modification time (most recent first)
- Read the most recent report
- If no reports exist, tell the user to run /preflight first and exit

Print:

    Fix plan source: [report path] ([date])

## Step 2: Extract Findings

Parse the report and extract all BLOCKER and WARNING findings. For each finding, capture:
- Severity (BLOCKER or WARNING)
- Domain
- Summary
- File path and line number
- Description and impact

If the report has zero BLOCKER and WARNING findings:
```
No blockers or warnings found in [report path].

Nothing to fix — operational readiness looks good.
```
Exit without writing a file.

## Step 3: Research Fix Patterns

For each finding, read the referenced file (at the cited line and surrounding context) to understand:
- The current code structure
- Existing patterns in the codebase that could serve as a template
- What specifically needs to change

Look for existing patterns in the project that already solve similar problems. Prefer suggesting patterns that are consistent with the codebase's existing conventions.

## Step 4: Generate Fix Actions

For each finding, produce a specific fix action:

- **File**: The exact file path to modify
- **Action**: What to add, modify, or remove
- **Pattern**: A code snippet, reference to an existing pattern in the codebase, or clear description of the change. If a similar pattern exists elsewhere in the project, reference it (e.g., "Follow the pattern in utils/api.ts:45")
- **Complexity**: Estimate the effort:
  - **trivial**: < 5 minutes, single-line or simple addition
  - **moderate**: 15-30 minutes, requires understanding context, multi-line changes
  - **significant**: 1+ hours, new module, architectural change, or cross-cutting concern

## Step 5: Order Fixes

Group fixes by priority, then by domain:

1. **Priority 1 — Blockers**: Must fix before shipping. Ordered by dependency (fixes that unblock other fixes come first).
2. **Priority 2 — Warnings**: Should fix. Ordered by impact (highest-risk first).

Within each priority level, identify dependencies between fixes:
- If fix B requires fix A to be done first, note the dependency
- If fixes can be done in parallel, note that too

## Step 6: Write Fix Plan

Get today's date as YYYY-MM-DD. Use the same slug as the source report.

**Collision check:** Before writing, use Glob to check if ".preflight/fix-plans/[slug]-[date]*.md" already exists. If it does, append a sequence number.

Create the .preflight/fix-plans/ directory if it does not exist.

Write the fix plan AND print a summary to conversation:

<fix-plan-format>
# Preflight Fix Plan

**Source Report**: [path to report]
**Generated**: YYYY-MM-DD
**Fixes**: X blockers, Y warnings

## Priority 1 — Blockers

### [Domain] — [Finding summary]
- **File**: path/to/file.ts
- **Action**: [Add/Modify/Remove] [what specifically]
- **Pattern**:
  ```typescript
  // code snippet or reference
  ```
- **Complexity**: [trivial / moderate / significant]
- **Dependencies**: [none / requires fix N]

### [Domain] — [Finding summary]
- **File**: path/to/file.ts
- **Action**: [description]
- **Pattern**: Follow the pattern in [existing-file:line]
- **Complexity**: [complexity]
- **Dependencies**: [dependencies]

## Priority 2 — Warnings

### [Domain] — [Finding summary]
- **File**: path/to/file.ts
- **Action**: [description]
- **Pattern**:
  ```typescript
  // code snippet or reference
  ```
- **Complexity**: [complexity]
- **Dependencies**: [dependencies]

## Execution Order

1. [fix A] — no dependencies
2. [fix B] — depends on #1
3. [fix C] — no dependencies (can parallel with #1-2)
4. [fix D] — depends on #2

## Effort Summary

| Complexity | Count |
|------------|-------|
| Trivial | X |
| Moderate | Y |
| Significant | Z |
</fix-plan-format>

Print a conversational summary after writing:

```
Fix plan written to [path].

[X] blockers + [Y] warnings = [total] fixes
Effort: [trivial count] trivial, [moderate count] moderate, [significant count] significant

Start with: [first fix description] ([file path])
```

</process>

<success_criteria>
- [ ] Report located (from argument or most recent)
- [ ] All BLOCKER and WARNING findings extracted
- [ ] Each fix references the actual file and line from the finding
- [ ] Code patterns/snippets provided are based on actual codebase conventions
- [ ] Fix complexity estimated realistically
- [ ] Dependencies between fixes identified
- [ ] Execution order accounts for dependencies
- [ ] Fix plan written to .preflight/fix-plans/[slug]-[date].md
- [ ] Filename collision handled with sequence numbers
- [ ] .preflight/fix-plans/ directory created if needed
- [ ] Conversational summary printed with starting point
- [ ] No source files edited or modified
- [ ] Graceful exit if no blockers/warnings to fix
</success_criteria>
