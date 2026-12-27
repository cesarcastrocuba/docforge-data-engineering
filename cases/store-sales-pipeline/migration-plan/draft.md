---
title: "Migration Plan: Two Hundred Sources, One Way In"
subtitle: "Four ingestion frameworks replaced in 13 months, and the watermark that kept a withdrawn consent alive"
doc_type: "migration-plan"
program: "Ingestion move 2027-2028 of the central data platform"
version: "1.1.0"
status: "Approved"
owner: "Ingestion product lead"
start: "2027-10-04"
end: "2028-10-31"
language: "en"
date: "2028-08-14"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Ingestion product lead"
  reviewers:
    - "Domain data engineers of the four domains"
    - "Security architecture"
    - "Data protection officer (version 1.1)"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2027-10-04"
      author: "Ingestion product lead"
      changes: "Plan for about 200 sources in five waves; one connector framework; landing zone rules; reconciliation as acceptance"
    - version: "1.1.0"
      date: "2028-08-14"
      author: "Ingestion product lead"
      changes: "After the consent complaint of 18 July 2028: watermark rule for every interface connector, nightly key comparison for consent, check of the seven other connectors, state of waves 1 to 4. Sections marked \"added in 1.1\" are new; the rest stands as approved in October 2027"
---

# Context and Scope {#sec-context_and_scope}

Data reaches our platform through four ingestion frameworks, about 140 scripts and several managed connectors that different teams bought over a decade [@till-handbook-5-6]. In September 2027 the new platform team received ingestion as one of its four products [@till-handbook-1-6]. This plan moves about 200 sources onto one approach within a year. Consumers should notice the move only through fresher data [@till-handbook-5-6].

**In scope** are all sources that land data in the platform: 64 databases, 71 file feeds, 48 interfaces and software services, and 17 event streams [@till-handbook-5-6]. **Out of scope** are the pipelines that transform landed data, and the sources' own systems, which we may not change without their owners' agreement.

**What we choose.** We compared three strategies before writing the waves.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Managed connectors for everything | Little code, quick start | Rejected: 64 internal databases, volume pricing, rules on where data may be processed |
| Own framework for everything | Full control | Rejected: 48 software services to follow through their interface changes |
| One connector framework, managed connectors for common software services, log-based capture for databases | Standard pattern, bought where it pays | Chosen |

