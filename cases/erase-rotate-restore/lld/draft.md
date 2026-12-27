---
title: "Low-Level Design: Deletion Orchestrator"
subtitle: "One erasure request, every copy, and proof that it happened"
doc_type: "lld"
system: "Quillmere data platform"
component: "Deletion orchestrator"
version: "1.1.0"
status: "Approved"
owner: "Data platform team"
language: "en"
date: "2029-02-12"
diagram_style: classic
requirements: "data/requirements.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data platform team"
  reviewers:
    - "Privacy office"
    - "Security team"
    - "Customer service systems (version 1.1)"
  history:
    - version: "1.0.0"
      date: "2028-01-10"
      author: "Data platform team"
      changes: "Design for go-live: intake, identity resolution, planner from index and lineage, hooks, daily batch in open tables, evidence"
    - version: "1.1.0"
      date: "2029-02-12"
      author: "Data platform team"
      changes: "After 43 erased customers reappeared from a restored service database on 23 January 2029: deletion log for every system, replay service, reappearance check. Sections marked \"added in 1.1\" are new"
---

# Introduction {#sec-introduction}

<!-- standards -->

## Purpose {#sec-purpose}

This design decides how a verified erasure request reaches every place that holds the person, how
deletion is made physical in storage that keeps history, and how completion is proven. It does not
decide whether a request is valid or which data must be kept by law: the privacy office decides that
before the request arrives [@erase-handbook-16-4].

## Scope {#sec-scope}

The orchestrator, its hooks into source systems, lakehouse tables, the web shop's search index, the
feature store and the two operational tools fed by reverse ETL. Version 1.0 went live on Tuesday 2
May 2028; version 1.1 covers the changes after 23 January 2029 [@erase-assumptions].

