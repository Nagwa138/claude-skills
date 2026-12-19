---
name: test
description: Write and run tests for the most recently developed task. Use when the user says "test", "write tests", "run tests", or after /develop finishes a task.
---

# Test a completed task

## Steps
1. Read `TASKS.md` and `REQUIREMENTS.md`.
2. Find the most recent task with `Status: done` that does not yet have a `### Tests` block. If none, tell the user there's nothing to test and stop.
3. For that task:
   a. Read its linked requirements (R* IDs under **Covers**) and its **Acceptance** bullets.
   b. Read every file listed under **Files (predicted)** plus any file git says was changed since the task started.
   c. Decide the test layer per package:
      - Pure domain / util / parser code → unit tests in `*_test.go` next to the code.
      - HTTP handlers → `net/http/httptest` tests.
      - DB-touching code → integration tests against a real DB (per project convention; never mocks for DB).
      - Serial / hardware code → unit-test the frame encoder and CRC; stub the port with an in-memory `io.ReadWriter`.
4. For EACH **Acceptance** bullet, add at least one test that would fail if the bullet were violated. Name tests after the bullet (e.g. `TestOrderCreateAllocatesFreeCell`).
5. Also cover these generic cases where applicable: happy path, empty input, invalid input, boundary values, error propagation.
6. Run the tests:
   - Prefer running only the touched packages first: `go test ./internal/<pkg>/...`
   - Then run the full suite: `go test ./...`
   - If a race-sensitive package, also run with `-race`.
7. Record the result in `TASKS.md` by appending UNDER the task:

   ```
   ### Tests (<YYYY-MM-DD>)
   - Packages: <pkg list>
   - Added: <test name list>
   - Command: `go test ./...`
   - Result: PASS (<N> tests, <F> failures, <C>% coverage of touched packages)
   ```

8. Decide follow-up based on the result:
   - **All tests pass** → keep task `Status: done`. Tell the user: "Tests green for T<N>. Run /review."
   - **Tests fail because the test is wrong** → fix the test, re-run, record.
   - **Tests fail because the code is wrong** → do NOT edit production code here. Flip task `Status: in-progress`, list what the code should do differently, tell the user to run /develop to fix.

## Rules
- Do not modify production code. If a test reveals a code bug, send it back to `/develop`.
- Do not test unrelated code. Scope matches the task's **Files**.
- If a test needs fixtures, put them under `testdata/` next to the test.
- Use table-driven tests when there are >2 similar cases.
- Prefer real dependencies (real DB, real serial via loopback in tests) over mocks — follow project guidance in CLAUDE.md if present.
- Coverage is informational, not a gate — a 94%-covered feature with weak assertions is worse than a 60%-covered feature that actually catches regressions.
