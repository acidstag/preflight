---
name: preflight:audit
description: Run a full 7-domain operational readiness audit
argument-hint: "<scope path, feature name, or empty for full project>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
---

<objective>
Run a full operational readiness audit across 7 engineering domains and produce a scored report with actionable findings.

Every finding MUST cite file:line and describe a specific operational risk. Do NOT invent findings for code you haven't read. Do NOT report style preferences. This is an operational readiness review — not a code correctness or UX audit.

**Creates:** .preflight/reports/[slug]-[date].md

**Does NOT:** Edit or modify any source files. The user applies fixes after reviewing the report.

**Bash restriction:** Use Bash ONLY for "git diff", "git ls-files", "git log", and "git status" commands. No other Bash usage.
</objective>

<context>
Arguments: $ARGUMENTS
</context>

<process>

## Step 1: Resolve Scope

Determine what to scan from $ARGUMENTS:

### Mode A — Explicit Path
If $ARGUMENTS contains "/" or looks like a directory/file path:
- Scan all .ts, .tsx, .json, and config files within that subtree
- Use Glob to enumerate files
- The slug is the directory name or first filename stem

### Mode B — Feature Grep
If $ARGUMENTS is a word or phrase (no "/", no file extension):
- Use Grep to find .ts and .tsx files containing the term
- Exclude: node_modules/, *.test.ts, *.spec.ts, __tests__/, *.d.ts, dist/, .expo/, assets/
- Cap at 20 files per domain scan
- The slug is the search term

### Mode C — Full Project (Default)
If $ARGUMENTS is empty:
- Scan the entire project: all .ts, .tsx files, plus config files (app.json, package.json, .easignore, .gitignore, tsconfig.json)
- Exclude: node_modules/, *.test.ts, *.spec.ts, __tests__/, *.d.ts, dist/, .expo/, assets/
- The slug is "full"

Print the resolved scope:

    Preflight scope: [description] ([N] source files)

## Step 2: Scan Each Domain

For each of the 7 domains, run the detection patterns below. Sample up to 20 files per domain for the full audit. Use Grep with head_limit to keep scans bounded.

---

### Domain 1: Observability

**Check for error boundaries:**
- Grep for "ErrorBoundary" in component/screen files
- Check if screens are wrapped in error boundaries

**Check for crash reporting:**
- Grep for crash reporting SDKs: "@sentry/react-native", "expo-updates", "crashlytics", "bugsnag"
- Check package.json for crash reporting dependencies

**Check for bare catch blocks:**
- Grep for `catch` blocks — examine if they log, report, or silently swallow errors
- Pattern: `catch` followed by empty block or only `console.log`

**Check for user-facing error states:**
- Search for error state handling in components (error props, error messages, fallback UI)
- Check if screens have loading/error/empty states

**Check analytics:**
- Grep for analytics event calls (track, logEvent, analytics)
- Compare screen count to analytics event coverage

---

### Domain 2: Resilience

**Check network error handling:**
- Grep for fetch/axios/supabase calls — check for .catch or try/catch wrapping
- Look for timeout configuration on network calls

**Check offline handling:**
- Grep for NetInfo, @react-native-community/netinfo, or offline detection
- Check if the app gracefully degrades without network

**Check AsyncStorage error paths:**
- Grep for AsyncStorage calls — verify they have try/catch or .catch

**Check race condition guards:**
- Look for abort controllers, cleanup functions in useEffect returns
- Check for stale closure guards (refs, mounted flags)

---

### Domain 3: Testing

**Check test file ratio:**
- Glob for *.test.ts(x), *.spec.ts(x), __tests__/ — count test files
- Count source files (excluding tests, types, assets)
- Calculate ratio: test files / source files

**Check critical path coverage:**
- Identify critical paths: auth flows, payment flows, data persistence (stores)
- Check if these have corresponding test files

**Check snapshot staleness:**
- Glob for .snap files — check modification dates relative to source files

**Check mock quality:**
- Grep test files for jest.fn() without implementation vs. realistic mocks

---

### Domain 4: Deployment

**Check build config:**
- Read app.json or app.config.ts — verify version, bundleIdentifier, scheme
- Read .easignore — check for proper exclusions (docs, marketing, originals)

**Check for debug code:**
- Grep for __DEV__ usage — ensure dev-only code is properly gated
- Grep for console.log NOT wrapped in __DEV__ checks

**Check for dev URLs:**
- Grep for "localhost", "127.0.0.1", "staging.", "dev." in non-test source files
- Verify these are behind __DEV__ gates or in config files

**Check env var handling:**
- Grep for process.env or EXPO_PUBLIC_ references
- Verify env vars are not hardcoded (check for actual values vs. references)
- Check for .env files accidentally committed

**Check version management:**
- Read app.json version and buildNumber/versionCode
- Check if version follows semver

---

### Domain 5: Security

**Check for hardcoded secrets:**
- Grep for patterns that look like API keys: strings matching sk_, pk_, Bearer, token patterns
- Grep for long alphanumeric strings (40+ chars) in source files
- Check .gitignore for .env exclusion

**Check secure storage:**
- Grep for expo-secure-store or SecureStore usage for sensitive data
- Check if auth tokens are stored in AsyncStorage (insecure) vs SecureStore

**Check deep link validation:**
- Grep for deep link handlers (Linking, useURL, expo-linking)
- Verify parameters are validated before use

**Check auth token handling:**
- Look for token storage, refresh logic, expiry handling
- Verify tokens aren't logged or exposed

