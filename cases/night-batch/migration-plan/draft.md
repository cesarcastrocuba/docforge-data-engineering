---
title: "Migration Plan: From the Clock to the Graph"
subtitle: "The night batch of 410 jobs moved to data dependencies, and the limits that a backfill taught us"
doc_type: "migration-plan"
program: "Orchestration move 2027-2028 of the central data platform"
version: "1.1.0"
status: "Approved"
owner: "Orchestration product lead"
start: "2027-10-04"
end: "2028-08-21"
language: "en"
date: "2028-05-08"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Orchestration product lead"
  reviewers:
    - "Domain data engineers of the four domains"
    - "Finance controller"
    - "Warehouse operations manager (version 1.1)"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2027-10-04"
      author: "Orchestration product lead"
      changes: "Plan for the old scheduler's 410 jobs: dependencies from query logs, five waves by domain, parallel runs, switch-off within a year"
    - version: "1.1.0"
      date: "2028-05-08"
      author: "Orchestration product lead"
      changes: "After the backfill of 18 April 2028: pools for operational sources, backfill rules, the warehouse team as reviewer, state of waves 1 to 3. Sections marked \"added in 1.1\" are new; the rest stands as approved in October 2027"
---

# Context and Scope {#sec-context_and_scope}

Our old shared scheduler runs about 410 jobs every night. They are chained by start times: a job starts at 01:40 because its input "usually" finishes by 01:30. Nobody has a complete map of the dependencies. About twice a week a late job makes a later one run on incomplete data, and reports show wrong numbers until someone notices and reruns by hand [@night-handbook-9-6].

This plan moves every job to the new orchestrator within a year, without disrupting the morning reports [@night-handbook-9-6]. **In scope** are the 410 jobs and the old scheduler. **Out of scope** are the ingestion of sources, the Hadoop jobs and the warehouse's ETL tool, which have plans of their own.

We weighed three approaches.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Copy the jobs with their start times | Fast, no analysis | Rejected: would preserve the failures |
| Recreate dependencies from interviews with job owners | Uses people's knowledge | Rejected as the only source: owners missing for 96 jobs |
| Derive dependencies from the tables each job reads and writes, confirm with owners | Objective and complete | Chosen |

