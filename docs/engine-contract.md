# The engine contract

The template ships the board, the agents and the method. **It does not ship an engine**: the code that reads the legacy data and writes the new system is yours, in your stack. The board talks to it through one file, `MIGRATION.md`, and two workflows. Repo Bootstrap creates all three from your repository; this page says what they must contain.

## What the board expects from an engine

| Capability | Used by | Without it |
|---|---|---|
| A **mapping** with the rules of the `mapping-format` skill, and a **check** that enforces them in CI | Analysis, Build, CI | Mapping drifts from code unnoticed |
| **Bindings**: one loader per entity, registered in dependency order | Build, Review | Nothing to build into |
| A **link row** per written row (source database, table, key, hash, binding version) | idempotency, conflicts | Reruns rewrite everything |
| A **quarantine** store with column-and-rule reasons | Run Report | Bad rows disappear or stop the run |
| **Conflict handling**: a target field the application edited keeps its value | Review, Run Report | Reruns overwrite the new system's edits |
| A **run report** (JSON, below) | Run Report | The auditor has nothing to judge |
| Optionally: an **application sweep** and a **database health** step after the load | R10, R11 | Reports say "not measured" |

A missing capability is not a blocker for installing: it becomes the first `engine` cards.

## `MIGRATION.md`

At the target repository root. Agents find sections by heading: **Layout**, **Commands** (setup, fast checks, local rehearsal), **Mapping**, **Bindings**, **Data access**, **Environments**, **Workflows**, **Report format**, **Target model files**, **Never**. The kit file is in [`repo-kit/MIGRATION.md`](../repo-kit/MIGRATION.md).

## The migrate workflow

`workflow_dispatch` with inputs `environment` (`rehearsal` | `uat`), `mode`, `snapshot`, `card`. The run name contains `card-<n>`, which is how the board finds its run. It never accepts `production`.

| Mode | Does |
|---|---|
| `dry-run` | computes what would be created, updated, conflicted, quarantined; writes nothing |
| `apply` | writes |
| `apply-confirm` | apply, then a second run that must write nothing (the idempotency proof) |
| `from-scratch` | empties the target, then apply-confirm (the nightly) |

It uploads the artifact **`migration-report`**.

## The snapshot workflow

Input `card`. Takes a consistent copy with **fixed dump options**, stores it, uploads **`snapshot-manifest`**: `snapshot_id`, `taken_at`, `source_host`, `server_time_zone`, `sha256`, and the row count per table. Record the host and the data-as-of time: a host labelled "staging" has been an old copy of live before.

## The run report

```json
{
  "run_id": "...", "environment": "rehearsal", "mode": "apply-confirm",
  "snapshot_id": "...", "code_sha": "...", "status": "succeeded",
  "entities": [{"database": "...", "partition": "...", "entity": "...",
                "rows_read": 0, "rows_written": 0, "rows_skipped": 0, "rows_failed": 0,
                "rows_conflicted": 0, "quarantine_open": 0, "seconds": 0.0}],
  "quarantine": [{"entity": "...", "reason": "<column and rule, never a value>", "count": 0}],
  "app_sweep_summary": {}, "database_health": {}
}
```

`read = written + skipped + failed` per entity is rule R1. **No legacy value ever appears in a report.**

## CI

A required check on migrator PRs; reduced, path-scoped checks for migrator-only changes; push runs on the integration branch that are never cancelled by each other (`cancel-in-progress` only for pull requests); secret scanning that reads history, so fixtures use obviously synthetic values from the first commit.