**Check input sanitization:**
- Look for user input fields — verify input is validated/sanitized before use

---

### Domain 6: Documentation

**Check README:**
- Read README.md — check if it exists, is non-empty, mentions current features
- Flag if README references features/setup that no longer exist

**Check complex function documentation:**
- Grep for functions >50 lines with >3 parameters
- Check if they have JSDoc or inline comments explaining purpose

**Check changelog:**
- Look for CHANGELOG.md or equivalent

**Check package.json metadata:**
- Verify description, scripts entries are accurate and present

---

### Domain 7: Discipline

**Count annotations:**
- Grep for TODO, FIXME, HACK, XXX — count occurrences and list file:line
- Distinguish between actionable TODOs and stale ones

**Count console statements:**
- Grep for console.log, console.warn, console.error outside __DEV__ gates
- List file:line for each

**Count type escapes:**
- Grep for "as any", "@ts-ignore", "@ts-expect-error" — count and list file:line

**Check for unused code indicators:**
- Grep for commented-out code blocks (lines starting with //)
- Look for files with no imports from other project files (potential dead code)

**Check dependency freshness:**
- Read package.json dependencies — flag any known-outdated major versions

---

## Step 3: Score Each Domain (0-10)

For each domain, assign a score based on findings:

- **9-10**: No blockers, at most 1-2 INFO items. Production-grade.
- **7-8**: No blockers, minor warnings. Good coverage with small gaps.
- **5-6**: Some warnings, partial coverage. Moderate risk.
- **3-4**: Blockers present or significant gaps. High risk.
- **0-2**: Major gaps across multiple checks. Likely production issues.

If a domain genuinely does not apply to the scanned code, mark it **N/A** and exclude from the overall average.

Calculate overall score as the arithmetic mean of all scored (non-N/A) domains.

Determine verdict:
- < 5.0: **NOT READY**
- 5.0 - 6.9: **RISKS**
- 7.0 - 8.4: **READY WITH WARNINGS**
- 8.5+: **READY**

## Step 4: Anti-Hallucination Enforcement

Before including any finding, verify ALL of these:

1. **File:line citation exists.** You have the exact file path and line number. If you cannot cite a line, do NOT include the finding.
2. **You read the code.** The finding is based on code you actually read. Do NOT speculate about unread files.
3. **Impact is specific.** Describe the operational risk or production failure mode. "Could be a problem" is NOT acceptable.
4. **Not already handled.** Check for existing guards, try/catch, config settings, or documented decisions that address the concern.
5. **Not a style preference.** The finding describes an operational readiness gap — not "could be cleaner."
6. **Marks uncertainty.** If uncertain, prefix with [VERIFY]. The user should manually confirm.

## Step 5: Generate Report

Get today's date as YYYY-MM-DD.

**Collision check:** Before writing, use Glob to check if ".preflight/reports/[slug]-[date]*.md" already exists. If it does, append a sequence number: [slug]-[date]-2.md, [slug]-[date]-3.md, etc.

Create the .preflight/reports/ directory if it does not exist.

Write the report to .preflight/reports/[slug]-[date].md AND print it to conversation:

<report-format>
# Preflight Audit Report

**Date**: YYYY-MM-DD
**Scope**: [description]
**Overall Score**: X.X / 10
**Verdict**: [NOT READY / RISKS / READY WITH WARNINGS / READY]

## Domain Scores

| Domain | Score | Status |
|--------|-------|--------|
| Observability | X.X | [PASS / WARN / FAIL / N/A] |
| Resilience | X.X | [PASS / WARN / FAIL / N/A] |
| Testing | X.X | [PASS / WARN / FAIL / N/A] |
| Deployment | X.X | [PASS / WARN / FAIL / N/A] |
| Security | X.X | [PASS / WARN / FAIL / N/A] |
| Documentation | X.X | [PASS / WARN / FAIL / N/A] |
| Discipline | X.X | [PASS / WARN / FAIL / N/A] |

Domain status: PASS (7+), WARN (5-6.9), FAIL (< 5), N/A (not applicable)

## Findings

### BLOCKERS

[BLOCKER] [Domain] — [summary] (file:line)
  [description of the issue and its production impact]

### WARNINGS

[WARNING] [Domain] — [summary] (file:line)
  [description of the issue and its risk]

### INFO

[INFO] [Domain] — [summary] (file:line)
  [description]

## Summary

- X blockers, Y warnings, Z info items
- Top priority: [domain with lowest score]
- Recommended next action: [fix blockers / run /preflight:fix / review warnings / ship]
</report-format>

Omit any severity section that has zero findings (e.g., if no BLOCKERS, skip that section).

</process>

<success_criteria>
- [ ] Scope resolved correctly (explicit path / feature grep / full project)
- [ ] All 7 domains scanned with appropriate detection patterns
- [ ] Max 20 files sampled per domain
- [ ] Each domain scored 0-10 with clear rationale
- [ ] N/A domains excluded from overall average
- [ ] Overall score and verdict calculated correctly
- [ ] Every finding cites file:line — no vague references
- [ ] Every finding describes specific operational impact
- [ ] No findings for code not actually read
- [ ] No style preferences reported as findings
- [ ] Uncertain findings marked with [VERIFY]
- [ ] Already-handled issues not re-reported
- [ ] Report printed to conversation
- [ ] Report file written to .preflight/reports/[slug]-[date].md
- [ ] Report filename collision handled with sequence numbers
- [ ] .preflight/reports/ directory created if needed
- [ ] No source files edited or modified
- [ ] Bash used ONLY for git commands
</success_criteria>
