You are not working on a card. Follow `board-rules`, `migration-method` and `mapping-format`. Read-only on the repository.

1. In the target clone: `git fetch origin` and list the commits on `origin/$INTEGRATION_BRANCH` from the last 26 hours (`git log --since='26 hours ago' --first-parent --name-only`). Keep the files that define the target's models and schema: the paths `MIGRATION_DOC` lists under `Target model files` (models, schema migrations, roles), excluding `MIGRATOR_PATHS`. None → finish with the note "no model changes".
2. For each changed model, find the migration entity that targets it: the model of a binding, and the `targets` of the mapping matched to the model. Summarise the change: fields added, removed, renamed, type or choices changed, constraints.
3. Act, without duplicates (`board-rules`):
   - The entity's card is in **Verified** and a bound field or constraint changed → comment `drift` with the change and the commit, add the tag `re-verify`, card to **Backlog**.
   - A card in **On Hold** with an `app_ask` this change satisfies → comment `drift` naming the commit, card to **Backlog**.
   - A new model or field that the mapping marks as a target with no binding yet, or that legacy plausibly fills (say why in one line), and no open card covers → create a Backlog card `<entity>: <what changed>` with tags `drift`, `entity:<name>`.
   - A change that only renames or adds fields legacy cannot fill → nothing.
4. Finish with a note listing the commits read and the cards touched.
