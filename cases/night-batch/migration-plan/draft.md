# Migration Plan: From the Clock to the Graph

*The night batch of 410 jobs moved to data dependencies, and the limits that a backfill taught us*

2028-05-08
<a id="sec-context_and_scope"></a>

# Context and Scope

Our old shared scheduler runs about 410 jobs every night. They are chained by start times: a job starts at 01:40 because its input "usually" finishes by 01:30. Nobody has a complete map of the dependencies. About twice a week a late job makes a later one run on incomplete data, and reports show wrong numbers until someone notices and reruns by hand [1].

This plan moves every job to the new orchestrator within a year, without disrupting the morning reports [1]. **In scope** are the 410 jobs and the old scheduler. **Out of scope** are the ingestion of sources, the Hadoop jobs and the warehouse's ETL tool, which have plans of their own.

We weighed three approaches.

<a id="tbl-approaches"></a>**Table 1.** Approaches to the move [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Copy the jobs with their start times | Fast, no analysis | Rejected: would preserve the failures |
| Recreate dependencies from interviews with job owners | Uses people's knowledge | Rejected as the only source: owners missing for 96 jobs |
| Derive dependencies from the tables each job reads and writes, confirm with owners | Objective and complete | Chosen |

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 2.** The night batch before the move [2] [1]

| Measure | October 2027 |
| :--- | ---: |
| Jobs on the old scheduler | About 410 |
| Jobs without an owner in any record | 96 |
| Nights with a run on incomplete data | About 2 a week |
| Morning reports ready by 06:00 | About 85% of days |
| Manual reruns a month | About 40 |
| Time to rerun a past day | Hours, by hand |

<a id="sec-target"></a>

# Target

Each job becomes a task in a graph. A task starts when the data it reads is complete, not when the clock says so [3]. Graphs depend on published data of other graphs, never on another team's internal task, so that a refactoring in one domain does not break another [4].

<a id="fig-target"></a>

![Query logs show which tables each job reads and writes. From them a dependency graph is built and confirmed by owners. Jobs without consumers are retired. The rest become graphs in the orchestrator, which starts each task when its input data is complete and writes a run history.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: From jobs chained by the clock to graphs with data dependencies

**Failure handling.** Retries are classified: transient failures retry with exponential backoff and jitter, permanent ones go to the owner at once. Every task has a timeout. A failure alert names the owner and the data set [5]. Rerunning a past day is one command [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 3.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| NB-01 | 55 jobs without owner after 60 days' notice | Retire | 1 | Low | Orchestration product lead | Switched off; about 7% of compute saved | — |
| NB-02 | Dependency graph from query logs: 410 jobs, 1,180 dependencies | Refactor | 1 | High | Orchestration product lead | Every dependency confirmed by an owner or retired with its job | — |
| NB-03 | Platform and reference data: calendars, stores, products (6 graphs) | Refactor | 1 | Medium | Orchestration product lead | Data-dependency triggers; parallel run two weeks | NB-02 |
| NB-04 | Finance: sales and cost facts, closing extracts (12 graphs) | Refactor | 2 | High | Finance data engineers | Outputs equal to the cent for two weeks; signed by the finance controller | NB-03 |
| NB-08 | Basket-affinity job | Refactor | 2 | High | Commerce data engineers | Finished before 07:00 every night | NB-03 |
| NB-05 | Merchandising: prices, promotions, assortment (11 graphs) | Refactor | 3 | Medium | Merchandising data engineers | Outputs equal for two weeks | NB-03 |
| NB-06 | Supply chain: stock snapshots, replenishment, warehouse extracts (17 graphs) | Refactor | 4 | High | Supply chain data engineers | Outputs equal for two weeks; source pools agreed with the warehouse team (added in 1.1) | NB-03 |
| NB-07 | Commerce: web shop, loyalty, marketing (18 graphs) | Refactor | 5 | Medium | Commerce data engineers | Outputs equal for two weeks | NB-03 |
| NB-09 | Old shared scheduler | Retire | 5 | Low | Head of the data platform | Switched off in month eleven | NB-04, NB-05, NB-06, NB-07 |

<a id="tbl-migration-strategies"></a>**Table 4.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 2 | 22.2% |
| Retain | 0 | 0.0% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 0 | 0.0% |
| Refactor | 7 | 77.8% |
| **Total** | **9** | **100.0%** |

**Owners first.** The 96 jobs without owners received a sixty-day notice in their alert channels. Jobs that found no owner by 6 December 2027 are switched off. We expect to miss one or two and to restore them within a day [2].

**The basket-affinity job has its own line.** It runs about nine hours on 40 machines and often finishes after its 07:00 deadline. Doubling the cluster was tested and did not help [6]. It is diagnosed before it moves.

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | NB-01 — 55 jobs without owner after 60 days' notice; NB-02 — Dependency graph from query logs: 410 jobs, 1,180 dependencies; NB-03 — Platform and reference data: calendars, stores, products (6 graphs) | 3 |
| 2 | NB-04 — Finance: sales and cost facts, closing extracts (12 graphs); NB-08 — Basket-affinity job | 2 |
| 3 | NB-05 — Merchandising: prices, promotions, assortment (11 graphs) | 1 |
| 4 | NB-06 — Supply chain: stock snapshots, replenishment, warehouse extracts (17 graphs) | 1 |
| 5 | NB-07 — Commerce: web shop, loyalty, marketing (18 graphs); NB-09 — Old shared scheduler | 2 |

<a id="tbl-waves"></a>**Table 6.** Waves; 64 graphs, about 300 engineer-days and ten months from the handbook [1], the split by wave assumed [7]

| Wave | Dates | Graphs | Engineer-days |
| :--- | :--- | ---: | ---: |
| 1 Owners, dependency graph, platform and reference data | October to November 2027 | 6 | 80 |
| 2 Finance, basket-affinity job | December 2027 to January 2028 | 12 | 60 |
| 3 Merchandising | February to March 2028 | 11 | 45 |
| 4 Supply chain | April to May 2028 | 17 | 60 |
| 5 Commerce | June to July 2028; switch-off 21 August | 18 | 55 |
| **All** | **Ten months, scheduler off in month eleven** | **64** | **300** |

Finance moves before the busy merchandising graphs and well before the year-end close of September, so that two monthly closings run on the new orchestrator before the close [7].

<a id="sec-dependencies"></a>

# Dependencies

- **Query logs** of the warehouse and the lakehouse for 90 days, read with the platform's audit role.
- **Owners' time:** half a day per graph to confirm dependencies.
- **The ingestion move** of the same year: graphs that read a source wait until that source has landed on the new framework.
- **Operational sources (added in 1.1):** every graph that reads an operational database, or a replica of one, has a pool agreed with the source owner before its first run.

<a id="sec-cutover"></a>

# Cutover

A domain's graphs run in parallel with the old jobs for two weeks. Their outputs are compared table by table each morning. The domain switches when ten consecutive comparisons are equal, or each difference is explained and accepted by the owner [1] [7]. The old jobs are disabled the next day and deleted a month later.

<a id="sec-rollback"></a>

# Rollback

Until the old jobs are deleted, a domain returns by disabling its graphs and enabling the old jobs. The run history records which outputs the graphs wrote, so they can be overwritten by a rerun of the old job for the same day.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

The move is accepted when the old scheduler has been off for a month and:

<a id="tbl-acceptance"></a>**Table 7.** Acceptance [7]

| Measure | Target |
| :--- | :--- |
| Nights with a run on incomplete data | At most one a quarter |
| Morning reports ready by 06:00 | 98% of days |
| Manual reruns a month | At most 5 |
| Time to rerun a past day | One command |
| Incidents caused by our loads in an operational system (added in 1.1) | 0 |

<a id="sec-decommissioning"></a>

# Decommissioning

The old scheduler is switched off in month eleven, after the commerce wave has run alone for two weeks. Its job definitions are exported to the archive. Its servers are removed in the following month.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks [4] [7]

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A dependency that no query log shows, such as a file copied by a script | A graph runs too early | Owners confirm each graph; parallel run compares outputs |
| A job retired as unused is needed quarterly or yearly | A report is missing | Sixty-day notice; restore within a day |
| The orchestrator starts too much at once | The night competes with itself (in 1.1: and with operational systems) | Pools and concurrency limits per graph and per source |
| Backfills read "now" or depend on yesterday's state | Wrong periods or duplicates | A pipeline is not finished until it has been backfilled successfully |

<a id="sec-limits"></a>

## Limits for operational sources (added in 1.1)

On Tuesday 18 April 2028, in month seven, a backfill of 90 days for a new stock snapshot graph started all 90 intervals at once on a replica of the warehouse management database. Picking in the distribution center started 40 minutes late, and about 300 store deliveries left late [1]. The postmortem of 2 May gives the causes. The plan had named the risk in its third line and given it the right response. It had not said who sets the limits, and for which sources.

<a id="tbl-limits"></a>**Table 9.** Rules added after 18 April [1] [7]

| Rule | Applies to | Since |
| :--- | :--- | :--- |
| Every graph that reads an operational source uses a pool for that source, with a small number of slots agreed with its owner | All graphs; 23 pools defined by 8 May | 25 April 2028 |
| Backfills have a default concurrency of two and require a reason in the run history | All backfills | 25 April 2028 |
| Backfills of operational sources need a window outside business hours and a note in the source owner's channel | Operational sources | 25 April 2028 |
| The warehouse team reviews graphs that read its systems before their first run | Supply chain wave | This version |

The margin model's backfill in March had already been run this way, eight weekly intervals at a time on weekends, and nobody noticed it [4]. The difference was not skill. It was a plan that had made the safe way a choice instead of the default.

<a id="sec-communication"></a>

# Communication

- Each domain receives the date of its parallel run four weeks ahead.
- The morning comparison is posted to the domain's channel during its two weeks.
- A monthly note shows waves, nights on incomplete data and reports by 06:00.
- Owners of operational systems are told which graphs read their systems and through which pool (added in 1.1).

**State on 8 May 2028 (added in 1.1).** Waves 1 to 3 are complete, and the supply chain wave has moved 9 of its 17 graphs. Nights on incomplete data have fallen to about one a month, and reports were ready by 06:00 on 94% of days in April [7]. The basket-affinity job has run in about 50 minutes since January [6].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.6: Worked Example — Untangling the Night Batch*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 1.4: Roles and Team Topologies*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch01-data-engineering-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.1: Directed Graphs and Schedulers*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.3: Dependencies and Backfills*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.4: Failure Handling and Retries*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 7.6: Worked Example — A Job that Took Nine Hours*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch07-distributed-processing-spark-hadoop.qmd
7. DocForge data engineering examples (2026). *Nothing failed, everything was late: illustrative assumptions (cases/night-batch/assumptions.yaml)*.
