---
title: Every value check passed
summary: For 2 hours and 40 minutes the web shop showed double prices on 11,800 products, and every check on every price was green. Three documents follow the data team from that morning to checks that look at the whole run, a margin model that froze its costs, and releases that went from one a week to twenty-five a day.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
  section: "6.3, 6.6, 11.2, 11.4, 11.6, 19.1, 19.4, 19.6"
---
# Every value check passed

This is the brief that the data team of Quillmere Retail Group's commercial domains works from.
Facts marked *(handbook 11.6)* or similar come from the section of the *Data Engineering Handbook*
named in brackets. Figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells online in nine countries. Its web shop reads prices from a price table
in the lakehouse, refreshed every 15 minutes *(handbook 11.6)*. The same platform computes margin per
product, store and week, the retailer's most important analytical measure *(handbook 6.6)*. This case
follows the commercial data team from March 2028 to May 2029.

## 2. Business context and drivers

- **Prices are promises.** A wrong price in the web shop costs money whichever way it is wrong: an order is corrected or cancelled with a voucher *(handbook 11.6)*.
- **Margin decides.** Finance closes each quarter on it, and the board sees it *(handbook 6.6)*.
- **Small fixes wait a week.** Pipeline changes are released once a week, on Thursday, in batches of 30 to 60 *(handbook 19.6)*.

## 3. Current state

| Area | March 2028 |
| --- | --- |
| Price pipeline | Base price list joined with promotions per country; 96 publications a day; 9 checks *(handbook 11.6)* |
| Checks on prices | Unit tests for promotion rules; every price not null, positive, below 50,000 euros; no volume or distribution check *(handbook 11.6)* |
| Price faults reaching the web shop | 3 in the year before *(handbook 11.6)* |
| Margin model | About 140 SQL scripts on the old warehouse, five hours a night, two failures a month, understood by two people *(handbook 6.6)* |
| Releases | Weekly; about 18% of releases cause a failure; consumers find most failures *(handbook 19.6)* |

## 4. The problem

*How do you test data whose faults you cannot list in advance?* Every rule that the team had written
checked one value. The faults that cost money changed many values at once, or none of them.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| No price fault in the shop | Faults reaching the web shop a year | 3 | 0 *(target assumed)* |
| Fast detection | Mean time to detect a price fault | About 2 h | Under 15 min *(target assumed)* |
| Margin moved without differences | Difference to the old model per category and month | Not measured | At most 0.1% *(handbook 6.6)* |
| Small, safe releases | Change failure rate | About 18% | Under 8% *(target assumed)* |
| Faster fixes | Time from merge to production | Up to 7 days | Under an hour *(target assumed)* |

## 6. Scope

**In scope:** the price pipeline to the web shop, the margin model's move to the lakehouse and the
way pipeline changes are tested and released.

**Out of scope:** the decisions of the pricing team on what prices should be, and the semantic layer
for sales metrics, which another case of this site covers.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of e-commerce | Prices customers can trust | Sponsor of the price changes (A) |
| Pricing owner | Prices published on time and correct | Paged when publication stops; releases it (R) |
| Commercial data engineer | Checks that catch what tests cannot | Authors the postmortem and the scenarios (R) |
| Finance controller | Margin that agrees with the ledger | Accepts differences; signs margin changes (C, veto) |
| Head of the data platform | Fewer failed releases | Approves the delivery change (A) |
| Customer service lead | Fewer complaints, clear answers | Handles affected orders (C) |

## 8. Requirements

1. Explain what happened on 22 March 2028 and what must change, so that the next unforeseen fault is caught by its effect.
2. State the quality that the price pipeline and the margin model must keep, with a test for each scenario.
3. Decide whether pipeline changes may deploy automatically, one by one.

## 9. Constraints

- Prices publish every 15 minutes; a manual approval of each publication would become a click *(handbook 11.6)*.
- The margin model moves to the lakehouse within four months *(handbook 6.6)*.
- Breaking contract changes and regulated reports keep an owner's approval *(handbook 19.6)*.

## 10. Assumptions and open questions

The calendar, the targets, the minute-by-minute timeline and the cost split of the 31,000 euros are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **postmortem** of the day prices doubled.
2. **Quality scenarios** for the price pipeline and the margin model.
3. A **readiness review** before automatic deployment.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Postmortem | Requirement 1 | 5 April 2028 | 12 May 2028 |
| Quality scenarios | Requirement 2 | 28 April 2028 | 26 February 2029 |
| Readiness review | Requirement 3 | 28 July 2028 | 28 July 2028 |

## Trade-offs accepted

- The distribution check adds about 40 seconds to every publication *(handbook 11.6)*.
- When the breaker opens, the web shop keeps the last good prices, which may be up to a run old *(handbook 11.6)*.
- The incremental margin model reprocesses every week touched by a cost correction, and a full refresh runs monthly as a safety net *(handbook 6.6)*.
- Branch builds for every pull request cost about 4,000 euros a month *(handbook 19.6)*.

## What happened

- **22 March 2028.** A supplier change left two promotion rows per product in one country. About 11,800 variants showed double prices for 2 hours 40 minutes; 214 orders were placed, at a cost of about 31,000 euros *(handbook 11.6; date assumed)*.
- **8 May 2028.** A uniqueness check after each join and a circuit breaker on publication went live *(handbook 11.6; date assumed)*.
- **3 July 2028.** The margin model went live on the lakehouse: 46 models, 210 tests, 40 minutes instead of five hours *(handbook 6.6; date assumed)*.
- **1 August 2028.** Changes began to deploy automatically, one by one *(handbook 19.6; date assumed)*.
- **13 September 2028.** A change to a shared macro deployed automatically and broke 37 models in four domains; nine data sets were late *(handbook 19.6; date assumed)*.
- **October 2028.** At the first quarterly close after go-live the model showed 0.6% more margin than the ledger, about 1.1 million euros. Cost corrections had arrived after the three-day lookback. The quarter was restated before the board saw it *(handbook 6.6)*.
- **6 February 2029.** A new country joined the web shop. The breaker treated every first price as an infinite change and kept the country's shop without prices for 50 minutes *(handbook 11.6; date assumed)*.
- **May 2029.** After a year: 23 checks on the price pipeline, no fault in the shop, seven breaker openings of which five were real faults, with the launch opening counted apart; releases about 25 a day with a change failure rate of about 6% *(handbook 11.6, 19.6)*.

## Provenance

The facts come from Sections 6.3, 6.6, 9.3, 11.2, 11.4, 11.6, 19.1, 19.4 and 19.6 of the *Data
Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [Baseline and plan of the secure delivery program](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/delivery-baseline/index.html)
