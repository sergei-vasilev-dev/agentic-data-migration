# Concepts

Eleven ideas carry the whole board. Learn these and every column makes sense.

```mermaid
flowchart LR
    B[Backlog] -->|Planner| A[Analysis]
    A -->|open question| MR([Mapping Review<br/>human]) --> BU
    A --> BU[Build]
    BU --> CI[CI check] --> CR[Code Review] --> L[Landing]
    CI -.->|red| BU
    CR -.->|blocking| BU
    L --> R[Rehearsal] --> RR[Rehearsal Result]
    RR -->|RED by code| BU
    RR -->|RED by data| A
    RR -->|CLEAN, confirmed| V[Verified]
    V --> U[UAT: dry-run, review, apply]
    A -.->|missing model| H([On Hold:<br/>app ask])
    D{{Target model changed}} -.->|Drift Intake| B
```

**Entity.** The unit of work: one kind of record (people, classes, payments). One card per entity group; one entity in flight at a time, because two cards would edit the same loader.

**Mapping.** The contract between legacy and target: every legacy column goes somewhere or is dropped with a reason, every coded value maps by (database, value), every entity has a status. It is edited by pull request only. Analysis proposes it from evidence: the legacy code (why a value is what it is), the masked data (what it really holds), the target's models (where it goes).

**Binding.** The loader of one entity. It reads legacy rows page by page and writes the target, idempotently: a rerun with unchanged source writes nothing. Written by Build, tested on synthetic rows, reviewed against the mapping line by line.

**Snapshot.** A consistent, checksummed copy of the legacy data with a manifest. Everything downstream runs against a named snapshot, so results are comparable.

**Rehearsal.** A full run of every merged binding into a disposable target, from scratch, nightly. The second run of each rehearsal must write nothing: that is the idempotency proof. Every merged binding is rehearsed on real data the same day, so surprises come in days, not at cutover.

**Reconciliation.** The auditor's rules (R1–R11): counts add up, reruns write nothing, quarantine is explained and not growing, volumes are stable, money sums to the cent, speed and the application's speed on the migrated data are within budget. A run is CLEAN or RED by rule, never by opinion.

**Quarantine.** A row that cannot be written is set aside with a reason that names the column and the rule, never the value, and retried on every run. A new quarantine group without a card is a RED run; the card is created, then the rule holds.

**Historical rows** (optional). Old records are history: migrated with marked placeholders that cannot pass for real data, never excluded or quarantined for a missing value. Recent rows get the same placeholder plus an open review.

**App ask.** When the target lacks a model, field or choice, the migrator never writes it. It posts an ask for the application team and parks the card in On Hold. When the model lands, Drift Intake brings the card back.

**Drift.** The target keeps changing while you migrate. Drift Intake reads yesterday's commits, and a Verified entity whose model changed returns to Backlog for re-verification. Approved mappings going back to proposed is the process working.

**Gates.** CI and runs are awaited with Flow gates, never by polling: the session ends, and the next column's workflow starts when the run completes.

## Who decides

Agents decide team questions themselves and record the decision. A person decides client facts (MQ), access, legal and privacy rulings, irreversible actions, the loop cap, and every UAT apply. Production is never started by an agent.
