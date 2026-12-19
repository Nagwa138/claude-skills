---
name: develop
description: Implement the next pending task from TASKS.md. Use when the user says "develop", "implement next task", or references a specific task like "implement T3".
---

# Implement one task at a time

## Steps
1. Read `TASKS.md`. If missing, tell the user to run `/plan` first and stop.
2. Pick the task to work on:
   - If the user named one (e.g. "T3"), use that.
   - Otherwise take the first task with `Status: pending`.
3. Mark that task `Status: in-progress` in TASKS.md.
4. Read the linked requirements (the R* IDs under **Covers**) in REQUIREMENTS.md.
5. Restate the task in one sentence and show the implementation plan (files to touch). Wait for user approval if the plan deviates from **Files (predicted)**.
6. Implement — scoped strictly to this task.
7. When done, mark `Status: done` in TASKS.md and append a one-line summary of what changed.
8. Tell the user: "Task T<N> is done. Run /review to verify." Stop.

## Rules
- Only one task in-progress at a time. If another task is already in-progress, finish or abandon it first.
- Do not implement tasks outside what's listed in TASKS.md. If you need new scope, add a task via /plan first.
- Do not run /review yourself — the user explicitly calls it.
- Keep the diff minimal and focused on the task scope.
