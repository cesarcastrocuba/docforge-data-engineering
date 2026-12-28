---
title: Nothing failed, everything was late
summary: Four hundred and ten jobs chained by the clock, a Spark job that ran nine hours, three hundred Hadoop jobs and an ETL tool with eleven hundred more. Three documents follow the platform team as it replaces each of them, and show why the worst faults of a batch are the ones that never fail.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
  section: "1.4, 7.3, 7.5, 7.6, 9.3, 9.6, 23.2, 23.6"
---
# Nothing failed, everything was late

This is the brief that the orchestration product of Quillmere Retail Group's data platform works
from. Facts marked *(handbook 9.6)* or similar come from the section of the *Data Engineering
Handbook* named in brackets. Figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is building one cloud lakehouse in place of an on-premises warehouse, a
Hadoop cluster of its online division and three analytical platforms. In September 2027 its new
central data platform team, nine engineers who became 14 within a year, received four products: ingestion, orchestration, storage and the
catalog *(handbook 1.6)*. This case follows the orchestration product from October 2027, when it
inherited the night batch, to May 2030, when the last old tool had been switched off for two months.

## 2. Business context and drivers

- **Morning reports.** Store and commercial managers start the day with reports that must be ready by 06:00 *(handbook 9.6)*.
- **One platform.** The old shared scheduler, the Hadoop cluster and the warehouse's ETL tool are to be switched off *(handbook 9.6, 7.5, 23.6)*.
- **Cost.** The ETL tool's license alone costs about 380,000 euros a year *(handbook 23.6)*.

## 3. Current state

| Area | October 2027 |
| --- | --- |
| Old shared scheduler | About 410 jobs, chained by start times; 96 without an owner in any record *(handbook 1.4, 9.6)* |
| Runs on incomplete data | About two nights a week *(handbook 9.6)* |
| Reports ready by 06:00 | About 85% of days *(handbook 9.6)* |
| Manual reruns | About 40 a month *(handbook 9.6)* |
| Basket-affinity job | About nine hours on 40 machines; often after its 07:00 deadline; about 140,000 euros a year *(handbook 7.6)* |
| Hadoop cluster | 312 jobs *(handbook 7.5)* |
| Warehouse ETL tool | About 1,150 jobs; two specialists, one retiring within two years *(handbook 23.6)* |

## 4. The problem

*How do you move work that nobody fully knows, without moving its failures with it?* A job that
starts at 01:40 because its input "usually" finishes by 01:30 has a dependency that is written
nowhere *(handbook 9.6)*.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Reports on time | Days with morning reports by 06:00 | About 85% | 98% *(target assumed)* |
| Complete inputs | Nights with a run on incomplete data | About 2 a week | At most 1 a quarter *(target assumed)* |
| Less hand work | Manual reruns a month | About 40 | At most 5 *(target assumed)* |
| One scheduler | Old shared scheduler switched off | Running | Within a year *(handbook 9.6)* |
| One engine | Hadoop switched off | Running | 30 September 2028 *(data architecture examples)* |
| One tool | ETL tool switched off | Running | Within 18 months of its start *(handbook 23.6)* |
| Operational sources protected | Incidents caused by data loads in operational systems | Not measured | 0 *(added in May 2028)* |

The last line was added after 18 April 2028.

## 6. Scope

**In scope:** the night batch of the old scheduler, the basket-affinity job, the Hadoop jobs and the
ETL tool's jobs; how they are scheduled, tested and switched off.

**Out of scope:** the move of tables and data from Hadoop and the warehouse into the lakehouse, which
the data architecture examples cover, and the ingestion of sources.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of the data platform | One platform, fewer incidents | Sponsor; approves plans (A) |
| Orchestration product lead | Graphs that reflect the data | Authors the migration plan (R) |
| Domain data engineers | Their jobs keep working | Confirm dependencies, run parallel tests (R) |
| Warehouse operations manager | Picking starts on time | Owns the warehouse management system and its replica (C, veto on load) |
| Product team of the app | Fresh recommendations every morning | Consumer of the basket job (C) |
| Finance controller | Closings reconcile exactly | Signs equivalence of finance jobs (C, veto) |
| Two ETL specialists | Knowledge that leaves with them | Rebuild critical jobs (R) |

