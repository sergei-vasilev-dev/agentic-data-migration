The gate on the run has resolved. Follow `board-rules`, `migration-method` and `reconciliation`. Never print a source value.

## Read the run
1. The newest `dispatched` comment gives the workflow and run id. `gh run view <id> -R "$REPO" --json status,conclusion,displayTitle,headSha`.
2. Download the artifact into `/workspace/outputs/run-<id>/`: `migration-report` for a migration run, `snapshot-manifest` for a snapshot. A missing or expired artifact, or a run that failed before writing a report → `blocked` with the run id and the first error line of the failed job → **Blocked**.
3. Find the previous comparable report: the newest `rehearsal_report`, `snapshot_report`, `uat_dry_run` or `uat_run` for the same environment and mode on this card or on the newest card of the same kind, and its artifact if still there.
4. Judge with the reconciliation rules. Attach the JSON to the card with `board_attach_asset`. A migration report may carry `app_sweep`, `app_sweep_summary` and `database_health`: they are judged by R10 and R11 and are part of every `rehearsal_report`.

## Route by column
- **Rehearsal Result** (`rehearsal_report`):
  1. **Image check.** The report's `code_sha` must contain the card's merge sha from the `dispatched` comment (`git merge-base --is-ancestor`); an `op:nightly` card skips this. Missing → the image changed after the dispatch: one comment → **Rehearsal**. Not a return.
  2. **Rows of this card.** The report entries whose `entity` is one of the card's `entity:<name>` tags. A card with no entity tag (`engine`, `op:*`) uses the whole run.
  3. **Quarantine.** For each new quarantine group (entity, reason) with no open card, create one Backlog card (tags `quarantine`, `entity:<name>`; description: entity, reason, count per database, run id, snapshot). After that R4 holds.
  4. **Judge** those rows with R1 to R9. Then judge the whole run with **R10** and **R11** from `app_sweep_summary` and `database_health`, whatever the card's entity: they describe the database, not one entity. A report without the sections is not RED; say `app speed: not measured` and `database health: not measured` in the first block. For an endpoint over budget with no waiver and no ask, create the `app_ask` as `reconciliation` says. R10 and R11 never send an entity or engine card to Build or Analysis.
  5. **Route** an entity, quarantine or drift card:
     - **RED caused by code** (R1, R3, an exception, R9 speed) → **Build**; count the return.
     - **RED caused by mapping or data** (R5, R6) → **Analysis**.
     - **CLEAN, and the rows wrote something** (`rows_written` > 0): this run loaded the card. Post `rehearsal_report` with `loaded at run <id>, waiting for a confirming run` → **Rehearsal**. The next run is the confirmation.
     - **CLEAN, wrote 0 rows, and an earlier `rehearsal_report` on this card says `loaded`** on the same snapshot → **Verified**.
     - **CLEAN, wrote 0 rows, no earlier `loaded` report**, rows read above 0 and nothing failed: an earlier run loaded the binding → **Verified**; say so.
     - **Wrote rows again** after a `loaded` report on the same snapshot and binding version: not idempotent → RED R1 → **Build**.
  6. **An `engine` card:** CLEAN on the whole run → **Verified** after one run; RED → **Build**.
  7. **`op:nightly`:** post the report, create cards for what is RED, card to **Done**.
  8. **`op:snapshot`, `op:uat`:** CLEAN (R1 to R9) and R10, R11 within budget or waived → **UAT Dry-run**; RED on R1 to R9 → **Blocked**; RED only on R10 or R11 → `blocked` as work-gated on the app asks (name them) → **Blocked**, so a UAT dry-run never starts on an application that cannot serve the data. `app speed: not measured` does not block, but is written in the first line.
- **Snapshot Result** (`snapshot_report`): apply the snapshot rules; one Backlog card per gap (tag `drift`). Name the snapshot id in the first line. Clean → **Rehearsal**. Counts that do not match, or a load failure → **Blocked**.
- **UAT Review** (`uat_dry_run`): post the dry-run diff per partition and entity (to create, to update, conflicts, to quarantine) with the snapshot id and the commit in the first line. Leave the card here for a person. A refused or failed dry-run → **Blocked**.
- **UAT Migrated** (`uat_run`): post the statistics and R8 against the approved `uat_dry_run`. CLEAN → leave the card for a person to sample-check UAT. RED → **Blocked**.

The `rehearsal_report` comment always has an `app speed` block (ten slowest endpoints with seconds, KB and queries; counts over budget, waived and slower than the previous run; waivers whose fixing card is done) and a `database health` block (tables analyzed, dead-tuple share, seconds, the five largest tables), after the lines `reconciliation` asks for.

One comment per session, then finish.
