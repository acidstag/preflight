---
name: preflight:quick
description: Fast 2-3 domain operational readiness spot check
argument-hint: "<domain name, file path, or empty for ship check>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

<objective>
Run a lightweight operational readiness check using 2-3 auto-selected domains.

Conversational output only — no report file written. Same anti-hallucination rules as the full audit: every finding cites file:line and describes a specific operational risk.

**Creates:** Nothing (output to conversation only)

**Does NOT:** Edit or modify any source files.

**Bash restriction:** Use Bash ONLY for "git diff", "git ls-files", and "git status" commands. No other Bash usage.
</objective>

<context>
Arguments: $ARGUMENTS
</context>

<process>

## Step 1: Select Domains

Determine which 2-3 domains to check based on $ARGUMENTS:

### If $ARGUMENTS names a domain:
Map to the matching domain + always include Discipline as a second lens:

| Argument | Domains |
|----------|---------|
| observability | Observability, Discipline |
| resilience | Resilience, Discipline |
| testing | Testing, Discipline |
| deployment | Deployment, Discipline |
| security | Security, Discipline |
| documentation | Documentation, Discipline |
| discipline | Discipline only |

### If $ARGUMENTS is a file path:
Infer domains from the file type:

| File Type | Detection | Domains |
|-----------|-----------|---------|
| Screen/component | app/ path, contains JSX | Observability, Resilience |
| Store | "store" in name, zustand import | Resilience, Security |
| Utility/helper | utils/ path, pure functions | Testing, Discipline |
| Config | .json, app.config, .env | Deployment, Security |
| Hook | use* filename | Resilience, Discipline |
| Type/constant | types/, constants/ | Discipline only |

### If $ARGUMENTS is empty (default — "ship check"):
Use the ship check trio: **Deployment + Discipline + Security**

Print selected domains:

    Preflight quick: [domain1], [domain2] [, domain3]

## Step 2: Resolve Files

Determine which files to scan for each selected domain:

- If $ARGUMENTS was a file path: scan that file and up to 4 related files (imports, same directory)
- If $ARGUMENTS was a domain name or empty: scan project-wide but **max 5 files per domain**
  - Prioritize files most relevant to the domain (e.g., Deployment scans config files first, Security scans auth files first)

Exclude: node_modules/, *.test.ts, *.spec.ts, __tests__/, *.d.ts, dist/, .expo/, assets/

## Step 3: Scan Selected Domains

Apply the same detection patterns as the full audit (see /preflight audit.md), but limited to:
- Max 5 files read per domain
- Focus on the highest-signal checks for each domain

## Step 4: Anti-Hallucination Enforcement

Before including any finding, verify ALL of these:

1. **File:line citation exists.** Exact file path and line number required.
2. **You read the code.** Finding based on actually-read code only.
3. **Impact is specific.** Describe the operational risk. No "could be a problem."
4. **Not already handled.** Check for existing guards/handling.
5. **Not a style preference.** Only operational readiness gaps.
6. **Marks uncertainty.** [VERIFY] prefix when not certain.

## Step 5: Output

Print directly to conversation. Do NOT write any files.

### If findings exist:

<example-output>
PREFLIGHT QUICK — [scope description]
Domains: [domain1], [domain2]

[BLOCKER] [Domain] — [summary] (file:line)
  [1-2 sentence description + impact]

[WARNING] [Domain] — [summary] (file:line)
  [1-2 sentence description + risk]

[INFO] [Domain] — [summary] (file:line)
  [1-2 sentence description]

---
[total] findings ([blockers] blockers / [warnings] warnings / [info] info)
Run /preflight for full 7-domain audit.
</example-output>

### If clean:

<example-output>
PREFLIGHT QUICK — [scope description]
Domains: [domain1], [domain2]

CLEAN — no operational readiness issues found in spot check.
Run /preflight for full 7-domain audit.
</example-output>

</process>

<success_criteria>
- [ ] Domains auto-selected correctly based on argument type
- [ ] Max 5 files scanned per domain
- [ ] Every finding cites file:line
- [ ] Every finding describes specific operational impact
- [ ] No findings for unread code
- [ ] No style preferences reported
- [ ] Uncertain findings marked [VERIFY]
- [ ] Concise conversational output
- [ ] No file written
- [ ] No source files edited or modified
- [ ] Bash used ONLY for git commands
</success_criteria>