## 8. Requirements

1. Move the night batch to dependency-driven orchestration within a year, without disrupting the morning reports.
2. Learn from every incident on the way, including those that harm a system outside the platform.
3. Keep a register of what the moves leave behind, with a cost for each item, and decide what to repay first.

## 9. Constraints

- Dependencies must come from evidence, not memory: owners are missing for 96 jobs *(handbook 1.4, 9.6)*.
- Operational systems may not be slowed by data work *(added in May 2028)*.
- Finance outputs reconcile exactly through any change *(handbook 23.6)*.
- No changes to the morning reports during the two weeks of each domain's parallel run *(assumed)*.

## 10. Assumptions and open questions

The calendar, the domain waves, the principal and interest of the debt items and the details of the
backfill timeline are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **migration plan** from the clock to the graph.
2. A **postmortem** of the backfill that reached the distribution center.
3. A **technical debt register** for what remains after Hadoop and the warehouse.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Migration plan | Requirement 1 | 4 October 2027 | 8 May 2028 |
| Postmortem | Requirement 2 | 2 May 2028 | 2 May 2028 |
| Technical debt register | Requirement 3 | 11 December 2028 | 11 December 2028 |

## Trade-offs accepted

- Dependencies are derived from query logs and confirmed by owners, which took longer than copying start times *(handbook 9.6)*.
- Backfills of operational sources wait for a window outside business hours and run two intervals at a time *(handbook 9.6)*.
- About 600 ETL jobs are translated by coding agents and reviewed by engineers, not rewritten by hand *(handbook 23.6)*.
- Unused jobs are retired after notice, and a few are missed and restored *(handbook 1.4, 23.6)*.

## What happened

- **6 December 2027.** Fifty-five jobs without owners were switched off after 60 days' notice, saving about 7% of compute *(handbook 1.4)*.
- **January 2028.** The basket-affinity job went from about nine hours to 50 minutes after the team found one heavy key *(handbook 7.6)*.
- **18 April 2028.** A backfill of 90 days started 90 queries at once on a replica of the warehouse management database. Picking in the distribution center started 40 minutes late, and about 300 store deliveries left late *(handbook 9.6; date assumed)*.
- **19 June 2028.** A template upgrade reset the basket job's salt count to one. The job ran seven hours for four nights without failing *(handbook 7.6; date assumed)*.
- **21 August 2028.** The old scheduler was switched off in month eleven. Reports were ready by 06:00 on about 98% of days *(handbook 9.6; date assumed)*.
- **30 September 2028.** Hadoop was switched off. Of its 312 jobs, 121 had no consumer, 140 became SQL models and 51 Spark jobs *(handbook 7.5; date from the data architecture examples)*.
- **24 March 2030.** The ETL tool was switched off on a Sunday in the sixteenth month. On Monday no consumer noticed *(handbook 23.6; date assumed)*.
- **May 2030.** A partner reported that an annual rebate file had not arrived. Its job ran at the end of May, and the partner collected each file only the following May. At the job's wave usage check in mid-May 2029, the last read of its output was just over twelve months old, so it had been retired as unused. It was rebuilt from the archived metadata in two days, and the file arrived a week late *(handbook 23.6; dates assumed)*.

## Provenance

The facts come from Sections 1.4, 1.6, 7.3, 7.5, 7.6, 9.3, 9.6, 23.2 and 23.6 of the *Data
Engineering Handbook*. The Hadoop switch-off on 30 September 2028 and the switch-off of the warehouse
on 31 October 2028 follow the data architecture examples.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data center](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Data architecture cases*: [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html)
