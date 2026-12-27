---
title: "Quality Scenarios: Prices and Margin"
subtitle: "Eleven scenarios for the numbers that customers and the board act on, and the two rewrites that taught us what a check cannot see"
doc_type: "quality-scenarios"
system: "Price pipeline to the web shop and margin model on the lakehouse"
version: "2.0.0"
status: "Approved"
owner: "Commercial data engineer"
language: "en"
date: "2029-02-26"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Commercial data engineer"
  reviewers:
    - "Pricing owner"
    - "Finance controller"
    - "Head of the data platform"
  approvers:
    - "Head of e-commerce"
  history:
    - version: "1.0.0"
      date: "2028-04-28"
      author: "Commercial data engineer"
      changes: "Scenarios QS-01 to QS-06 and QS-10 after the price incident of 22 March 2028; margin tolerance for the move to the lakehouse"
    - version: "1.1.0"
      date: "2028-10-19"
      author: "Commercial data engineer and finance controller"
      changes: "QS-07 and QS-08 after the first quarterly close on the new margin model: every input inside the lookback, restatement from history"
    - version: "2.0.0"
      date: "2029-02-26"
      author: "Commercial data engineer"
      changes: "QS-09 and QS-11 after the launch of 6 February 2029: a beginning is not a change; false openings measured. QS-02 now excludes first prices"
---

# Business Drivers {#sec-business_drivers}

Two numbers leave our platform and are acted on at once. **Prices** are shown in the web shop and bind the retailer when a customer orders [@price-handbook-11-6]. **Margin** per product, store and week is the retailer's most important analytical measure; finance closes each quarter on it [@price-handbook-6-6].

On 22 March 2028 the price pipeline published double prices for about 11,800 products for 2 hours 40 minutes. All nine checks passed, because each looked at one value [@price-handbook-11-6]. This document exists to describe the quality of a whole run, not of a row.

<!-- standards -->

## What an error costs {#sec-error_costs}

| Number | Typical error | Cost | Who notices |
| :--- | :--- | :--- | :--- |
| Price in the web shop | Many prices wrong at once | 31,000 euros in one morning; customer trust | Customers, after hours |
| Price in the web shop | One price wrong | A few orders; a complaint | Sometimes nobody |
| Margin per week | Frozen or wrong costs | A restatement before the board; decisions on wrong margins | Finance, at the close |

