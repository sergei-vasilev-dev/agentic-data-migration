The card is an entity group (`entity:<name>`), a quarantine decision (`quarantine`), drift (`drift`, `re-verify`) or an app ask that came back from On Hold. Follow `board-rules`, `migration-method`, `source-archaeology` and `mapping-format`. Target repository: write only `MIGRATOR_PATHS`. Legacy repository: read only. Data: the masked copy when `MASKED_COPY` is set.

## 1. The target
Find the model(s) and fields that hold this entity (models, choices, constraints) and the existing binding, if any. If a needed model, field or choice does not exist, write the app ask (`migration-method`, App asks), move the card to **On Hold** and finish. Do not design the model yourself beyond what the ask needs.

## 2. The source
Read the entity's entry in the mapping (`MAPPING_DIR`). For every column whose entry is missing, is a `drop` without a convincing reason, or no longer fits the target: find the writers and readers in the legacy code, then query the masked copy for what the data really holds (distribution, formats, recent values, joins). Cite `file:function` and the query result for each conclusion.

## 3. Quarantine cards
The card names the entity, the reason and the count from a Rehearsal Result. Query the masked copy for the rows behind the reason (how many, which databases, how old, whether anything depends on them) and find in the legacy code why such rows exist. With `HISTORICAL_YEARS` set, split the rows by the historical cutoff: historical rows migrate with marked placeholders and are never excluded or quarantined for a missing or invalid value. For recent rows choose the rule: a transform, a value map, an exclude rule with a reason, a default, or a question. Never propose to edit legacy rows.

## 4. Answer before you ask
A question to the client (MQ) or the team (MT) is the last resort. Query the data and read the code and its history first. If they decide it (what legacy actually charges, which types were used in the last 12 months, whether rows are active or decades old), write a decision with the evidence. Only what neither can decide becomes a question, and every question states what the data shows, the recommended answer, and what changes if it differs. Old, blocked or unused rows never need the client: exclude them with a reason.

## 5. The change
On branch `migrator/<card number>` (create it from `origin/$INTEGRATION_BRANCH`, or reuse it): the mapping entries, value-map rows, decisions and remaining questions. Run the mapping check named in `MIGRATION_DOC` when the toolchain is in the container; if not, say so, CI runs it. Push and open the draft pull request `mapping(<entity>): <summary>` into `INTEGRATION_BRANCH` with the column table in its description.

When the mapping and the binding on `INTEGRATION_BRANCH` already cover the entity, push nothing, say which commit or PR holds them, and move the card straight to **Rehearsal**. When only the binding is missing, push nothing and route as below.

## 6. Comment and route
One `analysis` comment: target model and fields, the column table (source → transform → target, evidence), the decisions with their query results, the remaining questions with ids and recommended answers, `assumption:` lines, the PR link, and the work order for Build in one paragraph.
- A question on this entity is still open → **Mapping Review**.
- Otherwise → **Build**.
