# Preparing

What to have ready before you install, and what to do in the first week. The board is only as good as the ground under it: most of what goes wrong on a migration board goes wrong here.

## Before installing

| You need | Why | If you do not have it yet |
|---|---|---|
| **A target repository with CI** | Migrator branches and PRs live there; its CI gates every card | The first card is the CI. Without checks, the gate never resolves |
| **A legacy repository** (read only) | Analysis finds where each value is written and read | Optional; agents then work from the data alone, and ask more |
| **A masked copy of the legacy data** | Agents analyse real shapes without seeing personal data. Equal values stay equal, shapes are kept | Build the masking in week one. Never give an agent a connection to the real data |
| **A snapshot procedure** | Every run needs a named, checksummed copy | A hand-run script is fine to start; the Snapshot column automates it later |
| **A rehearsal environment** | A disposable target, apart from everything anyone browses | Build it before the first binding, not after the seventeenth |
| **A migration engine, or a decision to build one** | Bindings need something to plug into | Seed it with `engine` cards; Repo Bootstrap lists exactly what is missing |
| **Agent seats** | Every run bills to the card's assignee or a team member | A project team gives quota fail-over |

## Decide in week one

Write each down as a `decision` comment, with an owner:

1. **Scope.** Which databases are live? Confirm against the client's public product, not database names.
2. **Historical cutoff.** Do old rows migrate with placeholders? How old is "old"? (`HISTORICAL_YEARS`)
3. **Migrate everything, or exclusions?** The default that avoids most client questions is: migrate everything, mark gaps.
4. **The isolation unit.** What the new system keeps apart: tenant, organisation, site. Merge people only inside one.
5. **The critical path.** The chain that decides the finish date (for example person → enrolment → money). Tag it `critical-path`.
6. **Budgets.** The first-load budget (hours are fine) and the cutover-delta budget (frozen legacy, minutes). Put them in `perf-budgets.yaml`.
7. **Who answers what.** `PRODUCT_OWNER` for client facts, `DELIVERY_LEAD` for access and credentials.

## First week

1. Install the template, attach the repositories, run **Repo Bootstrap**. It reads your engine, CI and models, opens a PR with `MIGRATION.md` filled in, and lists every capability the board expects and your repo lacks, each as a suggested `engine` card. Review that PR carefully: it is how every agent learns your engine.
2. Fix CI for migrator-only PRs: reduced, path-scoped checks, and push runs on the integration branch that never cancel each other.
3. Wire the **migrate** and **snapshot** workflows (skeletons are in the PR). Prove each by hand once.
4. Attach the masked copy to Analysis, Build and Review.
5. Throwaway test: drop a hand-made card into Analysis, then Build, one column at a time, and read the comment each leaves. Fix the prompt or the contract, not the card.
6. One pass over **every entity** listing values the target has no home for, and file every app ask now. Money first.
7. Turn the column triggers on, then the Planner, Drift Intake, Migration Report, and last the Nightly Rehearsal (only once the engine writes in bulk and the rehearsal environment exists).

## Watch in the first weeks

- Cost per column from Flow's session metrics. A column whose cost doubles is a prompt problem.
- Two automated columns can loop: a step that cannot run and sends its card back gets re-triaged forever. Blocked cards go to On Hold or Blocked, never to an automated column.
- Cards sitting in Mapping Review, UAT Review and Human-gated are a person's to-do. Review those columns daily.

Next: [the engine contract](engine-contract.md).