: Strategies for ingestion [@till-handbook-5-6] {#tbl-strategies}

<!-- standards -->

# Baseline {#sec-baseline}

| Kind of source | Number | How it arrives today | Typical failure |
| :--- | ---: | :--- | :--- |
| Databases | 64 | Nightly full extracts, some queries on a timestamp column | Deletes are invisible; heavy queries on the source |
| File feeds | 71 | Scripts that poll folders | A file read while it was still being written |
| Interfaces and software services | 48 | Three frameworks, each with its own state | Records missed or read twice after a failure |
| Event streams | 17 | Consumers written by each team | Duplicates after a restart |

: Sources by kind in October 2027; numbers from the handbook [@till-handbook-5-6], arrival and failures from our survey [@till-assumptions] {#tbl-baseline}

About six incidents a month start in ingestion. Nobody can say for every source who owns it, how fresh it should be and what class of data it holds [@till-handbook-5-6].

# Target {#sec-target}

Every source lands in the same structure, with the same metadata and the same monitoring [@till-handbook-5-6].

```diagram
type: dataflow
id: fig-target
orientation: portrait
title: "Four kinds of source, one landing zone"
alt: "Databases are read by log-based capture into streams. File feeds arrive with manifests in object storage. Interfaces and software services are read by connectors with an overlap window. Event streams are written by sinks with deduplication. All four land in one landing zone with source, load identifier and arrival time on every record, and with monitors for freshness and completeness."
elements:
  - {id: db, kind: external, label: "64 databases", at: [0, 0]}
  - {id: fl, kind: external, label: "71 file feeds", at: [0, 2]}
  - {id: api, kind: external, label: "48 interfaces and services", at: [2, 0]}
  - {id: ev, kind: external, label: "17 event streams", at: [2, 2]}
  - {id: fw, kind: process, label: "Connector framework: state, retries, monitors", at: [1, 1]}
  - {id: lz, kind: store, label: "Landing zone: by source and arrival date", at: [1, 2]}
  - {id: inv, kind: store, label: "Source inventory: owner, freshness, class", at: [1, 0]}
relations:
  - {from: db, to: fw, label: "Capture"}
  - {from: fl, to: fw, label: "Manifests"}
  - {from: api, to: fw, label: "Overlap window"}
  - {from: ev, to: fw, label: "Sinks"}
  - {from: fw, to: lz, label: "Immutable writes"}
  - {from: fw, to: inv, label: "Load records"}
```

**Rules of the landing zone.** Data lands as received, never changed in place. Paths carry source and arrival date. Every record carries its source, a load identifier and its arrival time. Access is restricted to the platform's service accounts and the source owners [@till-handbook-5-4]. Every load can be rerun for any period without creating duplicates [@till-handbook-5-5].

**Rules for each kind of source.**

- **Databases:** log-based capture into streams. Each reader has an alert on its delay and on the log size that the source must retain for it, because a stopped reader makes the source keep its log [@till-handbook-5-2].
- **Files:** immutable names, a manifest per delivery and a completeness marker. A file without its marker is not read [@till-handbook-5-3].
- **Interfaces:** incremental reads by a watermark kept in the framework, retries with backoff, and deduplication by key [@till-handbook-5-3].
- **Streams:** sinks that deduplicate by event identifier [@till-handbook-5-5].

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

**Why the databases come before the files.** The order, stock and customer databases feed most consumers, and log-based capture shows deletes that the nightly extracts never saw [@till-handbook-5-2]. A consumer that learns of deletes for the first time must be told before, not after.

**Why the till files have their own line (added in 1.1).** They are one source with about 220 files a night. Their acceptance test is the sum of money per store and day, as the decision record on sales history has required since January 2028 [@till-handbook-2-6].

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

| Wave | Dates | Sources | Engineer-days |
| :--- | :--- | ---: | ---: |
| 1 Pilot | October to November 2027 | 12 | 60 |
| 2 Databases | December 2027 to April 2028 | 60 | 160 |
| 3 File feeds | February to June 2028 | 67 | 110 |
| 4 Interfaces and software services | May to September 2028 | 45 | 130 |
| 5 Streams and the last sources | August to October 2028 | 16 | 60 |
| **All** | **13 months** | **200** | **520** |

: Waves; 13 months, about 200 sources and about 520 engineer-days from the handbook [@till-handbook-5-6], the split by wave assumed [@till-assumptions] {#tbl-waves}

# Dependencies {#sec-dependencies}

- **Source owners.** Each move needs the owner's agreement, a contact and a freshness target. Owners of 96 old jobs were missing when the platform team started; the same notice process applies to sources without owner [@till-handbook-1-4].
- **Database settings.** Log-based capture needs logical replication enabled and a reader account on each database. Database teams change the settings in their own release windows.
- **The catalog.** Every landed data set is registered with owner, class and freshness on its first load.
- **Security.** Service accounts are reviewed by security architecture before a source moves.

# Cutover {#sec-cutover}

Each source runs in parallel on the old and the new path for at least two weeks. Its consumers move when the reconciliation in @sec-validation_and_acceptance has passed for ten consecutive days. The old path is switched off a week later [@till-assumptions].

# Rollback {#sec-rollback}

Until the old path is switched off, a source moves back by pointing its consumers at the old landing location. Because the new landing zone is immutable and every load is idempotent, a source can be reloaded from any date after a fault in the new path [@till-handbook-5-5].

# Validation and Acceptance {#sec-validation_and_acceptance}

A source is accepted when:

1. it is in the inventory with owner, method, freshness target and class;
2. its records carry source, load identifier and arrival time;
3. its freshness monitor and its owner contact work, tested by a planted delay;
4. **its content is reconciled with the source**: counts and sums for files, key sets for databases and interfaces, event counts for streams [@till-handbook-5-6].

Row counts alone do not accept a source. A count can agree while records are missing and others are doubled.

# Decommissioning {#sec-decommissioning}

The four frameworks and their servers are switched off when their last source has moved, saving about 160,000 euros a year. The managed connectors for software services add about 90,000 euros a year [@till-handbook-5-6]. The 140 scripts are each replaced by a connector or retired with their owner's agreement.

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A capture reader stops and the source keeps its log | The source database's disk fills | Alerts on reader delay and retained log size; runbook to drop and re-create the reader |
| Consumers see deletes for the first time | Totals change | Announce per source; deletes as flagged records in the first month |
| An interface returns records late with old timestamps | Records missed | Watermarks kept by the framework (added in 1.1: always with an overlap) |
| A file is read while still being written | Partial data | Manifests and completeness markers |
| Volume pricing of managed connectors grows | Cost | Monthly review of the 31 managed connectors |

: Risks of the move [@till-handbook-5-2] [@till-handbook-5-3] [@till-assumptions] {#tbl-risks}

## The consent records (added in 1.1) {#sec-consent}

On 18 July 2028, in the tenth month, a customer complained to the data protection officer. They had withdrawn consent to marketing e-mails in the app three weeks earlier and still received the weekly newsletter [@till-handbook-5-6]. The newsletter list is built on the platform from consent records that a connector reads from the marketing tool.

**What the connector did.** Every hour it asked the tool for records modified since the last watermark, and set the next watermark to the latest modification time among the returned records. The tool serves these queries from a search index that is updated a few minutes after each change. A change made at 10:58 could appear in the index at 11:03 with its original time. If the 11:00 run had already returned a record changed at 10:59, the watermark stood at 10:59. The change of 10:58 was never returned [@till-handbook-5-6].

Our risk table had named late records. Its response trusted the framework to keep the watermark. The framework kept it faithfully, at the wrong value.

**What we found.** A comparison of the full key set found 2,870 of about 4.6 million consent records out of date. About 600 were withdrawals [@till-handbook-5-6]. The data was corrected the same day, and the newsletter of 20 July was built from corrected records [@till-assumptions]. The data protection officer decided with the governance office how to handle the affected customers.

| Change | Where | State on 14 August 2028 |
| :--- | :--- | :--- |
| 30-minute overlap window, deduplication by record key and version | Consent connector | Done |
| Full comparison of consent keys every night; any difference above zero alerts | Consent connector | Done |
| The same logic checked in the seven other interface connectors | Wave 4 | Done: four had similar gaps, all in less sensitive data, all fixed |
| The framework refuses a watermark computed from results without an overlap | Connector framework | Done |
| Key-set reconciliation on a schedule for every interface source, not only at acceptance | Wave 4 and 5 | In progress; due 30 September |

: Changes after the consent complaint [@till-handbook-5-6] [@till-assumptions] {#tbl-consent}

The acceptance test of @sec-validation_and_acceptance had run once, at cutover, and passed. The gap appeared later, with load on the tool's index. **Reconciliation is a schedule, not a gate.**

# Communication {#sec-communication}

- Each source owner receives the date of their move four weeks ahead and confirms the freshness target.
- Consumers of a source receive a notice when deletes start to appear and when the old path is switched off.
- A monthly note to the domains shows the waves, the incidents and the sources left.
- Version 1.1 goes to every owner of an interface source, with the question whether their interface can return records late.

**State on 14 August 2028 (added in 1.1).** Waves 1 to 3 are complete: 139 sources. Wave 4 has moved 32 of its 45. Ingestion incidents have fallen from about six a month to three [@till-assumptions]. Wave 5 starts as planned.
