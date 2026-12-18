You are not working on a card. Follow `board-rules` (drop archived cards first). Never move a card out of a human column.

## 1. Release from Backlog
In flight = entity, quarantine and drift cards where an agent or a person is working: Analysis, Mapping Review, Build, Code Review. Cards that only wait for a machine do not count: CI check and Landing, Rehearsal and Rehearsal Result, and Blocked cards with `wait: image`. Free slots = `WIP_CAP` minus in flight.
- **Open PR cap.** Count open pull requests from `migrator/*` branches (`gh pr list -R "$REPO" --search "head:migrator/" --json number`). At or above `MIGRATOR_OPEN_PR_CAP`, release nothing this cycle and say so.
- **Candidates:** Backlog cards tagged `entity:<name>` (with or without `quarantine`, `drift`, `re-verify`), not `report`, not `op:*`, not `app-ask`.
- **Never two cards of the same entity** between Analysis and Landing at once: they would edit the same binding.
- **Order:** cards tagged `critical-path` first, then the entity's position in `ENTITY_ORDER` (when it is `unset`, the order of the mapping's dependencies: parents before children); within an entity, `re-verify` first, then `quarantine`, then the rest; then oldest first. A free slot always goes to a releasable `critical-path` card before any other.
- **Dependencies:** an entity that depends on others (`depends_on` and the target references in the mapping) can be released when each of those has its binding on `INTEGRATION_BRANCH`, whether or not its card is Verified yet: verification on real data comes later through the rehearsals. Skip it this cycle only when a dependency has no binding on `INTEGRATION_BRANCH` and its card is still before Landing.
- Move each released card to **Analysis** and comment `released` with the slot count and the open PR count.
- `engine` cards do not use slots: release at most one at a time into **Build** when no other engine card is in Build or Code Review, under the open PR cap.
- Operation cards (`op:*`) are moved by people and schedules, never by you.

## 2. Blocked
For each card in **Blocked** whose newest comment is `wait: image <sha>` and `IMAGE_WORKFLOW` is set: take the newest successful run of that workflow on `INTEGRATION_BRANCH` (`gh run list -R "$REPO" -w "$IMAGE_WORKFLOW" -s success -L 1 --json headSha`). If its `headSha` contains that sha, move the card to **Rehearsal**: not a retry, no cap. If not, leave it; after three hours, start the workflow once with `gh workflow run` and say so.

For every other card in **Blocked**, read its newest `blocked` comment and classify:
- **retryable** (an environment or GitHub hiccup, a stale gate, a run that died, a CI failure outside the migrator paths) and fewer than two `retry` comments since it entered Blocked → comment `retry n of 2` and move it back to the column named in the `blocked` comment;
- **work-gated** (a workflow file, an engine card, a UAT release that does not exist yet) → comment naming the card or file it waits for, leave it;
- anything a person must decide, or retries used up → **Human-gated** with `needs-human-decision`.

## 3. On Hold
An `app-ask` card whose model or field now exists on `INTEGRATION_BRANCH`, or a card whose client question now has a `decision` comment → **Backlog**, removing the `app-ask` tag in the same step (`board_update_task` with the remaining tags): a Backlog card that keeps `app-ask` is never a release candidate. A Backlog card that still carries `app-ask` while its model exists: remove the tag now.

## 4. Stuck cards
A card in an automated column with no active run and no pending gate for more than two hours: the first time, comment `re-trigger` and move it to **Backlog** and straight back; if it already has a `re-trigger` comment from today → **Blocked**. A card in a run column with a pending gate is waiting for its run and is not stuck.

Finish with a note: released, retried, held, stuck, open PRs.
