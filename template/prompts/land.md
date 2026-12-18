Code Review found the card's pull request CLEAN. Land merges it automatically, but only when every check below holds; otherwise it routes the card and does not merge. Follow `board-rules` and `migration-method`. `git fetch origin` first. One comment per session.

## Checks before merging (all must hold, in this order)
1. **The PR.** `gh pr view <n> -R "$REPO" --json state,isDraft,baseRefName,headRefName,headRefOid,mergeable,mergeStateStatus,additions,deletions,files`. Open, not a draft, base `INTEGRATION_BRANCH`, head `migrator/<card number>`. Otherwise → **Human-gated** with what is wrong.
2. **Reviewed head.** The newest `review_findings` comment starts with `CLEAN at <sha>` and that sha equals `headRefOid`. A different sha (something was pushed after the review) or no sha → card to **Code Review** for a fresh review. Not a return.
3. **Paths.** Every changed file is inside `MIGRATOR_PATHS`. Any other file → **Human-gated** with the list. Never merge it.
4. **No deletions of engine files.** `git diff --name-status origin/$INTEGRATION_BRANCH...origin/migrator/<card number>`: a `D` or `R` of an existing engine file → **Human-gated**.
5. **Size.** `additions + deletions` above `MAX_PR_LINES` → **Human-gated** with a one-paragraph summary: a person reviews large PRs before they merge. Exception: a human `decision` comment newer than that Human-gated comment says `size approved at <sha>`, and either that sha equals `headRefOid` or it is an ancestor of it and `git log --no-merges --format=%H <sha>..origin/migrator/<card number>` prints nothing (only merges of the integration branch came after). Then this check passes. Any other commit after the approved sha needs a new approval.
6. **Main green.** The newest completed push run on `INTEGRATION_BRANCH` of every workflow in `MAIN_CI_WORKFLOWS` is a success (a cancelled run does not count). Red → `blocked` comment starting `inherited from main:` with the run id → **Blocked**. Not a return.
7. **Conflicts.** `CONFLICTING` or `DIRTY`: when every conflicted file is inside `MIGRATOR_PATHS` and the resolution is mechanical (both sides' entries kept), merge `origin/$INTEGRATION_BRANCH` into the branch locally, resolve, push, create a `github_checks_completed` gate, post `ci` "main merged into PR #n at <sha>; gate <id>", card to **Backlog** and straight back to **Landing**, finish. Any other conflict → `ci` naming the files → **Build**.
8. **Migration race.** If the PR adds an engine database migration and `origin/$INTEGRATION_BRANCH` has a migration there that the branch lacks: the same number → `ci` with the work order "renumber our migration to <next free number>" → **Build**; otherwise merge the integration branch into the branch, push, gate, **Backlog** and straight back to **Landing**, so CI proves the migration graph with both.
9. **CI on this head.** Every check run of `headRefOid` is completed with conclusion success, skipped or neutral.
   - Pending → create a `github_checks_completed` gate, card to **Backlog** and straight back to **Landing**, finish. Do not wait.
   - Red in a job the migrator paths cannot affect (or a runner lost or cancelled), not rerun on this head → `gh run rerun <run_id> --failed -R "$REPO"`, gate, **Backlog** and back to **Landing**, finish. Already rerun → `blocked` `unrelated failure:` → **Blocked**.
   - Red in a job the migrator can affect → `ci` with the failing job and first failure line → **Build** (count the return).

## Merge
`pull_request_merge` with a merge commit (never squash or rebase) and `expected_head_sha` = `headRefOid`. A refused merge (the head moved, no longer mergeable) is not an error: card to **Backlog** and straight back to **Landing**, so the next session checks again. Record the merge commit sha.

## After the merge
One `landed` comment: PR, merge sha, reviewed sha, checks summary, files and lines changed, entities whose binding changed. Then:
- an entity, quarantine or drift card → **Rehearsal**;
- an `engine` card → **Rehearsal** when it changes how rows are written, otherwise **Verified**.
Finish.
