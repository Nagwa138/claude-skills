---
name: review
description: Review the most recently completed+tested task against its linked requirements. Use when the user says "review", "review the last task", or after /test passes.
---

# Review a completed task

Assumes `/test` already ran and tests are green. This skill focuses on whether the code matches the requirement, not whether it compiles or passes tests.

## Steps
1. Read `TASKS.md` and `REQUIREMENTS.md`.
2. Find the most recent task with `Status: done` that has a passing `### Tests` block but no `### Review` block. If none, tell the user there's nothing to review and stop.
3. For that task:
   a. Read its linked requirements (R* IDs under **Covers**).
   b. Read every file listed under **Files (predicted)** plus any file git says was changed since the task started.
   c. Walk each Acceptance bullet and confirm the code genuinely satisfies it, not just that a test passes for it.
   d. Look for problems beyond what tests catch:
      - Missed edge cases named in the requirement that no test covers
      - Weak error handling at system boundaries (HTTP, DB, serial, external HTTP)
      - Dead code, unused variables, unnecessary abstractions
      - Scope creep (changes not in **Scope**)
      - Inconsistency with how similar concerns are handled elsewhere in the codebase
      - Security or data-integrity risks (auth checks, SQL injection, race conditions)
4. Produce a short review block appended under the task in `TASKS.md`:

   ```
   ### Review (<YYYY-MM-DD>)
   - Acceptance: X/Y verified against code
   - Findings:
     - <file:line> <concise finding>
     - ...
   - Verdict: approved | changes-requested
   ```

5. Update the task's status:
   - All acceptance verified + no blocking findings → `reviewed`
   - Otherwise → `in-progress` with a one-line reason
6. If `changes-requested`, print the exact list of things to fix and suggest the user run `/develop` to address them, followed by `/test` and `/review` again.

## Rules
- Do not modify production code or tests during the review. Only edit TASKS.md.
- Do not re-run tests — trust `/test`'s result unless the Tests block is older than the latest code change, in which case flag that and ask the user to re-run `/test`.
- Cite file:line for every finding.
- Approve generously for small tasks; scrutinize carefully for anything touching data, auth, payments, or the hardware control path.
- If the task over-delivered (did more than its scope), flag it as a scope-creep finding even if the extra work is good.