**Before the orchestrator.** About 1,100 requests a year went out as tickets to system owners, about
12 per request. Completion took 19 days on average, and an audit found 14 of 20 sampled erased
customers still in the lakehouse. Customer data lived in 23 data sets beyond the source systems
[@erase-handbook-16-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| More tickets, with a checklist of 23 data sets | No new system | Rejected: the list would go stale as data sets changed |
| Delete only in sources and rebuild everything weekly | Simple rule | Rejected: some data sets were not rebuilt; weekly rebuilds too costly |
| Deletion orchestrator with hooks, guided by lineage | Complete, provable, scales | Chosen |

: Approaches [@erase-handbook-16-6] {#tbl-approaches}

## References {#sec-references}

- *Data Engineering Handbook*, Section 16.4 on deletion requests in pipelines [@erase-handbook-16-4] and Section 18.5 on re-applying deletions after a restore [@erase-handbook-18-5].
- The governance office's retention schedule and the privacy office's request procedure (not reproduced here).
- The data product template, which gives each new product its deletion hook.

# Design Stakeholders and Concerns {#sec-stakeholders}

| Stakeholder | Concern | View that answers it |
| :--- | :--- | :--- |
| Privacy office | Is every request complete, on time, with evidence? | @sec-interaction, @sec-information |
| Data product owners | What must my hook do? | @sec-interfaces |
| Security team | Are identifiers protected in logs and evidence? | @sec-information |
| Platform operations | What happens when a hook fails? | @sec-error_handling |
| Customer service systems (1.1) | What happens after a restore? | @sec-replay |

# Context {#sec-context}

| Neighbour | Input to the component | Output from the component | Protocol |
| :--- | :--- | :--- | :--- |
| Privacy office tool | Verified request: case id, identifier, scope, exceptions | Status and evidence | HTTPS, signed |
| Identity service | Customer number | All linked identifiers: tokens, e-mail hash, devices | HTTPS |
| Catalog: classification and lineage | Identifier types | Data sets holding them, with key columns and downstream tables | Catalog API |
| Data products and open tables | Delete command by key | Rows deleted, version number | Hook interface |
| Search index, feature store, operational tools | Delete command by key | Confirmation | Hook interface |
| Backups | None | None: backups expire by retention | Not applicable |

The orchestrator does not reach backups. They keep 35 days and expire on their own schedule; the
deletion log is replayed after any restore [@erase-handbook-16-6].

# Composition {#sec-composition}

@fig-lld-composition opens the orchestrator.

```diagram
type: c4-component
id: fig-lld-composition
title: "Deletion orchestrator"
legend: auto
boundaries:
  - id: orch
    label: "Deletion orchestrator"
    kind: container
    contains: [intake, planner, dispatcher, log, evidence, replay]
elements:
  - id: intake
    kind: component
    label: "Request intake"
    technology: "Service"
    description: "Accepts verified requests"
  - id: planner
    kind: component
    label: "Planner"
    technology: "Service"
    description: "Lists data sets from index and lineage"
  - id: dispatcher
    kind: component
    label: "Hook dispatcher"
    technology: "Workflow"
    description: "Calls hooks; daily batch for tables"
  - id: log
    kind: component
    label: "Deletion log"
    technology: "Append-only store"
    description: "Every hook call, outside the systems"
  - id: evidence
    kind: component
    label: "Evidence store"
    technology: "Object store"
    description: "Proof per request, hashed id"
  - id: replay
    kind: component
    label: "Replay service (1.1)"
    technology: "Job"
    description: "Re-applies the log after a restore"
relations:
  - {from: intake, to: planner, label: "Request"}
  - {from: planner, to: dispatcher, label: "Plan"}
  - {from: dispatcher, to: log, label: "Records each hook call in"}
  - {from: dispatcher, to: evidence, label: "Results"}
  - {from: replay, to: log, label: "Reads"}
```

# Logical Structure {#sec-logical_structure}

| Module or class | Responsibility | Depends on |
| :--- | :--- | :--- |
| Request intake | Accepts only requests signed by the privacy office tool; rejects duplicates by case id | Privacy office tool |
| Planner | Resolves identifiers; lists data sets from the identifier index; adds downstream tables from lineage; removes those under a legal exception | Identity service, catalog |
| Hook dispatcher | Calls each hook; queues table deletes for the daily batch; retries | Hooks, deletion log |
| Deletion log | Records every hook call with system, key type and hashed key; append-only; outside every system it covers | None |
| Evidence store | Writes one record per request when all hooks confirm | Deletion log |
| Replay service (added in 1.1) | Re-applies log entries newer than a restore point to a named system | Deletion log, hooks |
| Reappearance check (added in 1.1) | Compares hashed keys of each new ingestion with the log | Deletion log, ingestion |

# Interfaces {#sec-interfaces}

| Operation | Input | Output | Errors |
| :--- | :--- | :--- | :--- |
| `submit` (intake) | Case id, customer number, scope, exceptions, signature | Accepted, with plan id | Invalid signature; duplicate case |
| `delete` (every hook) | Key type, key values, case id | Rows or records deleted, version or timestamp | Unknown key type; system unavailable |
| `verify` (every hook) | Key type, key values | Present or absent | System unavailable |
| `replay` (added in 1.1) | System, restore point | Entries re-applied, count | Hook missing for the system |
| `status` | Case id | State per hook, evidence link when complete | Unknown case |

: Interfaces [@erase-assumptions] {#tbl-interfaces}

Each data product gets its hook from the product template, so a new product cannot publish without
one [@erase-handbook-16-6].

# Information {#sec-information}

| Entity | Attributes | Relations | Persistence |
| :--- | :--- | :--- | :--- |
| Request | Case id, received, deadline, scope, exceptions, state | Has one plan | Orchestrator database |
| Plan | Data sets, key columns, hook per data set | Has many hook calls | Orchestrator database |
| Hook call | System, data set, key type, keyed hash of key, time, result | Belongs to a plan; one log entry | Deletion log |
| Evidence | Case id, hashed customer number, hooks and results, completion time | One per request | Evidence store, six years |

: Information [@erase-handbook-16-6] [@erase-assumptions] {#tbl-information}

No entity holds the customer's identifiers in clear after completion. The log and the evidence keep
a keyed hash, so the reappearance check can compare without revealing [@erase-handbook-16-6].

# Interaction {#sec-interaction}

@fig-lld-interaction shows one request.

```diagram
type: sequence
id: fig-lld-interaction
title: "One erasure request"
participants:
  - {id: po, kind: system, label: "Privacy office tool", external: true}
  - {id: intake, kind: container, label: "Intake and planner"}
  - {id: disp, kind: container, label: "Dispatcher"}
  - {id: hooks, kind: system, label: "Hooks", external: true}
messages:
  - {from: po, to: intake, label: "Verified request"}
  - {from: intake, to: disp, label: "Plan: data sets and keys"}
  - {from: disp, to: hooks, label: "delete, then verify"}
  - {from: hooks, to: disp, label: "Absent", kind: reply}
  - {from: disp, to: po, label: "Evidence", kind: reply}
```

# State Dynamics {#sec-state_dynamics}

| State | Event | Guard | Action | Next state |
| :--- | :--- | :--- | :--- | :--- |
| Received | Planned | Identity resolved | Write plan | Planned |
| Planned | Hooks called | Non-table hooks confirm | Queue table deletes | Waiting for batch |
| Waiting for batch | Daily batch done | All tables confirm | Start verification | Verifying |
| Verifying | All `verify` absent | None | Write evidence | Complete |
| Any | Hook fails three times | None | Page the data set owner | Blocked |
| Blocked | Owner fixes | None | Retry | Previous state |

: Request states [@erase-assumptions] {#tbl-states}

# Algorithms {#sec-algorithms}

**Finding every copy.** The planner starts from the identifier index, which lists each data set
marked as holding personal data with its key column. It then walks lineage downstream from those
data sets and adds any derived table not already listed. Lineage finds what the index misses
[@erase-handbook-16-4].

**Deleting in open tables.** A delete by key first hides the row; old files still hold it until
snapshot expiry removes them. Tables with personal data expire snapshots after seven days, so the
row is physically gone well within the month. Their 35-day recovery window comes from table backups,
which expire on their own schedule [@erase-handbook-16-4] [@erase-handbook-16-6].

**Replaying after a restore (added in 1.1).** The log holds a keyed hash of each deleted key, never
the key itself. The replay service reads the key column of the restored system, computes the same
keyed hash for every row, and matches the result against log entries newer than the restore point.
Each match is deleted through the system's own hook, using the key found in the restored row. The
hashing key sits in the key service; only the orchestrator and the replay service may use it
[@erase-handbook-18-5] [@erase-assumptions].

**Batching.** Table deletes run once a day, at 02:00, for all requests of the day. Rewrites and
clean-up cost about 600 euros a month [@erase-handbook-16-6] [@erase-assumptions].

# Resources {#sec-resources}

| Resource | Limit | Capacity | Concurrency |
| :--- | :--- | :--- | :--- |
| Requests | About 1,100 a year, peaks after campaigns | 50 a day without delay | One plan per request |
| Daily table batch | One run a night | All requests of the day | Tables in parallel, one writer per table |
| Hooks | Each system's own rate | Retries with backoff | Dispatcher limits per system |

: Resources [@erase-handbook-16-6] [@erase-assumptions] {#tbl-resources}

# Error Handling {#sec-error_handling}

| Failure | Detection | Response | Log |
| :--- | :--- | :--- | :--- |
| Hook unavailable | Timeout or error | Retry three times, then block and page the owner | Hook call with error |
| `verify` still finds the person | Present after delete | Repeat delete; block if it persists | Verification result |
| Request near the deadline | Open more than 21 days | Alert to the privacy office and platform lead | Alert |
| Legacy system without interface | Planner marks it manual | One ticket, closed by the owner with a confirmation | Ticket id |
| Erased identifier in a new ingestion (added in 1.1) | Reappearance check | Alert; replay for the source; find the cause | Alert and replay |

: Errors [@erase-handbook-16-6] [@erase-assumptions] {#tbl-errors}

# Configuration {#sec-configuration}

| Parameter | Default | Environments | Effect |
| :--- | :--- | :--- | :--- |
| Snapshot expiry for personal tables | 7 days | All | How long deleted rows stay readable in history |
| Batch time | 02:00 | Production | When table deletes run |
| Retries before block | 3 | All | When an owner is paged |
| Deadline alert | 21 days | Production | When the privacy office is warned |

: Configuration [@erase-handbook-16-6] [@erase-assumptions] {#tbl-config}

# Test Approach {#sec-test_approach}

| Level | What it covers | Tool | Exit criterion |
| :--- | :--- | :--- | :--- |
| Contract | Each hook answers `delete` and `verify` as specified | Contract tests in the product template | Every hook passes before publication |
| Integration | One synthetic customer through all 23 data sets | Staging platform | Absent everywhere after the batch and expiry |
| Audit | 20 erased customers sampled each quarter | Privacy office | 0 present |
| Restore (added in 1.1) | Restored copy of a source before reconnection | Restore runbook | No logged identifier present |

: Tests [@erase-handbook-16-6] [@erase-assumptions] {#tbl-tests}

## The customers who came back (added in 1.1) {#sec-replay}

On Tuesday 23 January 2029, the support desk restored a customer service database after a faulty
upgrade. The upgrade had also corrupted the archived logs, so the last clean point was a backup
from twelve days earlier. The team re-applied the deletion log,
as planned. But the log covered only deletions from the lakehouse and the products, not from the
service database itself, which had its own deletion path [@erase-handbook-16-6] [@erase-assumptions].

Forty-three erased customers reappeared in the service tool. Their records flowed back into the
lakehouse with the next night's ingestion. A data engineer noticed when the orchestrator flagged
identifiers it had already deleted [@erase-handbook-16-6].

The changes in this version:

- The deletion log covers every system with a hook, source systems included (R-05).
- The restore runbook gains a step: re-apply deletions before reconnecting the restored system to pipelines (R-06) [@erase-handbook-18-5].
- A reappearance check alerts when an erased identifier appears in any new ingestion (R-07).

The lesson was that a restore is a time machine, and deletions must be replayed before it rejoins
the present [@erase-handbook-16-6].

# Traceability {#sec-traceability}

<!-- lld-traceability -->
