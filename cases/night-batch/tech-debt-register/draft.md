---
title: "Technical Debt Register: The Data Platform after Hadoop"
subtitle: "What the move from the clock to the graph left behind, and the tool that costs more each month than everything else together"
doc_type: "tech-debt-register"
system: "Central data platform: orchestration, Spark jobs and the remaining ETL tool"
unit: "engineer-days"
period: "month"
version: "1.0.0"
status: "Approved"
owner: "Orchestration product lead"
language: "en"
date: "2028-12-11"
diagram_style: classic
data:
  items: "data/items.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Orchestration product lead"
  reviewers:
    - "Domain data engineers of the four domains"
    - "Storage product lead"
    - "Warehouse operations manager"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2028-12-11"
      author: "Orchestration product lead"
      changes: "First register of the platform, after the switch-off of Hadoop (30 September) and of the warehouse (31 October 2028)"
---

# Context and Scope {#sec-context}

In 2028 the platform switched off three old systems: the shared scheduler in August, the Hadoop cluster on 30 September and the on-premises warehouse on 31 October [@night-assumptions]. The night batch now runs as 64 graphs. Reports are ready by 06:00 on about 98% of days, and nights on incomplete data have fallen from about two a week to about one a quarter [@night-handbook-9-6]. Of Hadoop's 412 jobs, 252 had no consumer and were retired, 109 became SQL models and 51 became Spark jobs [@night-handbook-7-5].

The moves were made under dates, and dates make debt. This register records what we left behind, so that it is repaid on purpose and not found in the next incident.

**How items were found.** Seven come from postmortems and incident reviews of 2028. One comes from the Hadoop switch-off. One, the ETL tool, has been known for years. We keep three repaid items in the register, because they show how this kind of debt arises.

**How we price it.** Principal is the effort to repay an item now, and interest the extra effort it costs each month while it stays. Both are estimated in engineer-days by the team that owns the item [@night-assumptions]. The ETL tool's license is converted at 700 euros per engineer-day, so that money and work compete on one scale [@night-assumptions].

<!-- standards -->

# Debt Summary {#sec-summary}

One item outweighs the rest. The ETL tool costs about 45 engineer-days a month in license and servers alone, more than all other open interest together [@night-handbook-23-6] [@night-assumptions]. Its retirement started on 4 December 2028.

The other items are small in principal and share one cause: **work that does not fail when it goes wrong.** A job that loses its tuning runs late. A backfill without a limit slows someone else's system. A retry restarts what a person stopped. None of them turns red.

<!-- debt-summary -->

<!-- debt-quadrant -->

# Debt Register {#sec-register}

<!-- debt-register -->

# Technical Debt Items {#sec-items}

<!-- debt-items -->

## The job that ran seven hours without failing {#sec-basket}

TD-02, TD-03, TD-06 and TD-07 come from one job. Every night the basket-affinity job computes which products are bought together, per store, over 13 weeks. It ran about nine hours on 40 machines and often finished after its 07:00 deadline [@night-handbook-7-6]. In January 2028 the stage view showed one task doing most of the work. The online channel was a single "store" with about 28% of all lines, and the pair builder, which needs whole receipts, grouped lines by store and so put almost all online data into one task [@night-handbook-7-6].

| Change | Effect on runtime |
| :--- | :--- |
| Filter lines to products sold at least 20 times in the period | 9 h to 6 h 40 min |
| Salt the online store's rows over 64 groups by receipt hash, keeping each receipt whole | 6 h 40 min to 1 h 30 min |
| Broadcast the small product filter table | 1 h 30 min to 1 h 10 min |
| Enable adaptive execution, remove copied settings | 1 h 10 min to 50 min |

