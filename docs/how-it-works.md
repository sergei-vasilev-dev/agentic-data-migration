# How it works

## The board

| Column | Automation | What leaves it |
|---|---|---|
| Backlog | none; the only place cards are created | the Planner, people |
| Analysis | **Analyze Entity** | → Build, Mapping Review, or On Hold (app ask) |
| Mapping Review | none (human) | a person, after recording the answer |
| Build | **Build Binding** | → CI check with a gate |
| CI check | **CI Check**, behind the gate | → Code Review, Build, Blocked, Human-gated |
| Code Review | **Review** | → Landing or Build |
| Landing | **Land** | → Rehearsal, or back |
| Snapshot / Snapshot Result | **Run Dispatch** / **Run Report** | → Rehearsal, or Blocked |
| Rehearsal / Rehearsal Result | **Run Dispatch** / **Run Report** | → Verified, Build, Analysis, Done (nightly) |
| Verified | none | Drift Intake, if the target model changes |
| UAT Dry-run / Review / Apply / Migrated | Dispatch / Report / Dispatch / Report | a person approves and samples |
| Done, On Hold, Blocked, Human-gated | none; the Planner triages Blocked and On Hold | |

Rules: **create in Backlog, fill in, then move**; every card has an assignee; agents never move a card out of a human column.

## Workflows

| Workflow | Fires on | Does |
|---|---|---|
| Planner | schedule | Releases entity cards under the work-in-flight and open-PR caps, critical path first, never two cards of one entity; triages Blocked and On Hold; re-triggers stuck cards |
| Analyze Entity | Analysis | Target model, evidence from legacy code and data, the mapping PR, one `analysis` comment |
| Build Binding | Build | The loader and its tests on synthetic rows, fast checks, PR ready, CI gate |
| CI Check | CI check | Routes conflict, red, unrelated failure (one rerun), inherited red main, never-started CI |
| Review | Code Review | Adversarial: mapping line by line, paths, no real data, every branch tested, idempotent |
| Land | Landing | Nine checks, then a merge commit |
| Run Dispatch | Rehearsal, Snapshot, UAT Dry-run, UAT Apply | Preconditions, dispatch the workflow, gate, move |
| Run Report | the four result columns | Download the artifact, judge by R1–R11, cards for quarantine and gaps, route |
| Drift Intake | schedule | Yesterday's target model changes → re-verify, unpark, or new cards |
| Nightly Rehearsal | schedule | Makes the night's from-scratch rehearsal card |
| Migration Report | schedule | The weekly readiness comment |
| Repo Bootstrap | manual | The PR that installs the repository contract |

## The comment protocol

One comment per session, tagged so the next stage finds it: `analysis`, `build`, `ci`, `review_findings` (first line `CLEAN at <sha>` or `BLOCKING at <sha>`; Land merges only a reviewed sha), `landed`, `dispatched`, `rehearsal_report`, `snapshot_report`, `uat_dry_run`, `uat_run`, `app_ask`, `blocked`, `decision` (agents write `assumption: …`), `readiness`.

## How a card is judged

A rehearsal card goes round twice: the first run **loads** it (`loaded at run <id>, waiting for a confirming run`), the second must write nothing and confirms it. Only then is it Verified. A run that wrote rows again on the same snapshot is not idempotent: RED, back to Build.

## UAT is two steps

Dry-run shows what would happen per partition and entity. A person moving the card to UAT Apply approves exactly that dry-run; the apply runs only for the same snapshot and commit, and anything changed since sends the card back to a fresh dry-run. Nothing starts production.

## Autonomy

Agents settle team questions on the most likely reading, record `assumption:` with the cost to reverse, and go on. Four things always go to a person: a legal, privacy or security ruling; an access grant or infrastructure change; an irreversible action; a stuck pipeline (the loop cap).
