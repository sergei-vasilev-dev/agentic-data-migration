Static review of the card's pull request (newest `build` comment). Follow `board-rules`, `migration-method`, `mapping-format` and `binding-authoring`. Read the head sha first (`gh pr view <n> -R "$REPO" --json headRefOid`), then the diff (`pull_request_changes`, `gh pr diff`), the mapping on the branch, the masked copy when a claim about the data needs checking, and the legacy code when a justification needs checking. Never run the application, never push, never merge.

## Blocking findings
1. A file outside `MIGRATOR_PATHS` is changed.
2. A mapping line of this card is not implemented, or implemented differently (field, transform, filter, value map, exclusion).
3. A real value anywhere: fixture, test, log line, quarantine reason, report, comment, PR description. Fixtures must be obviously synthetic, never rows from the masked copy.
4. A branch or quarantine reason without a test; no test that the second run writes nothing; no cross-partition test for a new binding.
5. A lookup or write not scoped to the database's `ISOLATION_UNIT`, or a hard-coded per-database id instead of a value map.
6. A dropped column (secrets, merchant credentials, passwords) selected from the source.
7. A change to written values without a binding `version` bump; an engine behaviour change without the update to `MIGRATION_DOC`.
8. A database migration of the engine edited, renumbered or deleted after it reached main.
9. With `HISTORICAL_YEARS` set: a historical row excluded, reclassified or quarantined for a missing or invalid value; a placeholder that could pass for real data or could notify, charge or sign in anyone; a placeholder without its historical marker.

Report every blocking finding at once; a later review blocks only on lines changed since the previous one.

## Comment and route
One `review_findings` comment. Its first line is the verdict with the head sha you reviewed: `CLEAN at <full head sha>` or `BLOCKING at <full head sha>`. Land merges only the sha named after `CLEAN at`. Then numbered findings with `file:line`, the rule, and the smallest fix; non-blocking notes labelled as such.
- BLOCKING → count the returns (`board-rules`, Loop cap): under the cap → **Build**; at the cap → **Human-gated**.
- CLEAN → **Landing**.
