# Technical Debt Register: The Data Platform after Hadoop

*What the move from the clock to the graph left behind, and the tool that costs more each month than everything else together*

2028-12-11
<a id="sec-context"></a>

# Context and Scope

In 2028 the platform switched off three old systems: the shared scheduler in August, the Hadoop cluster on 30 September and the on-premises warehouse on 31 October [1]. The night batch now runs as 64 graphs. Reports are ready by 06:00 on about 98% of days, and nights on incomplete data have fallen from about two a week to about one a quarter [2]. Of Hadoop's 412 jobs, 252 had no consumer and were retired, 109 became SQL models and 51 became Spark jobs [3].

The moves were made under dates, and dates make debt. This register records what we left behind, so that it is repaid on purpose and not found in the next incident.

**How items were found.** Seven come from postmortems and incident reviews of 2028. One comes from the Hadoop switch-off. One, the ETL tool, has been known for years. We keep three repaid items in the register, because they show how this kind of debt arises.

**How we price it.** Principal is the effort to repay an item now, and interest the extra effort it costs each month while it stays. Both are estimated in engineer-days by the team that owns the item [1]. The ETL tool's license is converted at 700 euros per engineer-day, so that money and work compete on one scale [1].

This document follows [Philippe Kruchten, Robert Nord and Ipek Ozkaya, Managing Technical Debt: Reducing Friction in Software Development (2019)](https://www.sei.cmu.edu/library/managing-technical-debt-reducing-friction-in-software-development), Zengyang Li, Paris Avgeriou and Peng Liang, A systematic mapping study on technical debt and its management, Journal of Systems and Software 101 (2015) and [Martin Fowler, Technical Debt Quadrant (2009)](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-summary"></a>

# Debt Summary

One item outweighs the rest. The ETL tool costs about 45 engineer-days a month in license and servers alone, more than all other open interest together [4] [1]. Its retirement started on 4 December 2028.

The other items are small in principal and share one cause: **work that does not fail when it goes wrong.** A job that loses its tuning runs late. A backfill without a limit slows someone else's system. A retry restarts what a person stopped. None of them turns red.

<a id="tbl-debt-summary"></a>**Table 1.** Open technical debt by type

| Debt type | Open items | Principal (engineer-days) | Interest (engineer-days per month) |
| :--- | ---: | ---: | ---: |
| Architectural | 1 | 1300 | 45 |
| Design | 1 | 6 | 1 |
| Code | 2 | 38 | 5 |
| Infrastructure | 2 | 33 | 5 |
| **Total** | **6** | **1377** | **56** |

<a id="tbl-debt-quadrant"></a>**Table 2.** Technical debt quadrant (Fowler)

|  | Reckless | Prudent |
| :--- | :--- | :--- |
| **Deliberate** |   | TD-01, TD-06 |
| **Inadvertent** | TD-02, TD-05 | TD-03, TD-04, TD-07, TD-08, TD-09 |

<a id="sec-register"></a>

# Debt Register

<a id="tbl-debt-register"></a>**Table 3.** Technical debt register (principal and interest in engineer-days)

| ID | Name | Type | Principal | Interest per month | Status |
| :--- | :--- | :--- | ---: | ---: | :--- |
| TD-01 | Warehouse ETL tool still running 1,150 jobs | Architectural | 1300 | 45 | In progress |
| TD-03 | Jobs that only finish late have no alert | Infrastructure | 25 | 4 | In progress |
| TD-06 | Settings copied into the 51 Spark jobs rewritten from Hadoop | Code | 20 | 3 | Open |
| TD-02 | Settings that live in configuration but belong in code | Code | 18 | 2 | In progress |
| TD-05 | Shared service account names on operational sources | Infrastructure | 8 | 1 | In progress |
| TD-04 | Retries restart tasks that a person stopped | Design | 6 | 1 | Open |
| TD-08 | Shared date and currency library without an owner | Code | 10 | 0 | Repaid |
| TD-07 | Template upgrades replaced job settings | Build | 5 | 0 | Repaid |
| TD-09 | Jobs on old versions of the shared crypto library | Versioning | 4 | 0 | Repaid |

<a id="sec-items"></a>

# Technical Debt Items

## TD-01: Warehouse ETL tool still running 1,150 jobs

<a id="tbl-debt-td-01"></a>**Table 4.** Technical debt item TD-01

| Field | Content |
| :--- | :--- |
| Name | Warehouse ETL tool still running 1,150 jobs |
| Description | The warehouse was switched off on 31 October 2028, but its ETL tool still feeds finance closings, partner exports, some lakehouse tables and a few reports. Two specialists know it; one plans to retire within two years. |
| Consequences | About 380,000 euros a year in license plus servers; business rules locked in graphical mappings that only two people can read; a second scheduler beside the orchestrator. |
| Remediation approach | Inventory from the metadata export joined with lineage and access logs; retire jobs without read outputs after notice; freeze new jobs; translate the rest into transformation models, with agents for drafts and engineers for review; rebuild finance closings by hand; parallel runs with signed equivalence. |
| Reporter / assignee | Head of the data platform / ETL retirement team |
| Principal / interest | 1300 engineer-days / 45 engineer-days per month |

## TD-03: Jobs that only finish late have no alert

<a id="tbl-debt-td-03"></a>**Table 5.** Technical debt item TD-03

| Field | Content |
| :--- | :--- |
| Name | Jobs that only finish late have no alert |
| Description | Of about 900 scheduled pipelines, about 110 feed a consumer with a deadline; 31 have an alert on runtime or on the age of their output. |
| Consequences | A job that slows down without failing leaves consumers on old data with no signal; the app showed yesterday's recommendations for four days in June. |
| Remediation approach | Runtime alert at twice the median for every pipeline with a deadline, and a freshness signal shown to the consumer, as the app now shows the age of its recommendations. |
| Reporter / assignee | Orchestration product lead / Orchestration product team |
| Principal / interest | 25 engineer-days / 4 engineer-days per month |

## TD-06: Settings copied into the 51 Spark jobs rewritten from Hadoop

<a id="tbl-debt-td-06"></a>**Table 6.** Technical debt item TD-06

| Field | Content |
| :--- | :--- |
| Name | Settings copied into the 51 Spark jobs rewritten from Hadoop |
| Description | To meet the Hadoop switch-off on 30 September 2028, the 51 jobs rewritten for Spark kept memory and partition settings copied from their Hadoop versions. The head of the data platform accepted this on 4 September 2028, to keep the switch-off date, on condition that the settings are removed by June 2029. |
| Consequences | Adaptive execution is often overridden by fixed partition counts; runtimes and costs are higher than needed; the basket job improved by 20 minutes when its copied settings were removed. |
| Remediation approach | Remove copied settings job by job, with a runtime and cost comparison in the pull request. |
| Reporter / assignee | Supply chain data engineers / Domain data engineers |
| Principal / interest | 20 engineer-days / 3 engineer-days per month |

## TD-02: Settings that live in configuration but belong in code

<a id="tbl-debt-td-02"></a>**Table 7.** Technical debt item TD-02

| Field | Content |
| :--- | :--- |
| Name | Settings that live in configuration but belong in code |
| Description | The basket job read its salt count from configuration and used a default of one when the value was missing. Twenty-three other Spark jobs read tuning values that change their results or their runtime the same way. |
| Consequences | A configuration change outside the job's repository can silently remove a fix; in June 2028 the basket job ran seven hours for four nights. |
| Remediation approach | Move every value that a job's correctness or skew handling depends on into code with a test; keep only environment values in configuration. |
| Reporter / assignee | Commerce data engineers / Domain data engineers |
| Principal / interest | 18 engineer-days / 2 engineer-days per month |

## TD-05: Shared service account names on operational sources

<a id="tbl-debt-td-05"></a>**Table 8.** Technical debt item TD-05

| Field | Content |
| :--- | :--- |
| Name | Shared service account names on operational sources |
| Description | Graphs that read operational databases share a few generically named service accounts. |
| Consequences | Source owners cannot tell which graph is loading their system; on 18 April the trace stopped at a generic account. |
| Remediation approach | One service account per graph and source, named after the graph. |
| Reporter / assignee | Orchestration product lead / Orchestration product team |
| Principal / interest | 8 engineer-days / 1 engineer-days per month |

## TD-04: Retries restart tasks that a person stopped

<a id="tbl-debt-td-04"></a>**Table 9.** Technical debt item TD-04

| Field | Content |
| :--- | :--- |
| Name | Retries restart tasks that a person stopped |
| Description | The retry policy treats a killed session like a transient failure. On 18 April 2028 it restarted 14 backfill intervals that the warehouse team had just stopped. |
| Consequences | An operator of another system cannot stop our load with one action; incidents last longer. |
| Remediation approach | Classify a session killed by the source as permanent; add a stop switch per source pool that source owners can use. |
| Reporter / assignee | Warehouse operations manager / Orchestration product team |
| Principal / interest | 6 engineer-days / 1 engineer-days per month |

## TD-08: Shared date and currency library without an owner

<a id="tbl-debt-td-08"></a>**Table 10.** Technical debt item TD-08

| Field | Content |
| :--- | :--- |
| Name | Shared date and currency library without an owner |
| Description | A library written by a platform engineer in the first month as a convenience was used by every domain and owned by nobody. |
| Consequences | A change shifted the exchange-rate date by one day; Swiss margin figures were wrong in four weekly reports, and finding who could approve a ten-minute fix took two days. |
| Remediation approach | The library became a fifth platform product with an owner, tests and a changelog; any code imported by more than one domain is a platform product or copied. |
| Reporter / assignee | Finance controller / Platform team |
| Principal / interest | 10 engineer-days / 0 engineer-days per month |

## TD-07: Template upgrades replaced job settings

<a id="tbl-debt-td-07"></a>**Table 11.** Technical debt item TD-07

| Field | Content |
| :--- | :--- |
| Name | Template upgrades replaced job settings |
| Description | Upgrading the shared job template replaced each job's custom configuration file with the template's default. |
| Consequences | The basket job lost its salt count in June 2028. |
| Remediation approach | Template upgrades merge settings instead of replacing them, and every change of defaults is announced. |
| Reporter / assignee | Commerce data engineers / Platform team |
| Principal / interest | 5 engineer-days / 0 engineer-days per month |

## TD-09: Jobs on old versions of the shared crypto library

<a id="tbl-debt-td-09"></a>**Table 12.** Technical debt item TD-09

| Field | Content |
| :--- | :--- |
| Name | Jobs on old versions of the shared crypto library |
| Description | Twelve jobs ran library versions from before the library stopped keeping wrapped keys in checkpoints; one of them stopped on 29 October 2028 when old key versions were disabled. |
| Consequences | A key rotation can stop a job that still holds an old key. |
| Remediation approach | The deployment pipeline rejects library versions below a minimum; the rotation runbook lists running jobs and their versions first. |
| Reporter / assignee | Storage product lead / Platform team |
| Principal / interest | 4 engineer-days / 0 engineer-days per month |

<a id="sec-basket"></a>

## The job that ran seven hours without failing

TD-02, TD-03, TD-06 and TD-07 come from one job. Every night the basket-affinity job computes which products are bought together, per store, over 13 weeks. It ran about nine hours on 40 machines and often finished after its 07:00 deadline [5]. In January 2028 the stage view showed one task doing most of the work. The online channel was a single "store" with about 28% of all lines, and the pair builder, which needs whole receipts, grouped lines by store and so put almost all online data into one task [5].

<a id="tbl-basket"></a>**Table 13.** The basket job in January 2028 [5]

| Change | Effect on runtime |
| :--- | :--- |
| Filter lines to products sold at least 20 times in the period | 9 h to 6 h 40 min |
| Salt the online store's rows over 64 groups by receipt hash, keeping each receipt whole | 6 h 40 min to 1 h 30 min |
| Broadcast the small product filter table | 1 h 30 min to 1 h 10 min |
| Enable adaptive execution, remove copied settings | 1 h 10 min to 50 min |

The job now runs in 50 minutes on 20 machines, and its compute cost fell from about 140,000 to about 7,000 euros a year [5].

On 19 June 2028 it was back at seven hours. A platform engineer had upgraded the shared job template, and the upgrade replaced the job's configuration file with the template's. The salt count was read from configuration, and the code used a default of one: no salting at all. Adaptive execution could not help, because the stage grouped whole stores for a function over each group, a case it does not split [5] [1]. For four nights recommendations were late. Nothing alerted, because nothing failed [5].

<a id="fig-basket"></a>

![The shared job template is upgraded and replaces the basket job's configuration file. The job reads its salt count from configuration and falls back to a default of one. One task again receives almost all online rows. The job finishes late but succeeds, and the app keeps showing the previous day's recommendations.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: How a template upgrade undid a fix without touching the job's code

The team moved the salt count into code, added a test that runs the job on a sample with one heavy key and checks the largest task input, and gave the job a runtime alert at twice its median. The app now shows the product team how old its recommendations are [5]. TD-02 and TD-03 carry the same repair to the other jobs.

<a id="sec-repayment"></a>

# Repayment Plan

<a id="tbl-repayment"></a>**Table 14.** Repayment [4] [1]

| Items | Approach | When |
| :--- | :--- | :--- |
| TD-01 | Retirement program with four engineers and the two specialists part time; finance outputs in parallel through two month-end closings | December 2028 to the switch-off, target May 2030 |
| TD-03 | One runtime alert at twice the median, generated from each pipeline's history; consumers see the age of their data | By February 2029 |
| TD-04, TD-05 | Orchestration product backlog, before the next large backfill on an operational source | By January 2029 |
| TD-02, TD-06 | Each domain repays its own jobs from 15% of its capacity, highest runtime first | By June 2029 |

**TD-01 in more detail.** The chief data officer has set 18 months as the goal [4]. We considered three paths.

<a id="tbl-etl"></a>**Table 15.** Paths for the ETL tool [4]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Upgrade the tool and keep it | No migration | Rejected: license and skills risk remain |
| Rebuild all jobs by hand on the lakehouse | Clean result | Rejected: estimated at three years |
| Inventory, retire unused, translate with agents and converters, rebuild critical jobs | Finite and fast | Chosen |

The inventory joins the tool's metadata export with lineage and access logs. A job without a read output in a year is retired after notice. A freeze stops new jobs from the first week, so the count only shrinks [6]. Coding agents draft translations of the exported mappings, and an engineer reviews each one. Every migrated job runs in parallel for at least a month, with an equivalence check signed by its owner [4].

<a id="sec-governance"></a>

# Governance and Review

The head of the data platform reviews the register monthly with the domain leads. New items come from every postmortem: its action list names the debt it found. An item older than two quarters without progress goes to the chief data officer's quarterly review [1].

The open items other than TD-01 hold 77 engineer-days of principal and cost about 11 engineer-days a month. Repaid together they would pay for themselves in about seven months. That is not the argument for repaying them. The argument is that each of them has already caused an incident once.

# References

1. DocForge data engineering examples (2026). *Nothing failed, everything was late: illustrative assumptions (cases/night-batch/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.6: Worked Example — Untangling the Night Batch*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 7.5: Hadoop Workloads Today*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch07-distributed-processing-spark-hadoop.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 23.6: Worked Example — Retiring the Old ETL Tool*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch23-evolving-data-platforms.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 7.6: Worked Example — A Job that Took Nine Hours*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch07-distributed-processing-spark-hadoop.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 23.2: Retiring Legacy ETL*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch23-evolving-data-platforms.qmd
