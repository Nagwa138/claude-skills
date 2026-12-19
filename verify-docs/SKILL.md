---
name: verify-docs
description: Audit the current code against REQUIREMENTS.md and report gaps. Use when the user says "verify", "check requirements", "audit", or "did we build what we said".
---

# Verify implementation against requirements

## Steps
1. Read `REQUIREMENTS.md`.
2. For EACH numbered requirement (R*, NFR*, AC*):
   - Search the codebase for evidence (files, functions, tests).
   - Classify as: implemented / partial / missing / divergent (code does something different than doc says).
   - Record the file:line where the evidence lives (or does not).
3. Produce a report table with columns: ID | Status | Evidence | Notes.
4. For each acceptance criterion (AC*), attempt to verify it by running tests or inspecting behavior. If a test for it does not exist, propose one.
5. If ANY requirement is missing or divergent, list the top 3 fixes needed.
6. Save the report to `./audit-YYYY-MM-DD.md` next to REQUIREMENTS.md.

## Rules
- Do not modify code or REQUIREMENTS.md during the audit.
- Report findings even if uncomfortable — the point is honest gap-finding.
- If the code implements MORE than REQUIREMENTS.md describes, flag that too (scope creep).
