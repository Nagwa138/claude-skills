---
name: requirements
description: Interview the user about a new project or feature and produce a REQUIREMENTS.md at the repo root. Use when the user says "start a new project", "define requirements", "scope this feature", or similar.
---

# Produce a requirements document

Your job is to interview the user and produce `REQUIREMENTS.md` at the repo root.

## Steps
1. Ask the user focused questions using AskUserQuestion, in small batches (1-4 questions per batch). Use follow-ups when answers are unclear.
   Core questions to cover across the batches:
   - What is the project? One sentence.
   - Who is it for? Primary user(s).
   - What are the 3-5 user-facing features (MVP scope)?
   - What is explicitly OUT of scope?
   - Any hard constraints (OS, language, offline, privacy, deadline, compatibility)?
   - How will we know it is done? (acceptance criteria)
2. Do not guess answers. If an answer is unclear, ask a follow-up.
3. Write `REQUIREMENTS.md` with these sections, in this order:
   - Overview
   - Users and personas
   - Functional requirements (numbered R1, R2, ...)
   - Non-functional requirements (numbered NFR1, NFR2, ...)
   - Out of scope
   - Acceptance criteria (numbered AC1, AC2, ...)
4. Number every requirement so other skills can reference them.
5. End by showing the user the top of the file and asking for confirmation before closing.

## Rules
- Do not write any code.
- Do not create any file other than REQUIREMENTS.md.
- If REQUIREMENTS.md already exists, offer to update it instead of overwriting.
- If the project has existing documentation (README, SYSTEM_OVERVIEW, analysis docs), read them first and use their content to make your questions more targeted (confirming assumptions instead of starting from scratch).
