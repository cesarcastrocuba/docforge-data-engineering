---
title: "Migration Plan: Structured Delivery Addresses without Downtime"
subtitle: "One column of the order database in five reversible releases, and the reader that no list contained"
doc_type: "migration-plan"
program: "Address change 2028 in the order database"
version: "1.1.0"
status: "Approved"
owner: "Order services team"
start: "2028-08-21"
end: "2028-10-03"
language: "en"
date: "2028-10-16"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Order services team"
  reviewers:
    - "Warehouse integration team"
    - "Customer service systems"
    - "Commerce data engineers"
    - "Fraud team (version 1.1)"
  approvers:
    - "Head of e-commerce technology"
  history:
    - version: "1.0.0"
      date: "2028-08-21"
      author: "Order services team"
      changes: "Expand and contract in five steps for the four known readers; backfill with lag control"
    - version: "1.1.0"
      date: "2028-10-16"
      author: "Order services team"
      changes: "After the fraud job lost its address comparison on the night of 3 October: reader inventory from the database's statement statistics, one identity per consumer, results of the change. Sections marked \"added in 1.1\" are new"
---

# Context and Scope {#sec-context_and_scope}

The order database holds about 2.3 terabytes and serves up to 4,800 transactions a second at peak. One column, `delivery_address`, stores addresses as free text. A new delivery partner needs structured fields: street, postal code, city and country [@keys-handbook-3-6]. The business allows no downtime, and the change must be finished before the peak season, eight weeks away [@keys-handbook-3-6].

