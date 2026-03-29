# Edge Case Hunter

A Claude Code skill that systematically finds bugs, crashes, security issues, and data corruption risks in any codebase.

## What It Does

Edge Case Hunter applies **12 attack vectors** to your codebase to find bugs before your users do:

| # | Vector | What It Finds |
|---|---|---|
| 1 | Type Coercion | String where number expected, null vs undefined vs "" |
| 2 | Boundary Values | Zero, MAX_INT, empty arrays, year 9999 |
| 3 | Null/Missing | Missing fields, nested nulls, optional fields |
| 4 | Race Conditions | Double-submit, concurrent mutations, stale closures |
| 5 | Injection | SQL, XSS, command, path traversal, CRLF, CSV formula |
| 6 | Overflow | 1M entries, regex DoS, stack overflow, memory exhaustion |
| 7 | Encoding | UTF-8 BOM, emoji, RTL, null bytes, homoglyphs |
| 8 | State Machines | Skip states, invalid transitions, orphaned states |
| 9 | Concurrency | Two tabs, optimistic updates, duplicate webhooks |
| 10 | File Formats | Corrupted CSV/Excel/PDF, ZIP bombs, polyglot files |
| 11 | API Contracts | Extra fields, missing auth, pagination edge cases |
| 12 | UI Edge Cases | Double-click, paste exploits, browser back, zoom 400% |

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Global (all projects)
cp SKILL.md ~/.claude/skills/edge-case-hunter/SKILL.md

# Per-project
cp SKILL.md .claude/skills/edge-case-hunter/SKILL.md
```

## Usage

```
# Full scan of entire app
/edge-case-hunter scan

# Hunt in specific file/directory
/edge-case-hunter hunt src/lib/parser.ts

# Fuzz a specific function
/edge-case-hunter fuzz parseCSV

# Security-focused audit
/edge-case-hunter audit security

# Data integrity audit
/edge-case-hunter audit data

# State machine & race condition audit
/edge-case-hunter audit state

# UI/UX edge case audit
/edge-case-hunter audit ui

# Performance stress test
/edge-case-hunter stress src/api/

# Generate report from last scan
/edge-case-hunter report
```

## Output

For each bug found, you get:

```
## BUG-1: CSV automapper fails silently on empty file

Severity: HIGH
Vector: 3 (Null/Missing)
Location: src/actions/audit.ts:47
Reproduction:
1. Upload empty CSV file (0 bytes)
2. parseFile returns { headers: [], rows: [] }
3. autoMapCSV receives empty headers
4. Audit shows no results, no error

Impact: User sees no error but audit is empty
Fix suggestion: Add early return with clear error when rows.length === 0
```

## Technology Support

Built-in patterns for:
- **Next.js** (App Router, Server Actions, middleware)
- **TypeScript** (type safety gaps, `as` casts, `any` propagation)
- **Database** (N+1, missing transactions, race conditions)
- **Auth** (NextAuth/Auth.js session gaps, role escalation)
- **Payments** (Stripe webhooks, double charge, subscription sync)
- **File Parsing** (CSV, Excel, PDF edge cases)

## How It Works

1. **Reconnaissance** — Maps all input points, state transitions, and external dependencies
2. **Hunt** — Applies 12 attack vectors systematically to each surface
3. **Triage** — Categorizes findings by severity (CRITICAL/HIGH/MEDIUM/LOW)
4. **Test Generation** — Writes failing tests that reproduce each bug
5. **Fix Suggestions** — Provides concrete code changes for each finding

## Real Bugs Found

This skill has found real bugs in production codebases:

- CSV parser stripping quotes (breaking RFC 4180 compliance)
- `decision.toLowerCase()` crashing on numeric values
- Missing case normalization ("MALE" vs "Male" treated as different groups)
- Race condition on subscription quota checks
- Missing `notFound()` in dynamic routes (200 for non-existent pages)

## License

MIT
