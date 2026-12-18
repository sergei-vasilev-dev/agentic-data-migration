# Field notes

The board comes from a continuous migration of twenty legacy databases (7 GB, 1,300 tables, no foreign keys) into a new multi-tenant application. Each rule below is in the template because its absence cost something.

## Process

- **Two automated columns can loop.** A step that could not run sent its card back to an automated column, where it was re-triaged two seconds later, forever, one session per hop: five sessions and about $5 on the first smoke run. → Blocked cards go to On Hold or Blocked, never to an automated column.
- **Every automated column needs its trigger, tested.** One column had none for days, and a night of cards waited. → A throwaway card proves each trigger before real cards arrive.
- **Prompts must quote the real workflow contract.** A dispatch step described inputs the workflow never had. → The prompt changes in the same PR as the workflow.
- **Waits are not failures.** Cards waiting for an image went through retry caps. → `wait: image <sha>`, no cap, returned by the Planner.
- **Review rounds.** Two cards hit the loop cap with one new finding per review. → Report every blocking finding at once.
- **Push runs cancelled each other.** Merges every 20 minutes cancelled every 22-minute run, so main had no verdict for hours and landing stopped. → `cancel-in-progress` only for pull requests.
- **Lost push events.** GitHub sometimes creates no check suite for a push. → After 10 minutes with no checks, one empty commit.
- **Agents and personal data.** An agent with a database connection can read real people, and the platform redacts secrets in logs, not query results. → Agents get a masked copy; real data only on the rehearsal runner.

## Data

- **Lookup ids differ per database.** The same id meant a donation in one database and a chargeback fee in another. → Map by (domain, database, value).
- **Email is not an identity.** 18% of one tenant's students had none, 31,000 shared one with another student, and one site's data had been cloned from another's. → Merge only inside a partition.
- **Cached columns are wrong.** About a third of cached balances disagreed with the rows. → Recompute and report the differences.
- **Secrets live in data.** Gateway logins and keys in every location row, plain-text passwords. → Drop, never log, rotate at cutover.
- **A dump's date is a claim.** The host called "staging" was a copy of live made six days before the dump. → The manifest records host, data-as-of time and server time zone.
- **A target that computes prices live stores no charges.** It surfaced only when the money card started. → One pass for target-model gaps in week one, money first.

## Speed

- **538,000 rows took 59 minutes**, 55 of them for one entity, and half of that was one missing index on the target table.
- **A savepoint per unchanged row** capped every no-op run near 600 rows/s; four million rows took about two hours. In the cloud one statement costs about half a millisecond, so a statement per row is a ceiling.
- **The application is part of the speed.** On the first migrated tenant a report took 17 s and 36 MB, a transaction list 15 s, a class list 3.5 s and 9 MB. None failed a test with fifty rows. → Every rehearsal ends with a sweep of the application's endpoints against budgets.
- **Build the rehearsal infrastructure first.** It arrived after 17 bindings, which left a backlog of unverified cards and late surprises. → Day one, before the first binding.
