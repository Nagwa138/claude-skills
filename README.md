# claude-skills

A small set of [Claude Code](https://docs.claude.com/en/docs/claude-code) skills that implement a disciplined `requirements → plan → develop → test → review → team-docs → verify` loop for software projects.

## The seven skills

| Skill | What it does |
|---|---|
| **`/requirements`** | Interviews you about a project or feature, writes `REQUIREMENTS.md` at the repo root with numbered requirements (R*, NFR*, AC*). |
| **`/plan`** | Reads `REQUIREMENTS.md`, breaks it into ordered, independently-reviewable tasks, writes `TASKS.md`. Every task maps to specific requirement IDs. |
| **`/develop`** | Implements one pending task at a time. Marks it `in-progress`, writes the code scoped strictly to that task, marks it `done`. One task in-progress at a time. |
| **`/test`** | Writes tests for the just-developed task's acceptance bullets. Runs `go test ./...` (or project equivalent). If tests fail because of a code bug, sends the task back to `/develop`. |
| **`/review`** | Assumes tests are green. Audits the code against the requirement for edge cases, scope creep, security/data risks. Verdict `approved` or `changes-requested`. |
| **`/team-docs`** | Maintains a lean `team-docs/` folder — three files only: `SYSTEM.md` (components / features / endpoints as facts) and `PROCESSES.md` (Mermaid diagrams for key workflows), plus a README index. Bootstraps on first run, then updates only what the latest reviewed task changed. |
| **`/verify-docs`** | End-of-phase audit. Walks every requirement, finds evidence (or absence) in code, classifies as implemented / partial / missing / divergent. Produces `audit-YYYY-MM-DD.md`. |

## The flow

```mermaid
flowchart LR
    A([/requirements]) --> R[(REQUIREMENTS.md)]
    R --> B([/plan])
    B --> T[(TASKS.md)]
    T --> C([/develop])
    C --> D([/test])
    D -- tests green --> E([/review])
    D -- tests red --> C
    E -- approved --> S([/team-docs])
    E -- changes-requested --> C
    S --> TD[(team-docs/)]
    S --> N{more tasks?}
    N -- yes --> C
    N -- no --> F([/verify-docs])
    F --> G[(audit-YYYY-MM-DD.md)]

    classDef skill fill:#36BCF7,stroke:#0D1117,color:#0D1117,font-weight:bold
    classDef doc fill:#0D1117,stroke:#36BCF7,color:#36BCF7
    class A,B,C,D,E,F,S skill
    class R,T,G,TD doc
```

- **`REQUIREMENTS.md`** is the single source of truth — set once, referenced forever.
- **`TASKS.md`** is the running build-progress ledger (each task has `pending` / `in-progress` / `done` / `reviewed` status plus `### Tests` and `### Review` blocks).
- **`team-docs/`** is the living onboarding library for human developers — architecture, code map, setup, decisions, conventions, glossary. Updated after each reviewed task.
- **`audit-YYYY-MM-DD.md`** captures what slipped past task reviews.

## Install

### Option 1 — global (all projects on your machine)

```bash
# macOS / Linux
git clone https://github.com/Nagwa138/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/*/ ~/.claude/skills/
```

```powershell
# Windows PowerShell
git clone https://github.com/Nagwa138/claude-skills.git
New-Item -ItemType Directory -Path "$HOME\.claude\skills" -Force | Out-Null
Copy-Item claude-skills\* "$HOME\.claude\skills\" -Recurse -Force
```

After copying, start Claude Code in any project and type `/requirements`, `/plan`, etc.

### Option 2 — project-local (committed to your repo)

```bash
cd your-project
git clone https://github.com/Nagwa138/claude-skills.git .claude/skills
# or copy specific skills only
```

Project-local skills override global ones with the same name.

## How to use

In any project:

```
cd your-project
claude

you> /requirements              # → produces REQUIREMENTS.md
you> /plan                      # → produces TASKS.md
you> /develop                   # → implements next task
you> /test                      # → writes + runs tests
you> /review                    # → audits against requirement
you> /team-docs                 # → updates team-docs/ with what changed
# loop /develop → /test → /review → /team-docs until all tasks reviewed
you> /verify-docs               # → final audit
```

## Design principles

- **Numbered IDs everywhere.** Requirements (R1, R2, …), non-functionals (NFR1, …), acceptance criteria (AC1, …), tasks (T1, T2, …). Every artifact can reference every other.
- **One task in-progress at a time.** Keeps diffs small, reviews focused, and makes it easy to abandon and restart.
- **Tests before review.** `/review` trusts green tests and spends its budget on requirement conformance, edge cases, scope creep, and security — not on things the compiler and test runner would have caught.
- **No skill modifies code outside its lane.** `/review` and `/test` can edit `TASKS.md`; only `/develop` edits production code.
- **Shared Markdown artifacts.** Everything a human or LLM needs lives in plain text files at the repo root. No DB, no external service.

## License

MIT — do what you want. Credit appreciated but not required.
