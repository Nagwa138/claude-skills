---
name: team-docs
description: Generate and maintain a lean team-docs/ folder. Three files only — SYSTEM.md (components / features / endpoints) and PROCESSES.md (Mermaid diagrams of each key workflow), plus a README index. Creates the folder on first run; otherwise updates only what the latest reviewed task changed. Use after /review approves a task, or when the user says "update team docs", "team docs", "sync docs".
---

# Maintain team-docs/

Lean onboarding documentation. Only three files. Facts live in `SYSTEM.md`, flows live in `PROCESSES.md`.

## Folder structure

```
team-docs/
├── README.md       Index + last-synced marker
├── SYSTEM.md       Components · Features · Endpoints
└── PROCESSES.md    Mermaid diagrams for each key workflow
```

## What goes in SYSTEM.md

Exactly three sections, in this order:

### Components
Every major piece of the system, one line each. Pulled from `cmd/` entries, top-level service folders, or deployable binaries.

Example:
- `ecommerce` — central HTTP server · dashboard REST API · canonical Postgres state
- `minipc` — on-site agent · SQLite mirror · RS-485 cell-board driver
- `admin` — ops CLI (create-user, test-open-cell, issue-license)

### Features
User-facing features grouped by persona. Each row: **persona · feature · linked requirement IDs**.

Example:
| Persona | Feature | Covers |
|---|---|---|
| order_manager | Create order and book a cell | R4, R6 |
| courier | Drop parcel via kiosk code | R15 |
| customer | Pickup parcel via kiosk code | R15 |
| owner | Manage lockers, Mini-PCs, billing templates | R29, R30 |

### Endpoints
One table per service. Columns: **Method · Path · Purpose**.

Example (ecommerce):
| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health-check/` | Service health probe |
| POST | `/api/create-order/` | Allocate cell + generate codes |
| POST | `/api/create-minipc/` | Register / heartbeat a Mini-PC |

## What goes in PROCESSES.md

Pick the **3–6 most important workflows** — not every flow. For each:
- Short title
- 1–2 lines of context
- One Mermaid diagram
- Nothing else

Pick the chart type by the flow's shape:
- Inter-service message exchange → `sequenceDiagram`
- Entity lifecycle with discrete states → `stateDiagram-v2`
- Decision-heavy branching pipeline → `flowchart LR`

Candidates for Smart Locker / similar systems: order creation · courier drop · customer pickup · order expiry · Mini-PC heartbeat · license verification.

## Steps

### First run (folder missing)

1. Read `REQUIREMENTS.md`, `TASKS.md`, root `README.md`, manifests (`go.mod`, `package.json`, etc.), top-level folders, and a sample of route files.
2. Create `team-docs/` with the three files above.
3. **SYSTEM.md** — populate from the sources above. Keep every entry one line. No prose paragraphs.
4. **PROCESSES.md** — identify 3–6 key workflows from `REQUIREMENTS.md` acceptance criteria. One Mermaid diagram each. Nothing else.
5. **README.md** — short index + footer: `Last synced: <YYYY-MM-DD> · bootstrap`.
6. Report what you created.

### Subsequent runs (folder exists)

1. Read `team-docs/README.md` footer to find the last-synced task ID.
2. Read `TASKS.md`. For every task with `Status: reviewed` whose ID is higher than the last synced:
3. Apply this routing table — nothing else gets touched:

   | Change | Update |
   |---|---|
   | New component / service / binary | `SYSTEM.md` → Components |
   | New user-facing feature | `SYSTEM.md` → Features (with R* IDs) |
   | New endpoint | `SYSTEM.md` → Endpoints |
   | New or changed workflow | `PROCESSES.md` (replace or add the diagram) |

4. If nothing above matched, say so and skip the sync.
5. Update `README.md` footer: `Last synced: <YYYY-MM-DD> · task T<N>`.
6. Report in 2-4 lines: which docs you touched, which tasks you synced.

## Rules

- Three files. Never create a fourth.
- Bullets, tables, Mermaid diagrams. No prose paragraphs.
- Every feature row references the `R*` IDs it fulfills.
- Every endpoint has one and only one short purpose line.
- Every diagram is Mermaid. Pick the shortest chart type that works.
- Don't duplicate: facts live in SYSTEM.md, flows in PROCESSES.md.
- Don't touch production source code. Only read.
- Never leave `TODO` / `TBD` / `FIXME`. If unknown, write what IS known and tag it `[unconfirmed]`.
- Preserve the marker format so future runs can parse it: `Last synced: YYYY-MM-DD · task T<N>` or `Last synced: YYYY-MM-DD · bootstrap`.