: The basket job in January 2028 [@night-handbook-7-6] {#tbl-basket}

The job now runs in 50 minutes on 20 machines, and its compute cost fell from about 140,000 to about 7,000 euros a year [@night-handbook-7-6].

On 19 June 2028 it was back at seven hours. A platform engineer had upgraded the shared job template, and the upgrade replaced the job's configuration file with the template's. The salt count was read from configuration, and the code used a default of one: no salting at all. Adaptive execution could not help, because the stage grouped whole stores for a function over each group, a case it does not split [@night-handbook-7-6] [@night-assumptions]. For four nights recommendations were late. Nothing alerted, because nothing failed [@night-handbook-7-6].

```diagram
type: dataflow
id: fig-basket
orientation: portrait
title: "How a template upgrade undid a fix without touching the job's code"
alt: "The shared job template is upgraded and replaces the basket job's configuration file. The job reads its salt count from configuration and falls back to a default of one. One task again receives almost all online rows. The job finishes late but succeeds, and the app keeps showing the previous day's recommendations."
elements:
  - {id: eng, kind: external, label: "Platform engineer", at: [0, 1]}
  - {id: tpl, kind: process, label: "1. Template upgrade", at: [0, 0]}
  - {id: conf, kind: store, label: "D1 Job configuration, replaced", at: [1, 0]}
  - {id: job, kind: process, label: "2. Basket job: salt count 1", at: [2, 0]}
  - {id: out, kind: store, label: "D2 Recommendations, seven hours", at: [3, 0]}
  - {id: app, kind: external, label: "App: yesterday's data", at: [3, 1]}
relations:
  - {from: eng, to: tpl, label: "New engine version"}
  - {from: tpl, to: conf, label: "Default file"}
  - {from: conf, to: job, label: "No salt value"}
  - {from: job, to: out, label: "Late, no failure"}
  - {from: out, to: app, label: "Missed 07:00"}
```

The team moved the salt count into code, added a test that runs the job on a sample with one heavy key and checks the largest task input, and gave the job a runtime alert at twice its median. The app now shows the product team how old its recommendations are [@night-handbook-7-6]. TD-02 and TD-03 carry the same repair to the other jobs.

# Repayment Plan {#sec-repayment}

| Items | Approach | When |
| :--- | :--- | :--- |
| TD-01 | Retirement program with four engineers and the two specialists part time; finance outputs in parallel through two month-end closings | December 2028 to the switch-off, target May 2030 |
| TD-03 | One runtime alert at twice the median, generated from each pipeline's history; consumers see the age of their data | By February 2029 |
| TD-04, TD-05 | Orchestration product backlog, before the next large backfill on an operational source | By January 2029 |
| TD-02, TD-06 | Each domain repays its own jobs from 15% of its capacity, highest runtime first | By June 2029 |

: Repayment [@night-handbook-23-6] [@night-assumptions] {#tbl-repayment}

**TD-01 in more detail.** The chief data officer has set 18 months as the goal [@night-handbook-23-6]. We considered three paths.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Upgrade the tool and keep it | No migration | Rejected: license and skills risk remain |
| Rebuild all jobs by hand on the lakehouse | Clean result | Rejected: estimated at three years |
| Inventory, retire unused, translate with agents and converters, rebuild critical jobs | Finite and fast | Chosen |

: Paths for the ETL tool [@night-handbook-23-6] {#tbl-etl}

The inventory joins the tool's metadata export with lineage and access logs. A job without a read output in a year is retired after notice. A freeze stops new jobs from the first week, so the count only shrinks [@night-handbook-23-2]. Coding agents draft translations of the exported mappings, and an engineer reviews each one. Every migrated job runs in parallel for at least a month, with an equivalence check signed by its owner [@night-handbook-23-6].


# Governance and Review {#sec-governance}

The head of the data platform reviews the register monthly with the domain leads. New items come from every postmortem: its action list names the debt it found. An item older than two quarters without progress goes to the chief data officer's quarterly review [@night-assumptions].

The open items other than TD-01 hold 77 engineer-days of principal and cost about 11 engineer-days a month. Repaid together they would pay for themselves in about seven months. That is not the argument for repaying them. The argument is that each of them has already caused an incident once.
