---
name: team-docs
description: Generate and maintain a team-docs/ folder with developer-facing documentation. Creates the folder with initial docs on first run; otherwise updates only the sections affected by the most recent reviewed task. Use after /review approves a task, or when the user says "update team docs", "team docs", "sync docs", "refresh team docs".
---

# Maintain team-docs/

Keep `team-docs/` accurate so any developer joining the project can understand the system, the code layout, the setup, and the architectural decisions — without asking the original author.

## The folder structure

```
team-docs/
├── README.md         Index with links to every doc below + last-synced marker
├── ARCHITECTURE.md   High-level system design, components, data flow (Mermaid diagrams)
├── CODE_MAP.md       Directory tree with one-line explanations of folders + key files
├── DEVELOPMENT.md    Setup, build, run, test, debug, environment variables
├── DECISIONS.md      ADR-style log of significant architectural decisions
├── CONVENTIONS.md    Code style, naming, error handling, testing patterns
└── GLOSSARY.md       Domain-specific terms (only if the project is domain-heavy)
```

## Steps

### First-time run (folder missing)

1. Check if `team-docs/` exists. If not, this is a bootstrap run.
2. Read everything you can find in the repo:
   - `REQUIREMENTS.md`, `TASKS.md`, root `README.md`, `CLAUDE.md`
   - Package manifests: `go.mod`, `package.json`, `requirements.txt`, `composer.json`, `pubspec.yaml`, `Cargo.toml`
   - Top-level folder names and a sample of source files from each
   - CI configs (`.github/workflows/`, `Makefile`, `docker-compose.yml`)
3. Create `team-docs/` and generate every file listed above. Fill with real content pulled from what you read — no placeholders.
4. `ARCHITECTURE.md`: include at least one Mermaid diagram showing main components and data flow. Describe each component in 1-2 sentences.
5. `CODE_MAP.md`: walk every top-level folder and the main source folder(s); one clear line per folder; highlight key files (`main.go`, `settings.py`, etc.).
6. `DEVELOPMENT.md`: list the exact commands to install, build, run tests, lint, and deploy — pulled from CI / scripts / Makefile, otherwise inferred from the manifest. Include an "env vars" table with name, purpose, example.
7. `DECISIONS.md`: start with any decisions already captured (e.g. a "Decisions log" in REQUIREMENTS.md). Format each as an ADR: *Date · Context · Decision · Consequences*.
8. `CONVENTIONS.md`: start with language defaults (gofmt + golangci-lint for Go, PEP8 for Python, PSR-12 for PHP, etc.) + any explicit conventions found in code (naming, error wrapping, test layout).
9. `GLOSSARY.md`: extract 5-15 domain terms a new dev would Google. One line per term. Skip if the project isn't domain-heavy.
10. Write `README.md` last — index every file with a one-line summary and a footer: `Last synced: <YYYY-MM-DD> · bootstrap`.
11. Append a bootstrap entry to `DECISIONS.md`.

### Subsequent runs (folder exists)

1. Read `team-docs/README.md` footer to find the last-synced task ID.
2. Read `TASKS.md`. Find every task with `Status: reviewed` whose ID is greater than the last-synced one.
3. For each unsynced task, read the files listed under **Files (predicted)** plus any file git shows was actually changed since the task started (`git log --name-only <start>..HEAD`).
4. Decide which doc(s) need updating per change:

   | Change in code | Doc to update |
   |---|---|
   | New package / folder / top-level directory | `CODE_MAP.md` |
   | New dependency added to a manifest | `DEVELOPMENT.md` |
   | Changed build / run / test / env-var instructions | `DEVELOPMENT.md` |
   | New service / API / component / data flow | `ARCHITECTURE.md` (update diagram + prose) |
   | New or changed data model entity or relation | `ARCHITECTURE.md` (data model section) |
   | New naming rule / pattern / convention established | `CONVENTIONS.md` |
   | Significant architectural choice made | Append an ADR to `DECISIONS.md` |
   | New domain term introduced in code or docs | `GLOSSARY.md` |

5. Make surgical edits — never rewrite a whole doc when a small change would do.
6. Update `README.md` footer: `Last synced: <YYYY-MM-DD> · task T<N>`.
7. Report to the user: which docs you touched and which tasks you synced, in a 3-5 line summary.

## Rules

- Write for a developer joining next Monday who has never seen this project.
- Prefer short, scannable sections. Use tables, bulleted lists, and Mermaid diagrams over long prose.
- Every ARCHITECTURE diagram MUST be Mermaid, not ASCII.
- No marketing language. No emojis. Facts and examples only.
- Do not duplicate content across files — link between them instead.
- Do not touch production source code. Only read.
- If the only recent task was trivial (fixed a typo, bumped a version), say so and skip the sync.
- Never leave `TODO` / `TBD` / `FIXME` in team-docs. If something is unknown, write what IS known and tag it: `[unconfirmed]`.
- Preserve the last-synced marker format exactly so future runs can parse it: `Last synced: YYYY-MM-DD · task T<N>` (or `bootstrap`).
