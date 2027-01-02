# Migration Plan: Two Hundred Sources, One Way In

*Four ingestion frameworks replaced in 13 months, and the watermark that kept a withdrawn consent alive*

2028-08-14
<a id="sec-context_and_scope"></a>

# Context and Scope

Data reaches our platform through four ingestion frameworks, about 140 scripts and several managed connectors that different teams bought over a decade [1]. In September 2027 the new platform team received ingestion as one of its four products [2]. This plan moves about 200 sources onto one approach within a year. Consumers should notice the move only through fresher data [1].

**In scope** are all sources that land data in the platform: 64 databases, 71 file feeds, 48 interfaces and software services, and 17 event streams [1]. **Out of scope** are the pipelines that transform landed data, and the sources' own systems, which we may not change without their owners' agreement.

**What we choose.** We compared three strategies before writing the waves.

<a id="tbl-strategies"></a>**Table 1.** Strategies for ingestion [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Managed connectors for everything | Little code, quick start | Rejected: 64 internal databases, volume pricing, rules on where data may be processed |
| Own framework for everything | Full control | Rejected: 48 software services to follow through their interface changes |
| One connector framework, managed connectors for common software services, log-based capture for databases | Standard pattern, bought where it pays | Chosen |

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 2.** Sources by kind in October 2027; numbers from the handbook [1], arrival and failures from our survey [3]

| Kind of source | Number | How it arrives today | Typical failure |
| :--- | ---: | :--- | :--- |
| Databases | 64 | Nightly full extracts, some queries on a timestamp column | Deletes are invisible; heavy queries on the source |
| File feeds | 71 | Scripts that poll folders | A file read while it was still being written |
| Interfaces and software services | 48 | Three frameworks, each with its own state | Records missed or read twice after a failure |
| Event streams | 17 | Consumers written by each team | Duplicates after a restart |

About six incidents a month start in ingestion. Nobody can say for every source who owns it, how fresh it should be and what class of data it holds [1].

<a id="sec-target"></a>

# Target

Every source lands in the same structure, with the same metadata and the same monitoring [1].

<a id="fig-target"></a>

![Databases are read by log-based capture into streams. File feeds arrive with manifests in object storage. Interfaces and software services are read by connectors with an overlap window. Event streams are written by sinks with deduplication. All four land in one landing zone with source, load identifier and arrival time on every record, and with monitors for freshness and completeness.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Four kinds of source, one landing zone

**Rules of the landing zone.** Data lands as received, never changed in place. Paths carry source and arrival date. Every record carries its source, a load identifier and its arrival time. Access is restricted to the platform's service accounts and the source owners [4]. Every load can be rerun for any period without creating duplicates [5].

**Rules for each kind of source.**

- **Databases:** log-based capture into streams. Each reader has an alert on its delay and on the log size that the source must retain for it, because a stopped reader makes the source keep its log [6].
- **Files:** immutable names, a manifest per delivery and a completeness marker. A file without its marker is not read [7].
- **Interfaces:** incremental reads by a watermark kept in the framework, retries with backoff, and deduplication by key [7].
- **Streams:** sinks that deduplicate by event identifier [5].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 3.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| IN-01 | Pilot: 12 sources of all four kinds (4 databases, 4 file feeds, 3 interfaces, 1 stream) | Replatform | 1 | Medium | Ingestion product lead | Same structure, metadata and monitors in the landing zone; freshness equal or better | — |
| IN-02 | Order, stock and customer databases by log-based capture (14) | Replatform | 2 | High | Ingestion product lead | Capture into streams; alerts on reader delay and retained log size | IN-01 |
| IN-03 | Other operational databases by log-based capture (46) | Replatform | 2 | Medium | Domain data engineers | Median freshness 2 minutes | IN-02 |
| IN-04 | Till files of about 220 stores | Replatform | 3 | Medium | Data engineer for sales | Manifests and completeness markers; sums per store and day reconciled | IN-01 |
| IN-05 | Supplier, bank and partner file feeds (66) | Replatform | 3 | Medium | Domain data engineers | Immutable names, manifests; landing as delivered | IN-01 |
| IN-06 | Software services with managed connectors: marketing, HR, finance (31) | Repurchase | 4 | Medium | Ingestion product lead | Overlap window and deduplication by key and version | IN-01 |
| IN-07 | Own and partner interfaces (14) | Replatform | 4 | Medium | Domain data engineers | Overlap window and deduplication by key and version | IN-01 |
| IN-08 | Event streams of web shop, app and stores (16) | Replatform | 5 | Medium | Ingestion product lead | Stream sinks with deduplication; median freshness 5 minutes | IN-02 |
| IN-09 | Four old ingestion frameworks and their servers | Retire | 5 | Low | Head of the data platform | Switched off after their last source moved; about 160,000 EUR a year saved | IN-02, IN-03, IN-04, IN-05, IN-06, IN-07, IN-08 |
| IN-10 | About 140 scripts without framework | Retire | 5 | Low | Head of the data platform | Each replaced by a connector or retired with its owner's agreement | IN-09 |

<a id="tbl-migration-strategies"></a>**Table 4.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 20.0% |
| Retain | 0 | 0.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 1 | 10.0% |
| Replatform | 7 | 70.0% |
| Refactor | 0 | 0.0% |
| **Total** | **10** | **100.0%** |

**Why the databases come before the files.** The order, stock and customer databases feed most consumers, and log-based capture shows deletes that the nightly extracts never saw [6]. A consumer that learns of deletes for the first time must be told before, not after.

**Why the till files have their own line (added in 1.1).** They are one source with about 220 files a night. Their acceptance test is the sum of money per store and day, as the decision record on sales history has required since January 2028 [8].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | IN-01 — Pilot: 12 sources of all four kinds (4 databases, 4 file feeds, 3 interfaces, 1 stream) | 1 |
| 2 | IN-02 — Order, stock and customer databases by log-based capture (14); IN-03 — Other operational databases by log-based capture (46) | 2 |
| 3 | IN-04 — Till files of about 220 stores; IN-05 — Supplier, bank and partner file feeds (66) | 2 |
| 4 | IN-06 — Software services with managed connectors: marketing, HR, finance (31); IN-07 — Own and partner interfaces (14) | 2 |
| 5 | IN-08 — Event streams of web shop, app and stores (16); IN-09 — Four old ingestion frameworks and their servers; IN-10 — About 140 scripts without framework | 3 |

<a id="tbl-waves"></a>**Table 6.** Waves; 13 months, about 200 sources and about 520 engineer-days from the handbook [1], the split by wave assumed [3]

| Wave | Dates | Sources | Engineer-days |
| :--- | :--- | ---: | ---: |
| 1 Pilot | October to November 2027 | 12 | 60 |
| 2 Databases | December 2027 to April 2028 | 60 | 160 |
| 3 File feeds | February to June 2028 | 67 | 110 |
| 4 Interfaces and software services | May to September 2028 | 45 | 130 |
| 5 Streams and the last sources | August to October 2028 | 16 | 60 |
| **All** | **13 months** | **200** | **520** |

<a id="sec-dependencies"></a>

# Dependencies

- **Source owners.** Each move needs the owner's agreement, a contact and a freshness target. Owners of 96 old jobs were missing when the platform team started; the same notice process applies to sources without owner [9].
- **Database settings.** Log-based capture needs logical replication enabled and a reader account on each database. Database teams change the settings in their own release windows.
- **The catalog.** Every landed data set is registered with owner, class and freshness on its first load.
- **Security.** Service accounts are reviewed by security architecture before a source moves.

<a id="sec-cutover"></a>

# Cutover

Each source runs in parallel on the old and the new path for at least two weeks. Its consumers move when the reconciliation in [Validation and Acceptance](#sec-validation_and_acceptance) has passed for ten consecutive days. The old path is switched off a week later [3].

<a id="sec-rollback"></a>

# Rollback

Until the old path is switched off, a source moves back by pointing its consumers at the old landing location. Because the new landing zone is immutable and every load is idempotent, a source can be reloaded from any date after a fault in the new path [5].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

A source is accepted when:

1. it is in the inventory with owner, method, freshness target and class;
2. its records carry source, load identifier and arrival time;
3. its freshness monitor and its owner contact work, tested by a planted delay;
4. **its content is reconciled with the source**: counts and sums for files, key sets for databases and interfaces, event counts for streams [1].

Row counts alone do not accept a source. A count can agree while records are missing and others are doubled.

<a id="sec-decommissioning"></a>

# Decommissioning

The four frameworks and their servers are switched off when their last source has moved, saving about 160,000 euros a year. The managed connectors for software services add about 90,000 euros a year [1]. The 140 scripts are each replaced by a connector or retired with their owner's agreement.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 7.** Risks of the move [6] [7] [3]

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A capture reader stops and the source keeps its log | The source database's disk fills | Alerts on reader delay and retained log size; runbook to drop and re-create the reader |
| Consumers see deletes for the first time | Totals change | Announce per source; deletes as flagged records in the first month |
| An interface returns records late with old timestamps | Records missed | Watermarks kept by the framework (added in 1.1: always with an overlap) |
| A file is read while still being written | Partial data | Manifests and completeness markers |
| Volume pricing of managed connectors grows | Cost | Monthly review of the 31 managed connectors |

<a id="sec-consent"></a>

## The consent records (added in 1.1)

On 18 July 2028, in the tenth month, a customer complained to the data protection officer. They had withdrawn consent to marketing e-mails in the app three weeks earlier and still received the weekly newsletter [1]. The newsletter list is built on the platform from consent records that a connector reads from the marketing tool.

**What the connector did.** Every hour it asked the tool for records modified since the last watermark, and set the next watermark to the latest modification time among the returned records. The tool serves these queries from a search index that is updated a few minutes after each change. A change made at 10:58 could appear in the index at 11:03 with its original time. If the 11:00 run had already returned a record changed at 10:59, the watermark stood at 10:59. The change of 10:58 was never returned [1].

Our risk table had named late records. Its response trusted the framework to keep the watermark. The framework kept it faithfully, at the wrong value.

**What we found.** A comparison of the full key set found 2,870 of about 4.6 million consent records out of date. About 600 were withdrawals [1]. The data was corrected the same day, and the newsletter of 20 July was built from corrected records [3]. The data protection officer decided with the governance office how to handle the affected customers.

<a id="tbl-consent"></a>**Table 8.** Changes after the consent complaint [1] [3]

| Change | Where | State on 14 August 2028 |
| :--- | :--- | :--- |
| 30-minute overlap window, deduplication by record key and version | Consent connector | Done |
| Full comparison of consent keys every night; any difference above zero alerts | Consent connector | Done |
| The same logic checked in the seven other interface connectors | Wave 4 | Done: four had similar gaps, all in less sensitive data, all fixed |
| The framework refuses a watermark computed from results without an overlap | Connector framework | Done |
| Key-set reconciliation on a schedule for every interface source, not only at acceptance | Wave 4 and 5 | In progress; due 30 September |

The acceptance test of [Validation and Acceptance](#sec-validation_and_acceptance) had run once, at cutover, and passed. The gap appeared later, with load on the tool's index. **Reconciliation is a schedule, not a gate.**

<a id="sec-communication"></a>

# Communication

- Each source owner receives the date of their move four weeks ahead and confirms the freshness target.
- Consumers of a source receive a notice when deletes start to appear and when the old path is switched off.
- A monthly note to the domains shows the waves, the incidents and the sources left.
- Version 1.1 goes to every owner of an interface source, with the question whether their interface can return records late.

**State on 14 August 2028 (added in 1.1).** Waves 1 to 3 are complete: 139 sources. Wave 4 has moved 32 of its 45. Ingestion incidents have fallen from about six a month to three [3]. Wave 5 starts as planned.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 5.6: Worked Example — Ingesting Two Hundred Sources*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch05-ingestion.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 1.6: Worked Example — The Data Team of the Retailer*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch01-data-engineering-foundations.qmd
3. DocForge data engineering examples (2026). *The cent that came back: illustrative assumptions (cases/store-sales-pipeline/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 5.4: Landing Zones and Raw Storage*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch05-ingestion.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 5.5: Idempotency and Reprocessing*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch05-ingestion.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 5.2: Change Data Capture in Practice*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch05-ingestion.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 5.3: Files and APIs*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch05-ingestion.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.6: Worked Example — Shrinking the Sales Files*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 1.4: Roles and Team Topologies*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch01-data-engineering-foundations.qmd
