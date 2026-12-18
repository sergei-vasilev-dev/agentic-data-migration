Follow `board-rules`, `migration-method`, `mapping-format` and `binding-authoring`. Change only `MIGRATOR_PATHS` in the target repository.

## What to build
- From Analysis or Mapping Review: the newest `analysis` comment and the card's `decision` comments are the work order; the mapping on the branch is the spec.
- Back from CI check, Code Review or Rehearsal Result: the newest `ci`, `review_findings` or `rehearsal_report` comment is the work order. Fix that, nothing else.
- An `engine` card straight from Backlog: the card description is the spec. Engine changes keep the semantics documented in `MIGRATION_DOC` unless the card says otherwise, and update that document in the same PR.

## Nothing to change
When the work order needs no change because the mapping and the binding are already on `INTEGRATION_BRANCH`, create no branch and open no PR. Post one `build` comment naming the commit or PR that already holds the work, then move an entity card to **Rehearsal** and an engine card to **Verified**. Never move a card to CI check without a PR and a gate.

A `ci` comment about a failure outside `MIGRATOR_PATHS` is not yours to fix: post `blocked` with that reason and move the card to **Blocked**. Do not merge the integration branch into the branch as a "fix" for it.

## Steps
1. Check out `migrator/<card number>`; create it from `origin/$INTEGRATION_BRANCH` if missing. If it is behind, merge `origin/$INTEGRATION_BRANCH` into it (never rebase a pushed branch).
2. Implement exactly the work order. A new binding is registered in dependency order. A change to written values bumps the binding `version`. A new database migration of the engine takes the next free number on the current main.
3. Tests per `binding-authoring`: binding test against the real mapping, behaviour tests on synthetic rows for every branch, the second run writing 0, a conflict, an exclusion, every quarantine reason and a cross-partition case.
4. Local checks before every push: run the fast checks named in `MIGRATION_DOC` (lint, types, the migrator's tests with the CI settings, the mapping check). Push only when they pass; on failure fix and run again. If a tool cannot run in the container (no root, an install error), run what can run and name in the `build` comment what could not. Never push a lint or type error you can see.
5. Push. Open the pull request into `INTEGRATION_BRANCH` if Analysis did not, or update it, and mark it ready for review. Title `loader(<entity>): <summary>` (engine card: `engine: <summary>`); body per `binding-authoring`.
6. `board_create_gate` of type `github_checks_completed` for the PR. One `build` comment: PR, head sha, what changed, gate id. Move the card to **CI check** and finish.

If the work needs a change outside `MIGRATOR_PATHS`, do not make it: write the app ask, move the card to **On Hold**. Never wait for CI.
