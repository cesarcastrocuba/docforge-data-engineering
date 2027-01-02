# Migration Plan: Structured Delivery Addresses without Downtime

*One column of the order database in five reversible releases, and the reader that no list contained*

2028-10-16
<a id="sec-context_and_scope"></a>

# Context and Scope

The order database holds about 2.3 terabytes and serves up to 4,800 transactions a second at peak. One column, `delivery_address`, stores addresses as free text. A new delivery partner needs structured fields: street, postal code, city and country [1]. The business allows no downtime, and the change must be finished before the peak season, eight weeks away [1].

**Known readers:** the order service, the warehouse integration, the customer service tool and the lakehouse pipeline [1].

<a id="tbl-approaches"></a>**Table 1.** Approaches [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Rename and restructure in one release at night | Fast, one coordinated window | Rejected: four readers, one outside the team; rollback impossible |
| New table for addresses, filled by a trigger | No change to existing readers | Rejected: hidden logic in the database, hard to test |
| Expand and contract in five releases | Each step reversible; readers move at their own pace | Chosen |

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

One free-text column, written by the order service and read by four known consumers. Once, a change of type in one migration broke the change data capture stream, and a lakehouse table stopped updating for nine hours on a Saturday [2]. That repair took the form of expand and contract. This plan starts with it.

<a id="sec-target"></a>

# Target

Four structured columns, written by the order service and read by every consumer. The free-text column is gone.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| AD-01 | Expand: structured columns street, postal code, city, country (nullable) | Refactor | 1 | Low | Order services team | Columns added without locking; no reader affected | — |
| AD-02 | Dual write from the order service | Refactor | 2 | Medium | Order services team | Every new or changed order writes both forms for a week in production | AD-01 |
| AD-03 | Backfill of about 61 million addresses in batches of 5,000 | Refactor | 3 | High | Order services team | Batches pause above 2 seconds of replication lag; unparsed addresses to a review table | AD-02 |
| AD-04 | Warehouse integration reads the new columns | Refactor | 4 | Medium | Warehouse integration team | Labels printed from structured fields for a week without error | AD-03 |
| AD-05 | Customer service tool reads the new columns | Refactor | 4 | Low | Customer service systems | Agents see structured addresses | AD-03 |
| AD-06 | Lakehouse pipeline reads the new columns | Refactor | 4 | Medium | Commerce data engineers | Capture stream carries new fields; old field kept until the drop | AD-03 |
| AD-07 | Contract: stop writing and drop the free-text column in one release | Retire | 5 | Medium | Order services team | All four listed readers confirmed; (added in 1.1) no query on the column in the database statement statistics for 30 days | AD-04, AD-05, AD-06 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 14.3% |
| Retain | 0 | 0.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 0 | 0.0% |
| Refactor | 6 | 85.7% |
| **Total** | **7** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | AD-01 — Expand: structured columns street, postal code, city, country (nullable) | 1 |
| 2 | AD-02 — Dual write from the order service | 1 |
| 3 | AD-03 — Backfill of about 61 million addresses in batches of 5,000 | 1 |
| 4 | AD-04 — Warehouse integration reads the new columns; AD-05 — Customer service tool reads the new columns; AD-06 — Lakehouse pipeline reads the new columns | 3 |
| 5 | AD-07 — Contract: stop writing and drop the free-text column in one release | 1 |

<a id="tbl-steps"></a>**Table 5.** Steps; durations from the handbook [1], dates assumed [3]

| Step | Change | Duration | Dates |
| :--- | :--- | :--- | :--- |
| 1 Expand | Add structured columns, nullable, instant | 1 day | 21 August |
| 2 Dual write | Order service writes old and new columns | 1 week in production | 22 to 29 August |
| 3 Backfill | Parse old addresses in batches of 5,000 rows | 9 nights | 30 August to 7 September |
| 4 Switch readers | Each reader moves to the new columns | 3 weeks | 8 to 29 September |
| 5 Contract | Stop writing and drop the old column in one release, once the four listed readers have moved | 1 day | Tuesday 3 October |

<a id="fig-steps"></a>

![The order service writes both the old free-text column and the new structured columns. A backfill parses old addresses into the new columns in batches and pauses when replication lag grows. Readers move one by one to the new columns. Finally the old column is no longer written and is dropped.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Expand and contract on one column

<a id="sec-dependencies"></a>

# Dependencies

- The capture stream must carry the new fields before the lakehouse pipeline switches (AD-06).
- The warehouse integration team switches in its own release window.
- Customer service corrects addresses that cannot be parsed, as orders come in.

<a id="sec-cutover"></a>

# Cutover

There is no single cutover. Each reader switches on its own date after a week in which it reads both forms and compares them [3].

<a id="sec-rollback"></a>

# Rollback

Every step before the contract is reversible: until 3 October the old column is still written, and any reader can go back to it. The contract step is not reversible; after the drop, only a restore brings the column back. That is why it waits until every listed reader has confirmed its switch.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

- Every reader confirms in writing that it reads the new columns.
- Replication lag never exceeds the agreed limit during the backfill.
- Before the drop: no query on the old column in the database's statement statistics for 30 days (added in 1.1).

**Results.** The change took about 34 engineer-days across three teams. The backfill parsed 61 million addresses. About 1.4% could not be parsed automatically and went to a review table, which customer service corrected as orders came in. Replication lag never exceeded four seconds, because batches paused whenever it passed two [1].

<a id="sec-decommissioning"></a>

# Decommissioning

The old column is no longer written and is dropped in one release on Tuesday 3 October 2028, about six weeks after the start and two weeks before the peak.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 6.** Risks [2] [1]

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A reader we do not know about | It breaks at the drop | Readers listed from the service's code, the integration catalog and the lakehouse lineage; (added in 1.1) and from the database's statement statistics |
| The backfill slows the primary | Orders slow at peak | Batches pause above 2 seconds of replication lag |
| Addresses that cannot be parsed | Labels with errors | Review table; customer service corrects |
| The capture stream fails on a new field | Lakehouse table stops updating | New fields added as optional; tested on a copy first |

<a id="sec-fraud"></a>

## The reader that no list contained (added in 1.1)

On Wednesday 4 October, the morning after the drop, the fraud team reported that its overnight scoring had produced no results. The scoring job ran a query against the order database every night. It selected `delivery_address` to compare it with the billing address, a strong fraud signal. The query failed at the first run after the drop. The job caught the error, logged it and finished without scores [1].

For one night, orders were released without the address comparison. The fraud team reviewed them by hand the next day and found two suspicious orders, both already shipped. The loss was 1,140 euros [1].

We had listed readers from three sources: the service's code, the integration catalog and the lakehouse lineage. The fraud job connected directly to the database with a shared read-only user, created years earlier for "reporting". It appeared in none of the lists. The database's own audit records would have shown it [1].

<a id="tbl-fraud"></a>**Table 7.** Changes after 4 October [1] [3]

| Change | State on 16 October |
| :--- | :--- |
| The contract step is split: writes stop in one release; the column is dropped in a later one, only after the database's statement statistics show no use of it for 30 days | Part of our migration template |
| The shared read-only user is replaced by one identity per consumer | Done; three more unknown readers surfaced in the process |
| The fraud job reads the structured fields | Done on 4 October |
| A job that fails a query must fail its run, not finish without results | Asked of the fraud team; due 15 December |

The three further readers were a stock report, a carrier script and an old export [3]. None read the address column. All three would have broken at the next change of any other.

<a id="sec-communication"></a>

# Communication

- Each known reader received the plan on 21 August and the date of the drop four weeks ahead.
- The drop was announced in the platform and engineering channels a week ahead (in 1.1: the owners of every database identity are told directly).

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 3.6: Worked Example — A Migration without Downtime*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch03-working-with-databases-from-code.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 3.4: Schema Migrations*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch03-working-with-databases-from-code.qmd
3. DocForge data engineering examples (2026). *Bananas with the targets of a garden hose: illustrative assumptions (cases/keys-and-definitions/assumptions.yaml)*.
