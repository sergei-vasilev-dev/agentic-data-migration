# Agentic Data Migration

**A continuous legacy-to-new data migration, run as a board on [Aixle Flow](https://flow.aixle.com). Agents analyse, map, build and rehearse; reconciliation rules decide clean or red; people decide only questions, UAT and cutover.**

You do not write one migration script and pray at cutover. You run the migration every night, from the first week, against a masked copy of the real data. Each entity moves through the board on its own: evidence-based mapping, a tested loader, a merge on green, a rehearsal, an audit. Cutover is the last rehearsal, pointed at production by a person.

Install it from the Flow catalog as **`sergei-vasilev-dev/agentic-data-migration`**, then follow [Preparing](docs/preparing.md) and [SETUP](catalog/SETUP.md).

```mermaid
flowchart LR
    B[Backlog] -->|Planner| A[Analysis] --> BU[Build] --> CI[CI] --> CR[Review] --> L[Land]
    A -.->|question| MR([Mapping Review])
    A -.->|missing model| H([On Hold: app ask])
    L --> R[Rehearsal] --> RR[Rehearsal Result]
    RR -->|RED| BU
    RR -->|CLEAN x2| V[Verified] --> U[UAT dry-run, review, apply]
    D{{target changed}} -.->|Drift Intake| B
```

## What is different

- **Continuous.** A from-scratch rehearsal every night; the second run of each must write nothing. Surprises arrive in days, not at cutover.
- **Evidence, not guesses.** Analysis cites legacy `file:function` and a query on the masked data for every mapping line. A question to the client is the last resort, with the data, a recommended answer and what changes if it differs.
- **Audited by rule.** Eleven reconciliation rules (counts, idempotency, quarantine, volume, money to the cent, speed, the application's speed on the migrated data). A run is CLEAN or RED by rule.
- **No real data in agent hands.** A masked copy for analysis, synthetic fixtures for tests, a review that blocks any real value anywhere.
- **Follows a moving target.** Drift Intake watches the new application's models; a Verified entity whose model changes goes back for re-verification.
- **No polling, one comment per session.** Gates, not waiting workers.
- **Your engine, your stack.** The template ships the method and a contract (`MIGRATION.md`), not an engine. Repo Bootstrap reads your repository and says what is missing.
- **Measured.** Built from a migration of twenty legacy databases; every rule has an incident behind it ([field notes](docs/field-notes.md)).

## Documentation

| Read | When |
|---|---|
| [Concepts](docs/concepts.md) | first: eleven ideas, five minutes |
| [Preparing](docs/preparing.md) | before installing: what to have, what to decide, the first week |
| [Engine contract](docs/engine-contract.md) | what your engine, workflows and reports must look like |
| [How it works](docs/how-it-works.md) | columns, workflows, comment tags |
| [Configuration](docs/configuration.md) | every config item |
| [Field notes](docs/field-notes.md) | the incidents behind the rules |

## What your repository gets

Run **Repo Bootstrap** once. It opens one PR with `MIGRATION.md` (the engine contract, filled in from your code), skeletons of the `migrate` and `snapshot` workflows, a reference mapping and performance budgets. Kit files: [`repo-kit/`](repo-kit).

## Repository layout

```
template/manifest.yaml   board, agents, tools, workflows, triggers, config items
template/prompts/        one markdown file per step
template/skills/         the method: board rules, migration method, mapping, bindings, reconciliation, archaeology, playbook
repo-kit/                files Repo Bootstrap installs in your repository
catalog/                 README and SETUP shown in the Flow catalog
build.py                 renders dist/ for the catalog and checks every reference
```

## Contributing

Edit the markdown, not the generated YAML. `uv run build.py` renders `dist/`; run the catalog's `bin/validate` before a PR to [AixleHQ/flow-templates](https://github.com/AixleHQ/flow-templates), and raise `version` for each published change. A new rule needs an incident.

[Apache-2.0](LICENSE)