**Known readers:** the order service, the warehouse integration, the customer service tool and the lakehouse pipeline [@keys-handbook-3-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Rename and restructure in one release at night | Fast, one coordinated window | Rejected: four readers, one outside the team; rollback impossible |
| New table for addresses, filled by a trigger | No change to existing readers | Rejected: hidden logic in the database, hard to test |
| Expand and contract in five releases | Each step reversible; readers move at their own pace | Chosen |

: Approaches [@keys-handbook-3-6] {#tbl-approaches}

<!-- standards -->

# Baseline {#sec-baseline}

One free-text column, written by the order service and read by four known consumers. Once, a change of type in one migration broke the change data capture stream, and a lakehouse table stopped updating for nine hours on a Saturday [@keys-handbook-3-4]. That repair took the form of expand and contract. This plan starts with it.

# Target {#sec-target}

Four structured columns, written by the order service and read by every consumer. The free-text column is gone.

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

| Step | Change | Duration | Dates |
| :--- | :--- | :--- | :--- |
| 1 Expand | Add structured columns, nullable, instant | 1 day | 21 August |
| 2 Dual write | Order service writes old and new columns | 1 week in production | 22 to 29 August |
| 3 Backfill | Parse old addresses in batches of 5,000 rows | 9 nights | 30 August to 7 September |
| 4 Switch readers | Each reader moves to the new columns | 3 weeks | 8 to 29 September |
| 5 Contract | Stop writing and drop the old column in one release, once the four listed readers have moved | 1 day | Tuesday 3 October |

: Steps; durations from the handbook [@keys-handbook-3-6], dates assumed [@keys-assumptions] {#tbl-steps}

```diagram
type: dataflow
id: fig-steps
orientation: portrait
title: "Expand and contract on one column"
alt: "The order service writes both the old free-text column and the new structured columns. A backfill parses old addresses into the new columns in batches and pauses when replication lag grows. Readers move one by one to the new columns. Finally the old column is no longer written and is dropped."
elements:
  - {id: cust, kind: external, label: "Customers place orders", at: [0, 1]}
  - {id: svc, kind: process, label: "1. Order service: dual write", at: [0, 0]}
  - {id: old, kind: store, label: "D1 delivery_address (free text)", at: [1, 0]}
  - {id: new, kind: store, label: "D2 street, postal code, city, country", at: [1, 1]}
  - {id: bf, kind: process, label: "2. Backfill, pauses above 2 s lag", at: [2, 0]}
  - {id: readers, kind: external, label: "Readers move one by one", at: [2, 1]}
relations:
  - {from: cust, to: svc, label: "Orders"}
  - {from: svc, to: old, label: "Until 3 Oct"}
  - {from: svc, to: new, label: "From 22 Aug"}
  - {from: old, to: bf, label: "Batches of 5,000"}
  - {from: bf, to: new, label: "Parsed"}
  - {from: new, to: readers, label: "Read"}
```

# Dependencies {#sec-dependencies}

- The capture stream must carry the new fields before the lakehouse pipeline switches (AD-06).
- The warehouse integration team switches in its own release window.
- Customer service corrects addresses that cannot be parsed, as orders come in.

# Cutover {#sec-cutover}

There is no single cutover. Each reader switches on its own date after a week in which it reads both forms and compares them [@keys-assumptions].

# Rollback {#sec-rollback}

Every step before the contract is reversible: until 3 October the old column is still written, and any reader can go back to it. The contract step is not reversible; after the drop, only a restore brings the column back. That is why it waits until every listed reader has confirmed its switch.

# Validation and Acceptance {#sec-validation_and_acceptance}

- Every reader confirms in writing that it reads the new columns.
- Replication lag never exceeds the agreed limit during the backfill.
- Before the drop: no query on the old column in the database's statement statistics for 30 days (added in 1.1).

**Results.** The change took about 34 engineer-days across three teams. The backfill parsed 61 million addresses. About 1.4% could not be parsed automatically and went to a review table, which customer service corrected as orders came in. Replication lag never exceeded four seconds, because batches paused whenever it passed two [@keys-handbook-3-6].

# Decommissioning {#sec-decommissioning}

The old column is no longer written and is dropped in one release on Tuesday 3 October 2028, about six weeks after the start and two weeks before the peak.

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A reader we do not know about | It breaks at the drop | Readers listed from the service's code, the integration catalog and the lakehouse lineage; (added in 1.1) and from the database's statement statistics |
| The backfill slows the primary | Orders slow at peak | Batches pause above 2 seconds of replication lag |
| Addresses that cannot be parsed | Labels with errors | Review table; customer service corrects |
| The capture stream fails on a new field | Lakehouse table stops updating | New fields added as optional; tested on a copy first |

: Risks [@keys-handbook-3-4] [@keys-handbook-3-6] {#tbl-risks}

## The reader that no list contained (added in 1.1) {#sec-fraud}

On Wednesday 4 October, the morning after the drop, the fraud team reported that its overnight scoring had produced no results. The scoring job ran a query against the order database every night. It selected `delivery_address` to compare it with the billing address, a strong fraud signal. The query failed at the first run after the drop. The job caught the error, logged it and finished without scores [@keys-handbook-3-6].

For one night, orders were released without the address comparison. The fraud team reviewed them by hand the next day and found two suspicious orders, both already shipped. The loss was 1,140 euros [@keys-handbook-3-6].

We had listed readers from three sources: the service's code, the integration catalog and the lakehouse lineage. The fraud job connected directly to the database with a shared read-only user, created years earlier for "reporting". It appeared in none of the lists. The database's own audit records would have shown it [@keys-handbook-3-6].

| Change | State on 16 October |
| :--- | :--- |
| The contract step is split: writes stop in one release; the column is dropped in a later one, only after the database's statement statistics show no use of it for 30 days | Part of our migration template |
| The shared read-only user is replaced by one identity per consumer | Done; three more unknown readers surfaced in the process |
| The fraud job reads the structured fields | Done on 4 October |
| A job that fails a query must fail its run, not finish without results | Asked of the fraud team; due 15 December |

: Changes after 4 October [@keys-handbook-3-6] [@keys-assumptions] {#tbl-fraud}

The three further readers were a stock report, a carrier script and an old export [@keys-assumptions]. None read the address column. All three would have broken at the next change of any other.

# Communication {#sec-communication}

- Each known reader received the plan on 21 August and the date of the drop four weeks ahead.
- The drop was announced in the platform and engineering channels a week ahead (in 1.1: the owners of every database identity are told directly).