: Error costs; 31,000 euros from the handbook [@price-handbook-11-6], the rest ours [@price-assumptions] {#tbl-costs}

The last column decides the design. Where the person who notices is a customer or the board, the check must come before them.

# Utility Tree {#sec-utility_tree}

Eleven scenarios sit under four characteristics. Seven are rated high in importance; two stand out. QS-02 matters most because it must catch faults nobody can list in advance; QS-07, the only one also high in difficulty, because the fault it describes arrives two months after the data it changes.

<!-- utility-tree -->

# Quality Attribute Scenarios {#sec-scenarios}

QS-01 to QS-06 and QS-10 are those of April 2028. QS-07 and QS-08 were added in October, QS-09 and QS-11 in February 2029.

<!-- scenario-catalog -->

**Why QS-02 is a run-level check.** A value check asks whether this price is possible. A run-level check asks whether this many changes are plausible. We considered a manual approval of every publication and rejected it: 96 publications a day turn approval into a click [@price-handbook-11-6]. The breaker opens when more than 2% of prices move by more than 30% in one run. The web shop keeps the last good prices, and the pricing owner is paged [@price-handbook-11-6].

# What Version 1.1 Corrects: The Lookback {#sec-lookback}

The margin model moved from about 140 SQL scripts on the old warehouse to 46 models on the lakehouse, with 210 tests. The run fell from five hours to 40 minutes [@price-handbook-6-6]. QS-06 governed the move: six weeks of parallel running found differences above 0.1% in four categories. Three came from known defects in the old scripts, which finance accepted as corrections. One came from a rounding difference in the new code, which was fixed [@price-handbook-6-6].

At the first quarterly close after go-live, the model showed 0.6% more margin than the general ledger, about 1.1 million euros, mostly in fresh produce and in the first two months of the quarter [@price-handbook-6-6].

| What the model did | What the data did |
| :--- | :--- |
| Recomputed margin for sales lines that arrived in the last three days | Supplier invoices for fresh produce are corrected 30 to 60 days after delivery, mostly upward |
| Kept the cost known when the sale was processed | The old model rebuilt everything every night and always used the latest cost |
| Passed six weeks of parallel running | Six weeks were too short for corrections older than three days to show their full effect |

: Why QS-06 passed and the close did not [@price-handbook-6-3] [@price-handbook-6-6] {#tbl-lookback}

QS-06 tested the move. Nobody had written a scenario for the input that changes after the fact. **QS-07** now says it: a cost correction reprocesses every affected week, through a correction path keyed by product and delivery date. A test compares cost totals per supplier and month between the model and the cost source every night. A monthly full refresh is the safety net [@price-handbook-6-6]. The quarter was restated before the board saw it.

The rule we wrote into the checklist: **an incremental model's lookback must cover every input, not only the main one** [@price-handbook-6-6].

# What Version 2.0 Corrects: The Beginning {#sec-beginning}

The breaker worked. In its first nine months it opened six times. Four were real faults, including a currency file with inverted rates. Two were planned campaigns that someone had forgotten to enter in the calendar, and both were released within 20 minutes [@price-handbook-11-6] [@price-assumptions].

On 6 February 2029 a new country joined the web shop. Its prices were loaded for the first time, so every price "moved" from nothing to a value. The breaker opened on the launch morning, and the country's shop showed no prices for 50 minutes [@price-handbook-11-6]. QS-02 had treated a new product as a price change of infinite size.

- **QS-09** checks first prices against range rules and a review sample, not against a last price that does not exist [@price-handbook-11-6].
- **QS-02** now applies only to products with a published price.
- **QS-11** counts false openings as a quality of their own. A breaker that opens too often is switched off by the people it annoys.
- Launches enter the calendar like campaigns [@price-handbook-11-6].

A breaker needs to know the difference between a change and a beginning.

# Fitness Functions {#sec-fitness_functions}

Nine of the eleven checks run without a person. QS-08 and QS-11 need a finance controller and the pricing owner.

<!-- fitness-functions -->

Every check names its owner, its severity and the requirement it protects. When the platform's checks were first written as long lists, about 19,000 accumulated on 2,400 tables, and a third of them were warnings that nobody read [@price-handbook-11-2]. The price pipeline has 23 checks today; each has a line in this document or in the catalog behind it [@price-handbook-11-6].

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Fresh prices against safe prices | Safe wins: an open breaker keeps the last good prices, up to one run old |
| Sensitive breaker against false openings | 2% and 30% stay; false openings are reviewed monthly (QS-11) and the limit is changed only by the pricing owner |
| Incremental speed against complete margin | Correction path plus monthly full refresh; the refresh costs about two hours a month of compute [@price-assumptions] |
| Checks against run time | At most 60 seconds per run; the distribution check takes about 40 [@price-handbook-11-6] |

: Trade-offs [@price-assumptions] {#tbl-tradeoffs}

**Sensitivity point.** The 2% limit is the single most important number in this document. At 5%, the 22 March run would still have stopped, since it moved all affected prices in one country. A fault in one category of 300 products would not. At 1%, normal end-of-day markdowns in fresh food would open the breaker every evening [@price-assumptions].

# Review and Ownership {#sec-review}

The commercial data engineer owns this document. The pricing owner owns QS-01 to QS-04, QS-09 and QS-11; the finance controller owns QS-06 to QS-08. The scenarios are reviewed after every breaker opening that was not a real fault and after every quarterly close.
