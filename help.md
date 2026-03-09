---
name: preflight:help
description: Show Preflight command reference and domain descriptions
---

<objective>
Display the complete Preflight command reference.

Output ONLY the reference content below. Do NOT add:

- Project-specific analysis
- Git status or file context
- Next-step suggestions
- Any commentary beyond the reference
</objective>

<reference>
# Preflight Command Reference

**Preflight** is an operational readiness audit framework. It scans a codebase for production-readiness across 7 engineering domains: observability, resilience, testing, deployment, security, documentation, and discipline. It produces scored reports with actionable findings and fix plans.

Preflight does NOT modify source files. It reads, analyses, and reports.

## Commands

**/preflight [scope | empty]** — Full 7-domain audit
- Explicit path: /preflight app/reading/ (audits that subtree)
- Feature name: /preflight "auth" (greps for relevant files)
- Empty: /preflight (full project scan)
- Writes report to .preflight/reports/[slug]-[date].md

**/preflight:quick [domain | file | empty]** — Fast 2-3 domain spot check
- Domain name: /preflight:quick deployment (checks that domain + Discipline)
- File path: /preflight:quick stores/reading-store.ts (infers domains from file type)
- Empty: /preflight:quick (runs Deployment + Discipline + Security — the "ship check" trio)
- Max 5 files deep per domain
- Conversational output only — no report file

**/preflight:status** — Dashboard of current readiness
- Reads most recent report and fix plans
- Shows domain scores, trends, outstanding blockers
- Recommends next action
- Conversational output only

**/preflight:fix [report-path | empty]** — Generate fix plan from report
- Explicit report: /preflight:fix .preflight/reports/full-2026-03-09.md
- Empty: /preflight:fix (uses most recent report)
- Writes fix plan to .preflight/fix-plans/[slug]-[date].md

**/preflight:help** — This reference

## The 7 Domains

| # | Domain | What It Checks |
|---|--------|----------------|
| 1 | **Observability** | Error boundaries, crash reporting integration, structured logging, analytics events, breadcrumbs, user-facing error states |
| 2 | **Resilience** | Network failure handling, retry logic, offline graceful degradation, timeout configuration, AsyncStorage error paths, race condition guards |
| 3 | **Testing** | Test file existence ratio, critical path coverage (auth, payments, data persistence), snapshot staleness, mock quality |
| 4 | **Deployment** | Environment variable validation, debug code removal, dev URL detection, build config correctness, .easignore coverage, version bumping |
| 5 | **Security** | Hardcoded secrets, input sanitization, secure storage usage, API key exposure, deep link validation, auth token handling |
| 6 | **Documentation** | README accuracy, API contract documentation, complex function documentation, changelog maintenance |
| 7 | **Discipline** | TODO/FIXME/HACK density, console.log cleanup, dead code detection, dependency freshness, type coverage (any usage), lint compliance |

## Severity Levels

| Level | Meaning | Action |
|-------|---------|--------|
| **BLOCKER** | Must fix before shipping to production | Immediate action required |
| **WARNING** | Should fix, creates risk if left unaddressed | Fix before next release |
| **INFO** | Nice to have, improves engineering quality | Fix opportunistically |

## Domain Scoring

Each domain is scored 0-10:

| Score | Meaning |
|-------|---------|
| 0-2 | Major gaps, likely production issues |
| 3-4 | Significant gaps, high risk |
| 5-6 | Partial coverage, moderate risk |
| 7-8 | Good coverage, minor gaps |
| 9-10 | Excellent, production-grade |

## Overall Verdicts

| Verdict | Condition |
|---------|-----------|
| **NOT READY** | Overall average < 5.0 |
| **RISKS** | Overall 5.0 - 6.9 |
| **READY WITH WARNINGS** | Overall 7.0 - 8.4 |
| **READY** | Overall 8.5+ |

## Anti-Hallucination Rules

Every finding in a Preflight report is held to these standards:

1. **Cites file:line** — exact location of the issue
2. **Based on read code** — never speculates about unread files
3. **Describes specific impact** — what breaks or what the risk is
4. **Not already handled** — skips issues with existing guards/handling
5. **Not a style preference** — only operational readiness concerns
6. **Marks uncertainty** — [VERIFY] prefix when not certain

## Domain N/A Handling

If a domain genuinely does not apply to the scanned code (e.g., no network calls = Resilience N/A), it is scored as N/A and excluded from the overall weighted average.

## Output Files

    .preflight/
      reports/
        full-[date].md           # Full project audit
        full-[date]-2.md         # Same-day re-runs get sequence numbers
        auth-[date].md           # Scoped audit slug
      fix-plans/
        full-[date].md           # Fix plan from report

## Integration with Forge, Prism, and Harden

| Tool | Focus | When to Use |
|------|-------|-------------|
| /forge:build-review | Design system compliance | After building a screen |
| /prism:audit | User experience (persona-scored) | After build review passes |
| /harden | Code correctness and robustness | Before committing |
| /preflight | Operational readiness | Before shipping |
| /forge:ship-prep | App Store submission checklist | After all audits pass |

Recommended pipeline:
Build -> /forge:build-review -> /prism:audit -> /harden -> /preflight -> /forge:ship-prep -> Submit

## Usage Examples

    /preflight                                     # Full 7-domain audit of entire project
    /preflight app/reading/                        # Audit the reading subtree
    /preflight "auth"                              # Audit files related to auth
    /preflight:quick                               # Ship check (Deployment + Discipline + Security)
    /preflight:quick deployment                    # Spot check Deployment + Discipline
    /preflight:quick stores/reading-store.ts       # Infer domains from file type
    /preflight:status                              # View readiness dashboard
    /preflight:fix                                 # Generate fix plan from latest report
    /preflight:fix .preflight/reports/full-2026-03-09.md  # Fix plan from specific report
</reference>
