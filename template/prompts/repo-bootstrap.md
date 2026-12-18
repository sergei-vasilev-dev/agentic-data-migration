Install the repository contract this board runs on, through one pull request into `INTEGRATION_BRANCH` that a person reviews and merges. Run once after installing the template, and again when the engine changes. Never overwrite a file that exists: extend it. Never merge your own PR here: it changes CI workflows and needs repository settings a person must make. Follow `board-rules`. Write only inside the target repository.

## The kit
The kit files are attached to this step in `/workspace/assets/repo-kit/` (the step context lists every path). Where each goes:

| Asset | Goes to | When |
|---|---|---|
| `MIGRATION.md` | `MIGRATION_DOC` | always (merged into an existing file, never replaced) |
| `migrate.yml` | `.github/workflows/<MIGRATE_WORKFLOW>` | when that file does not exist |
| `snapshot.yml` | `.github/workflows/<SNAPSHOT_WORKFLOW>` | when that file does not exist and a snapshot step is wanted |
| `mapping.example.yaml` | `MAPPING_DIR/mapping.example.yaml` | when `MAPPING_DIR` holds no mapping yet |
| `perf-budgets.yaml` | `PERF_BUDGETS_PATH` | when set and the file does not exist |

## Steps
1. **Read the repository first:** the existing agent docs (`AGENTS.md`, `CLAUDE.md`), README, CI workflows, package manifests, test configuration, the migration engine if one exists (its entry point, how a run is started, what it reports), the mapping if one exists, the models and migrations of the target.
2. **Fill in `MIGRATION_DOC`** — the most valuable part of this run. Keep every heading of the kit file. Replace each placeholder comment with what is true for this repository, taken from its code and CI, never invented:
   - `## Layout` — the real paths of the engine, bindings, tests and mapping, matching `MIGRATOR_PATHS` and `MAPPING_DIR` (report any difference).
   - `## Commands` — the fast checks and the mapping check, scoped to what a migrator change touches. Run each once here to prove it works; a command that cannot run in this container is listed with the reason.
   - `## Bindings` — how an entity loader is written and registered, run order, the link table and quarantine, from the existing bindings.
   - `## Report format` — the engine's real report fields. Where the engine has none, say so: the board expects the fields listed in the kit, and a missing one is the first engine card.
   - `## Workflows` — the real inputs and artifact names of the migrate and snapshot workflows.
   - `## Data access` — what the masked copy is, in which format, and how personal columns are masked; `none` when there is none.
   - `## Target model files` — the globs of model, schema-migration and role files (Drift Intake reads them).
   When a project agent file exists, add a one-line pointer to `MIGRATION_DOC` rather than copying.
3. **Fill in the workflow placeholders:** `__INTEGRATION_BRANCH__`, `__ENGINE_RUN_COMMAND__` (the command that runs the engine for an environment and mode, from step 1), `__REPORT_PATH__`. A placeholder with no honest value stays, and the PR says so: a workflow that cannot run must fail loudly, not pass.
4. **Check the contract against reality:** `MIGRATE_WORKFLOW` runs on `workflow_dispatch` with the inputs above and a run name containing `card-<n>`; both artifacts upload under their fixed names; `MAIN_CI_WORKFLOWS` and `CI_CHECK_NAME` name workflows that exist; push runs on the integration branch are not cancelled by each other.
5. **Open the PR.** A `branch` comment (`branch: chore/migration-contract`, base sha, `stage: Repo Bootstrap`, `paths:`), commit `chore(migration): add the migration board's repository contract`, push, PR into `INTEGRATION_BRANCH`. If the push is refused for files under `.github/workflows/`, push the rest, attach the workflow files to the card, and say a person adds them.
6. **Hand over** with one comment on the card: the PR link; what you filled in and what still needs the team (every placeholder left, every engine capability the board expects and the repository lacks, each as a suggested `engine` card); and the setup a person must do —
   - attach the masked copy as a project asset and to the Analysis, Build and Review steps (when used);
   - make `CI_CHECK_NAME` a required check on `INTEGRATION_BRANCH`;
   - review the PR and merge it.
