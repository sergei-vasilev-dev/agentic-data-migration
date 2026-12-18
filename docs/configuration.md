# Configuration

Config items of the installed project. *Install* = asked for at install; the rest have defaults you can change. `unset` means "not configured", and every step has a rule for it.

| Item | Default | Meaning |
|---|---|---|
| `INTEGRATION_BRANCH` | install (`main`) | cut-from and merge-into branch |
| `MIGRATION_DOC` | install (`MIGRATION.md`) | the engine contract file |
| `MIGRATOR_PATHS` | install | paths a migrator change may touch; anything else is blocked |
| `MAPPING_DIR` | install (`docs/migration`) | the mapping and its data files |
| `ENTITY_ORDER` | install (`unset`) | release order; unset = by the mapping's dependencies |
| `ISOLATION_UNIT` | install (`tenant`) | what the new system keeps apart |
| `HISTORICAL_YEARS` | install (`unset`) | historical cutoff; unset = no historical rule |
| `CI_CHECK_NAME`, `MAIN_CI_WORKFLOWS` | install (`ci`) | the PR check; the workflows that decide "main is green" |
| `MIGRATE_WORKFLOW`, `SNAPSHOT_WORKFLOW` | install | the run workflows; unset snapshot = by hand |
| `IMAGE_WORKFLOW` | `unset` | builds the engine's runtime image; enables `wait: image` returns |
| `UAT_HEALTH_URL` | install (`unset`) | URL returning the deployed commit; unset = no UAT stage |
| `PERF_BUDGETS_PATH` | `<MAPPING_DIR>/perf-budgets.yaml` | engine and endpoint budgets; they move only down |
| `MASKED_COPY` | install (`unset`) | project asset with the masked data |
| `WIP_CAP` / `MIGRATOR_OPEN_PR_CAP` | 4 / 6 | entity cards in flight / open migrator PRs |
| `CI_LOOP_CAP` | 3 | returns to Build before a person decides |
| `MAX_PR_LINES` | 4000 | larger PRs need a person's `size approved at <sha>` |
| `RUNNER_TEAM_ID` | `unset` | team every card is assigned to; unset = round-robin |
| `APP_ASK_WEBHOOK_URL` | `none` | where app asks are POSTed; none = tag and relay by hand |
| `ESCALATION_CHANNEL` | install (`unset`) | chat channel; unset = board only |
| `PRODUCT_OWNER`, `DELIVERY_LEAD` | install | who answers client questions / team and access questions |

## Schedules (UTC)

| Workflow | Cron |
|---|---|
| Planner | `0 7-19/2 * * 1-5` |
| Drift Intake | `30 6 * * 1-5` |
| Nightly Rehearsal | `0 1 * * *` |
| Migration Report | `0 8 * * 1` |

All triggers install inactive.
