---
name: plan
description: Break REQUIREMENTS.md into an ordered task list and save to TASKS.md. Use when the user says "plan tasks", "break down requirements", "make a task list", or after /requirements completes.
---

# Plan tasks from requirements

## Steps
1. Read `REQUIREMENTS.md`. If missing, tell the user to run `/requirements` first and stop.
2. Produce `TASKS.md` next to REQUIREMENTS.md with a numbered list of concrete, independently reviewable tasks.
3. Each task MUST have this shape:

   ```
   ## T<N>: <short title>
   - **Covers:** R<x>, R<y>  (requirement IDs it fulfills — can be multiple)
   - **Scope:** 1-3 sentences describing what will change.
   - **Files (predicted):** list of files to create or edit
   - **Acceptance:** how we'll know this task is done (bulleted)
   - **Status:** pending
   ```

4. Ordering rules:
   - Dependencies first (e.g. data model before UI).
   - One concern per task — if a task touches more than ~3 files or spans two subsystems, split it.
   - No task should take more than one focused session to implement.
5. Map EVERY requirement to at least one task. If a requirement can't be mapped, flag it and ask the user.
6. After writing TASKS.md, show the user the task titles and ask for confirmation / reordering.

## Rules
- Do not write any code.
- Do not invent requirements that aren't in REQUIREMENTS.md.
- Status values are: `pending`, `in-progress`, `done`, `reviewed`.
- If TASKS.md already exists, offer to update it instead of overwriting.