: Approaches to the move [@night-handbook-9-6] {#tbl-approaches}

<!-- standards -->

# Baseline {#sec-baseline}

| Measure | October 2027 |
| :--- | ---: |
| Jobs on the old scheduler | About 410 |
| Jobs without an owner in any record | 96 |
| Nights with a run on incomplete data | About 2 a week |
| Morning reports ready by 06:00 | About 85% of days |
| Manual reruns a month | About 40 |
| Time to rerun a past day | Hours, by hand |

: The night batch before the move [@night-handbook-1-4] [@night-handbook-9-6] {#tbl-baseline}

# Target {#sec-target}

Each job becomes a task in a graph. A task starts when the data it reads is complete, not when the clock says so [@night-handbook-9-1]. Graphs depend on published data of other graphs, never on another team's internal task, so that a refactoring in one domain does not break another [@night-handbook-9-3].

```diagram
type: dataflow
id: fig-target
orientation: portrait
title: "From jobs chained by the clock to graphs with data dependencies"
alt: "Query logs show which tables each job reads and writes. From them a dependency graph is built and confirmed by owners. Jobs without consumers are retired. The rest become graphs in the orchestrator, which starts each task when its input data is complete and writes a run history."
elements:
  - {id: logs, kind: store, label: "Query logs: reads and writes", at: [0, 0]}
  - {id: derive, kind: process, label: "1. Derive dependencies", at: [1, 0]}
  - {id: owners, kind: external, label: "Job owners", at: [1, 1]}
  - {id: graphs, kind: store, label: "64 graphs, about 300 tasks", at: [2, 0]}
  - {id: orch, kind: process, label: "2. Orchestrator: start on complete data", at: [3, 0]}
  - {id: hist, kind: store, label: "Run history with reasons", at: [3, 1]}
relations:
  - {from: logs, to: derive, label: "Tables per job"}
  - {from: owners, to: derive, label: "Confirm or retire"}
  - {from: derive, to: graphs, label: "1,180 dependencies"}
  - {from: graphs, to: orch, label: "Deploy"}
  - {from: orch, to: hist, label: "Runs, reruns, backfills"}
```

**Failure handling.** Retries are classified: transient failures retry with exponential backoff and jitter, permanent ones go to the owner at once. Every task has a timeout. A failure alert names the owner and the data set [@night-handbook-9-4]. Rerunning a past day is one command [@night-handbook-9-6].

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

**Owners first.** The 96 jobs without owners received a sixty-day notice in their alert channels. Jobs that found no owner by 6 December 2027 are switched off. We expect to miss one or two and to restore them within a day [@night-handbook-1-4].

**The basket-affinity job has its own line.** It runs about nine hours on 40 machines and often finishes after its 07:00 deadline. Doubling the cluster was tested and did not help [@night-handbook-7-6]. It is diagnosed before it moves.

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

| Wave | Dates | Graphs | Engineer-days |
| :--- | :--- | ---: | ---: |
| 1 Owners, dependency graph, platform and reference data | October to November 2027 | 6 | 80 |
| 2 Finance, basket-affinity job | December 2027 to January 2028 | 12 | 60 |
| 3 Merchandising | February to March 2028 | 11 | 45 |
| 4 Supply chain | April to May 2028 | 17 | 60 |
| 5 Commerce | June to July 2028; switch-off 21 August | 18 | 55 |
| **All** | **Ten months, scheduler off in month eleven** | **64** | **300** |

: Waves; 64 graphs, about 300 engineer-days and ten months from the handbook [@night-handbook-9-6], the split by wave assumed [@night-assumptions] {#tbl-waves}

Finance moves before the busy merchandising graphs and well before the year-end close of September, so that two monthly closings run on the new orchestrator before the close [@night-assumptions].

# Dependencies {#sec-dependencies}

- **Query logs** of the warehouse and the lakehouse for 90 days, read with the platform's audit role.
- **Owners' time:** half a day per graph to confirm dependencies.
- **The ingestion move** of the same year: graphs that read a source wait until that source has landed on the new framework.
- **Operational sources (added in 1.1):** every graph that reads an operational database, or a replica of one, has a pool agreed with the source owner before its first run.

# Cutover {#sec-cutover}

A domain's graphs run in parallel with the old jobs for two weeks. Their outputs are compared table by table each morning. The domain switches when ten consecutive comparisons are equal, or each difference is explained and accepted by the owner [@night-handbook-9-6] [@night-assumptions]. The old jobs are disabled the next day and deleted a month later.

# Rollback {#sec-rollback}

Until the old jobs are deleted, a domain returns by disabling its graphs and enabling the old jobs. The run history records which outputs the graphs wrote, so they can be overwritten by a rerun of the old job for the same day.

# Validation and Acceptance {#sec-validation_and_acceptance}

The move is accepted when the old scheduler has been off for a month and:

| Measure | Target |
| :--- | :--- |
| Nights with a run on incomplete data | At most one a quarter |
| Morning reports ready by 06:00 | 98% of days |
| Manual reruns a month | At most 5 |
| Time to rerun a past day | One command |
| Incidents caused by our loads in an operational system (added in 1.1) | 0 |

: Acceptance [@night-assumptions] {#tbl-acceptance}

# Decommissioning {#sec-decommissioning}

The old scheduler is switched off in month eleven, after the commerce wave has run alone for two weeks. Its job definitions are exported to the archive. Its servers are removed in the following month.

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A dependency that no query log shows, such as a file copied by a script | A graph runs too early | Owners confirm each graph; parallel run compares outputs |
| A job retired as unused is needed quarterly or yearly | A report is missing | Sixty-day notice; restore within a day |
| The orchestrator starts too much at once | The night competes with itself (in 1.1: and with operational systems) | Pools and concurrency limits per graph and per source |
| Backfills read "now" or depend on yesterday's state | Wrong periods or duplicates | A pipeline is not finished until it has been backfilled successfully |

: Risks [@night-handbook-9-3] [@night-assumptions] {#tbl-risks}

## Limits for operational sources (added in 1.1) {#sec-limits}

On Tuesday 18 April 2028, in month seven, a backfill of 90 days for a new stock snapshot graph started all 90 intervals at once on a replica of the warehouse management database. Picking in the distribution center started 40 minutes late, and about 300 store deliveries left late [@night-handbook-9-6]. The postmortem of 2 May gives the causes. The plan had named the risk in its third line and given it the right response. It had not said who sets the limits, and for which sources.

| Rule | Applies to | Since |
| :--- | :--- | :--- |
| Every graph that reads an operational source uses a pool for that source, with a small number of slots agreed with its owner | All graphs; 23 pools defined by 8 May | 25 April 2028 |
| Backfills have a default concurrency of two and require a reason in the run history | All backfills | 25 April 2028 |
| Backfills of operational sources need a window outside business hours and a note in the source owner's channel | Operational sources | 25 April 2028 |
| The warehouse team reviews graphs that read its systems before their first run | Supply chain wave | This version |

: Rules added after 18 April [@night-handbook-9-6] [@night-assumptions] {#tbl-limits}

The margin model's backfill in March had already been run this way, eight weekly intervals at a time on weekends, and nobody noticed it [@night-handbook-9-3]. The difference was not skill. It was a plan that had made the safe way a choice instead of the default.

# Communication {#sec-communication}

- Each domain receives the date of its parallel run four weeks ahead.
- The morning comparison is posted to the domain's channel during its two weeks.
- A monthly note shows waves, nights on incomplete data and reports by 06:00.
- Owners of operational systems are told which graphs read their systems and through which pool (added in 1.1).

**State on 8 May 2028 (added in 1.1).** Waves 1 to 3 are complete, and the supply chain wave has moved 9 of its 17 graphs. Nights on incomplete data have fallen to about one a month, and reports were ready by 06:00 on 94% of days in April [@night-assumptions]. The basket-affinity job has run in about 50 minutes since January [@night-handbook-7-6].
