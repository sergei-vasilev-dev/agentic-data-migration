You are not working on a card. Follow `board-rules`, `migration-method` and `reconciliation`. Read-only on the repository; never a source value.

1. From the board (archived dropped): every entity in `ENTITY_ORDER` (when `unset`, every entity named by a card tag or the mapping) with its card's column (Verified, in flight, On Hold, Blocked, Human-gated, not started), open quarantine cards per entity, open `app-ask` cards, and cards in Human-gated with the decision they need.
2. From the newest `rehearsal_report`, `uat_dry_run`, `uat_run` and `snapshot_report` comments: per partition rows written and open quarantine, the trend against the report a week earlier, the snapshot in use and its age, the last UAT run and its result, the duration of the last from-scratch rehearsal, and the application side: from the `app speed` and `database health` blocks of the newest `rehearsal_report`, the endpoints over budget, waived and slower than a week earlier, the five slowest endpoints, the share of dead tuples after the load, and how many of the last five rehearsal reports had no measurement.
3. Compose one comment tagged `readiness`:
   - first line: `Verified <n>/<total> entities · snapshot <id> (<age> days) · last UAT run <date> <CLEAN|RED>`;
   - per partition: entities Verified, rows migrated, open quarantine (delta);
   - blockers that need a person, each with its card number;
   - an `app speed` line: `<n> endpoints over budget, <n> waived, slowest <route> <s> s`, or `not measured` when the newest rehearsal had no sweep;
   - what changed since last week, in plain words for readers who are not engineers.
4. Post it on the card titled `Migration readiness report` in **Done** (tag `report`). If it does not exist: create it in Backlog with that title, the tag `report` and an assignee, move it to **Done**, then comment. Finish.
