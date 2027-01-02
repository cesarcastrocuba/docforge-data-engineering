# Low-Level Design: Deletion Orchestrator

*One erasure request, every copy, and proof that it happened*

2029-02-12
<a id="sec-introduction"></a>

# Introduction

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

This design decides how a verified erasure request reaches every place that holds the person, how
deletion is made physical in storage that keeps history, and how completion is proven. It does not
decide whether a request is valid or which data must be kept by law: the privacy office decides that
before the request arrives [1].

<a id="sec-scope"></a>

## Scope

The orchestrator, its hooks into source systems, lakehouse tables, the web shop's search index, the
feature store and the two operational tools fed by reverse ETL. Version 1.0 went live on Tuesday 2
May 2028; version 1.1 covers the changes after 23 January 2029 [2].

**Before the orchestrator.** About 1,100 requests a year went out as tickets to system owners, about
12 per request. Completion took 19 days on average, and an audit found 14 of 20 sampled erased
customers still in the lakehouse. Customer data lived in 23 data sets beyond the source systems
[3].

<a id="tbl-approaches"></a>**Table 1.** Approaches [3]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| More tickets, with a checklist of 23 data sets | No new system | Rejected: the list would go stale as data sets changed |
| Delete only in sources and rebuild everything weekly | Simple rule | Rejected: some data sets were not rebuilt; weekly rebuilds too costly |
| Deletion orchestrator with hooks, guided by lineage | Complete, provable, scales | Chosen |

<a id="sec-references"></a>

## References

- *Data Engineering Handbook*, Section 16.4 on deletion requests in pipelines [1] and Section 18.5 on re-applying deletions after a restore [4].
- The governance office's retention schedule and the privacy office's request procedure (not reproduced here).
- The data product template, which gives each new product its deletion hook.

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

