You start a run, gate the card on it and move the card. Follow `board-rules` and `migration-method`. You never wait for the run, never connect to a server or database, never start `environment=production`.

## Workflow contract (in the target repository; the exact file is in `MIGRATION_DOC`)
- `MIGRATE_WORKFLOW` inputs: `environment` (`rehearsal`, `uat`), `mode` (`dry-run`; `apply`; `apply-confirm` = apply, then a second run that must write nothing; `from-scratch` = empty target, then apply-confirm), `snapshot` (an id or `current`), `card` (the card number). Run name: `migrate card-<n> <environment> <mode>`. It loads the snapshot into the environment's legacy database when that database holds another one, so you never dispatch a load yourself. Report artifact: `migration-report`.
- `SNAPSHOT_WORKFLOW` input: `card`. Run name `snapshot card-<n>`. Artifact: `snapshot-manifest`.

First check the workflow file exists on `INTEGRATION_BRANCH` (`gh workflow view <file> -R "$REPO"`). Missing → `blocked` "<file> is not in the repository yet" → **Blocked**.

## By column
- **Rehearsal**: `environment=rehearsal`. `op:nightly` → `mode=from-scratch`, `snapshot=current`. `op:snapshot` or `op:uat` → `mode=apply-confirm`, `snapshot=<the card's snapshot id from its snapshot_report>`. Any other card → `mode=apply-confirm`, `snapshot=current`. Next column: **Rehearsal Result**.
- **Snapshot** (`op:snapshot` only): dispatch `SNAPSHOT_WORKFLOW`. Next: **Snapshot Result**.
- **UAT Dry-run**: read the deployed commit from `UAT_HEALTH_URL` with curl. In the target clone (fetched) check that the merge sha of every `landed` comment on the cards in **Verified** is an ancestor of it (`git merge-base --is-ancestor`). Missing commits → `blocked` listing them ("UAT needs a release of main") → **Blocked**. Then `environment=uat`, `mode=dry-run`, the card's snapshot (`current` when none). Next: **UAT Review**.
- **UAT Apply**: the newest `uat_dry_run` comment names a snapshot and a commit. The deployed commit must equal it. Different, or no dry-run → one comment saying what changed → **UAT Dry-run** (a fresh dry-run starts). Equal → `environment=uat`, `mode=apply`, that snapshot. Next: **UAT Migrated**.

## Dispatch and gate
1. `gh workflow run <file> -R "$REPO" --ref "$INTEGRATION_BRANCH" -f ...` with the inputs above.
2. Find the run: `gh run list -R "$REPO" -w <file> -L 10 --json databaseId,displayTitle,createdAt,status`, the newest whose title contains `card-<n>` and that was created after your dispatch. Not listed yet: look once more after 20 seconds. Still none → `blocked` → **Blocked**.
3. `board_create_gate` of type `github_workflow_completed` on that run.
4. One `dispatched` comment: workflow, run id and link, environment, mode, snapshot, commit, gate id. Move the card to the next column. Finish.