| Stakeholder | Concern | View that answers it |
| :--- | :--- | :--- |
| Privacy office | Is every request complete, on time, with evidence? | [Interaction](#sec-interaction), [Information](#sec-information) |
| Data product owners | What must my hook do? | [Interfaces](#sec-interfaces) |
| Security team | Are identifiers protected in logs and evidence? | [Information](#sec-information) |
| Platform operations | What happens when a hook fails? | [Error Handling](#sec-error_handling) |
| Customer service systems (1.1) | What happens after a restore? | [The customers who came back (added in 1.1)](#sec-replay) |

<a id="sec-context"></a>

# Context

| Neighbour | Input to the component | Output from the component | Protocol |
| :--- | :--- | :--- | :--- |
| Privacy office tool | Verified request: case id, identifier, scope, exceptions | Status and evidence | HTTPS, signed |
| Identity service | Customer number | All linked identifiers: tokens, e-mail hash, devices | HTTPS |
| Catalog: classification and lineage | Identifier types | Data sets holding them, with key columns and downstream tables | Catalog API |
| Data products and open tables | Delete command by key | Rows deleted, version number | Hook interface |
| Search index, feature store, operational tools | Delete command by key | Confirmation | Hook interface |
| Backups | None | None: backups expire by retention | Not applicable |

The orchestrator does not reach backups. They keep 35 days and expire on their own schedule; the
deletion log is replayed after any restore [3].

<a id="sec-composition"></a>

# Composition

[Figure 1](#fig-lld-composition) opens the orchestrator.

<a id="fig-lld-composition"></a>

![Elements: Request intake (component), Planner (component), Hook dispatcher (component), Deletion log (component), Evidence store (component), Replay service (1.1) (component). Boundaries: Deletion orchestrator. Relations: Request; Plan; Records each hook call in; Results; Reads.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Deletion orchestrator

<a id="sec-logical_structure"></a>

# Logical Structure

| Module or class | Responsibility | Depends on |
| :--- | :--- | :--- |
| Request intake | Accepts only requests signed by the privacy office tool; rejects duplicates by case id | Privacy office tool |
| Planner | Resolves identifiers; lists data sets from the identifier index; adds downstream tables from lineage; removes those under a legal exception | Identity service, catalog |
| Hook dispatcher | Calls each hook; queues table deletes for the daily batch; retries | Hooks, deletion log |
| Deletion log | Records every hook call with system, key type and hashed key; append-only; outside every system it covers | None |
| Evidence store | Writes one record per request when all hooks confirm | Deletion log |
| Replay service (added in 1.1) | Re-applies log entries newer than a restore point to a named system | Deletion log, hooks |
| Reappearance check (added in 1.1) | Compares hashed keys of each new ingestion with the log | Deletion log, ingestion |

<a id="sec-interfaces"></a>

# Interfaces

<a id="tbl-interfaces"></a>**Table 5.** Interfaces [2]

| Operation | Input | Output | Errors |
| :--- | :--- | :--- | :--- |
| `submit` (intake) | Case id, customer number, scope, exceptions, signature | Accepted, with plan id | Invalid signature; duplicate case |
| `delete` (every hook) | Key type, key values, case id | Rows or records deleted, version or timestamp | Unknown key type; system unavailable |
| `verify` (every hook) | Key type, key values | Present or absent | System unavailable |
| `replay` (added in 1.1) | System, restore point | Entries re-applied, count | Hook missing for the system |
| `status` | Case id | State per hook, evidence link when complete | Unknown case |

Each data product gets its hook from the product template, so a new product cannot publish without
one [3].

<a id="sec-information"></a>

# Information

<a id="tbl-information"></a>**Table 6.** Information [3] [2]

| Entity | Attributes | Relations | Persistence |
| :--- | :--- | :--- | :--- |
| Request | Case id, received, deadline, scope, exceptions, state | Has one plan | Orchestrator database |
| Plan | Data sets, key columns, hook per data set | Has many hook calls | Orchestrator database |
| Hook call | System, data set, key type, keyed hash of key, time, result | Belongs to a plan; one log entry | Deletion log |
| Evidence | Case id, hashed customer number, hooks and results, completion time | One per request | Evidence store, six years |

No entity holds the customer's identifiers in clear after completion. The log and the evidence keep
a keyed hash, so the reappearance check can compare without revealing [3].

<a id="sec-interaction"></a>

# Interaction

[Figure 2](#fig-lld-interaction) shows one request.

<a id="fig-lld-interaction"></a>

![Elements: Privacy office tool (system, external), Intake and planner (container), Dispatcher (container), Hooks (system, external). Relations: related; related; related; related; Verified request; Plan: data sets and keys; delete, then verify; Absent; Evidence.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: One erasure request

<a id="sec-state_dynamics"></a>

# State Dynamics

<a id="tbl-states"></a>**Table 7.** Request states [2]

| State | Event | Guard | Action | Next state |
| :--- | :--- | :--- | :--- | :--- |
| Received | Planned | Identity resolved | Write plan | Planned |
| Planned | Hooks called | Non-table hooks confirm | Queue table deletes | Waiting for batch |
| Waiting for batch | Daily batch done | All tables confirm | Start verification | Verifying |
| Verifying | All `verify` absent | None | Write evidence | Complete |
| Any | Hook fails three times | None | Page the data set owner | Blocked |
| Blocked | Owner fixes | None | Retry | Previous state |

<a id="sec-algorithms"></a>

# Algorithms

**Finding every copy.** The planner starts from the identifier index, which lists each data set
marked as holding personal data with its key column. It then walks lineage downstream from those
data sets and adds any derived table not already listed. Lineage finds what the index misses
[1].

**Deleting in open tables.** A delete by key first hides the row; old files still hold it until
snapshot expiry removes them. Tables with personal data expire snapshots after seven days, so the
row is physically gone well within the month. Their 35-day recovery window comes from table backups,
which expire on their own schedule [1] [3].

**Replaying after a restore (added in 1.1).** The log holds a keyed hash of each deleted key, never
the key itself. The replay service reads the key column of the restored system, computes the same
keyed hash for every row, and matches the result against log entries newer than the restore point.
Each match is deleted through the system's own hook, using the key found in the restored row. The
hashing key sits in the key service; only the orchestrator and the replay service may use it
[4] [2].

**Batching.** Table deletes run once a day, at 02:00, for all requests of the day. Rewrites and
clean-up cost about 600 euros a month [3] [2].

<a id="sec-resources"></a>

# Resources

<a id="tbl-resources"></a>**Table 8.** Resources [3] [2]

| Resource | Limit | Capacity | Concurrency |
| :--- | :--- | :--- | :--- |
| Requests | About 1,100 a year, peaks after campaigns | 50 a day without delay | One plan per request |
| Daily table batch | One run a night | All requests of the day | Tables in parallel, one writer per table |
| Hooks | Each system's own rate | Retries with backoff | Dispatcher limits per system |

<a id="sec-error_handling"></a>

# Error Handling

<a id="tbl-errors"></a>**Table 9.** Errors [3] [2]

| Failure | Detection | Response | Log |
| :--- | :--- | :--- | :--- |
| Hook unavailable | Timeout or error | Retry three times, then block and page the owner | Hook call with error |
| `verify` still finds the person | Present after delete | Repeat delete; block if it persists | Verification result |
| Request near the deadline | Open more than 21 days | Alert to the privacy office and platform lead | Alert |
| Legacy system without interface | Planner marks it manual | One ticket, closed by the owner with a confirmation | Ticket id |
| Erased identifier in a new ingestion (added in 1.1) | Reappearance check | Alert; replay for the source; find the cause | Alert and replay |

<a id="sec-configuration"></a>

# Configuration

<a id="tbl-config"></a>**Table 10.** Configuration [3] [2]

| Parameter | Default | Environments | Effect |
| :--- | :--- | :--- | :--- |
| Snapshot expiry for personal tables | 7 days | All | How long deleted rows stay readable in history |
| Batch time | 02:00 | Production | When table deletes run |
| Retries before block | 3 | All | When an owner is paged |
| Deadline alert | 21 days | Production | When the privacy office is warned |

<a id="sec-test_approach"></a>

# Test Approach

<a id="tbl-tests"></a>**Table 11.** Tests [3] [2]

| Level | What it covers | Tool | Exit criterion |
| :--- | :--- | :--- | :--- |
| Contract | Each hook answers `delete` and `verify` as specified | Contract tests in the product template | Every hook passes before publication |
| Integration | One synthetic customer through all 23 data sets | Staging platform | Absent everywhere after the batch and expiry |
| Audit | 20 erased customers sampled each quarter | Privacy office | 0 present |
| Restore (added in 1.1) | Restored copy of a source before reconnection | Restore runbook | No logged identifier present |

<a id="sec-replay"></a>

## The customers who came back (added in 1.1)

On Tuesday 23 January 2029, the support desk restored a customer service database after a faulty
upgrade. The upgrade had also corrupted the archived logs, so the last clean point was a backup
from twelve days earlier. The team re-applied the deletion log,
as planned. But the log covered only deletions from the lakehouse and the products, not from the
service database itself, which had its own deletion path [3] [2].

Forty-three erased customers reappeared in the service tool. Their records flowed back into the
lakehouse with the next night's ingestion. A data engineer noticed when the orchestrator flagged
identifiers it had already deleted [3].

The changes in this version:

- The deletion log covers every system with a hook, source systems included (R-05).
- The restore runbook gains a step: re-apply deletions before reconnecting the restored system to pipelines (R-06) [4].
- A reappearance check alerts when an erased identifier appears in any new ingestion (R-07).

The lesson was that a restore is a time machine, and deletions must be replayed before it rejoins
the present [3].

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 12.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| R-01 | Complete each verified request in every system and data set that holds the person, within one month | Planner; Hook dispatcher | Audit sample of 20 erased customers each quarter: 0 present |
| R-02 | Find data sets from the identifier index and lineage, not from a fixed list | Planner | New data product without a hook fails its template check |
| R-03 | Delete in open tables so that rows are physically gone within the legal deadline | Hook dispatcher; Table maintenance | Row absent from current version and from time travel after 7 days |
| R-04 | Record evidence per request without keeping the person's identifiers in clear | Evidence store | Evidence holds a keyed hash only; contract test on the record |
| R-05 | Keep a deletion log for every system with a hook, outside those systems (added in 1.1) | Deletion log | Log entry exists for each hook call, sources included |
| R-06 | Re-apply deletions to a restored system before it reconnects to pipelines (added in 1.1) | Replay service | Restore runbook test: restored copy holds no logged identifier before reconnection |
| R-07 | Alert when an erased identifier appears in any new ingestion (added in 1.1) | Reappearance check | Planted test identifier in a staging feed raises an alert within one run |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 16.4: Deletion Requests in Pipelines*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch16-privacy-engineering-in-pipelines.qmd
2. DocForge data engineering examples (2026). *A restore is a time machine: illustrative assumptions (cases/erase-rotate-restore/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 16.6: Worked Example — Erasing a Customer Everywhere*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch16-privacy-engineering-in-pipelines.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 18.5: Recovering Pipelines after an Incident*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch18-backup-restore-and-recovery-drills.qmd
