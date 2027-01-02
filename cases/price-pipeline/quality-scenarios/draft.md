# Quality Scenarios: Prices and Margin

*Eleven scenarios for the numbers that customers and the board act on, and the two rewrites that taught us what a check cannot see*

2029-02-26
<a id="sec-business_drivers"></a>

# Business Drivers

Two numbers leave our platform and are acted on at once. **Prices** are shown in the web shop and bind the retailer when a customer orders [1]. **Margin** per product, store and week is the retailer's most important analytical measure; finance closes each quarter on it [2].

On 22 March 2028 the price pipeline published double prices for about 11,800 products for 2 hours 40 minutes. All nine checks passed, because each looked at one value [1]. This document exists to describe the quality of a whole run, not of a row.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-error_costs"></a>

## What an error costs

<a id="tbl-costs"></a>**Table 1.** Error costs; 31,000 euros from the handbook [1], the rest ours [3]

| Number | Typical error | Cost | Who notices |
| :--- | :--- | :--- | :--- |
| Price in the web shop | Many prices wrong at once | 31,000 euros in one morning; customer trust | Customers, after hours |
| Price in the web shop | One price wrong | A few orders; a complaint | Sometimes nobody |
| Margin per week | Frozen or wrong costs | A restatement before the board; decisions on wrong margins | Finance, at the close |

The last column decides the design. Where the person who notices is a customer or the board, the check must come before them.

<a id="sec-utility_tree"></a>

# Utility Tree

Eleven scenarios sit under four characteristics. Seven are rated high in importance; two stand out. QS-02 matters most because it must catch faults nobody can list in advance; QS-07, the only one also high in difficulty, because the fault it describes arrives two months after the data it changes.

<a id="tbl-utility-tree"></a>**Table 2.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Functional suitability** | A beginning is not a change | QS-09 | Loads prices for a new country or new products for the first time → New prices are checked against range rules and a sample review instead of the last price → 0 launches blocked when entered in the calendar; 0 unreviewed first prices | (H,M) |
|   | Late cost corrections | QS-07 | Corrects the cost of a delivery 30 to 60 days after the sale → Every affected week is reprocessed → Difference of cost totals per supplier and month between model and cost source: 0 EUR | (H,H) |
|   | Margin equals the old model during the move | QS-06 | Compares margin per category and month → Differences above the tolerance are explained or fixed → At most 0.1% per category and month | (H,M) |
|   | One row per product and country | QS-01 | Delivers two active promotions for one product and country → The run stops before publication and names the products → 0 duplicated product-country rows published | (H,L) |
|   | Planned campaigns pass | QS-03 | Publishes a campaign that changes 20% of prices by 40% → The run publishes; the limit is raised for that run only → 0 planned campaigns blocked when entered in the calendar | (H,L) |
| **Performance efficiency** | Cost of checking | QS-10 | Runs 96 times a day → Checks do not delay publication beyond the 15-minute cycle → Checks add at most 60 seconds per run | (M,L) |
| **Reliability** | Detection time | QS-04 | Reaches the web shop despite the breaker → The pricing owner is told → Mean time to detect under 15 minutes | (H,M) |
|   | False openings | QS-11 | Opens on a run that was correct → The owner releases the run after confirmation → Release within 20 minutes; at most one false opening a quarter | (M,M) |
|   | Restatement before the board | QS-08 | Finds a difference at a quarterly close → The quarter can be recomputed from history and compared → Restatement within 2 working days | (M,M) |
|   | Run-level plausibility | QS-02 | Moves more than 2% of a country's prices that were already published by more than 30% in one run → The breaker opens; the web shop keeps the last good prices; the pricing owner is paged → Breaker decision within 40 seconds; owner paged within 1 minute | (H,M) |
| **Maintainability** | Each check is owned | QS-05 | Adds a check → The check names its owner; severity and the requirement it protects → 0 checks without owner or requirement | (M,L) |

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

QS-01 to QS-06 and QS-10 are those of April 2028. QS-07 and QS-08 were added in October, QS-09 and QS-11 in February 2029.

<a id="tbl-scenario-stimulus"></a>**Table 3.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-07 | Supplier invoicing | Corrects the cost of a delivery 30 to 60 days after the sale | Incremental margin model | Normal night |
| QS-02 | Any upstream fault | Moves more than 2% of a country's prices that were already published by more than 30% in one run | Publication step | Normal run without a planned campaign |
| QS-04 | Any price fault | Reaches the web shop despite the breaker | Distribution alerts below the breaker | Any time of day |
| QS-06 | Finance controller | Compares margin per category and month | Margin model | Six weeks of parallel running |
| QS-09 | Pricing team | Loads prices for a new country or new products for the first time | Breaker | Launch day |
| QS-01 | Promotion system | Delivers two active promotions for one product and country | Price pipeline join | Normal run every 15 minutes |
| QS-03 | Pricing team | Publishes a campaign that changes 20% of prices by 40% | Breaker and campaign calendar | Campaign entered in the calendar |
| QS-08 | Finance controller | Finds a difference at a quarterly close | Margin model and its history | Close week |
| QS-11 | Breaker | Opens on a run that was correct | Breaker and pricing owner | Any run |
| QS-05 | Engineer | Adds a check | Check catalog | Any change |
| QS-10 | Pipeline | Runs 96 times a day | Checks and breaker | Peak hours |

<a id="tbl-scenario-response"></a>**Table 4.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-07 | Every affected week is reprocessed | Difference of cost totals per supplier and month between model and cost source: 0 EUR | (H,H) |
| QS-02 | The breaker opens; the web shop keeps the last good prices; the pricing owner is paged | Breaker decision within 40 seconds; owner paged within 1 minute | (H,M) |
| QS-04 | The pricing owner is told | Mean time to detect under 15 minutes | (H,M) |
| QS-06 | Differences above the tolerance are explained or fixed | At most 0.1% per category and month | (H,M) |
| QS-09 | New prices are checked against range rules and a sample review instead of the last price | 0 launches blocked when entered in the calendar; 0 unreviewed first prices | (H,M) |
| QS-01 | The run stops before publication and names the products | 0 duplicated product-country rows published | (H,L) |
| QS-03 | The run publishes; the limit is raised for that run only | 0 planned campaigns blocked when entered in the calendar | (H,L) |
| QS-08 | The quarter can be recomputed from history and compared | Restatement within 2 working days | (M,M) |
| QS-11 | The owner releases the run after confirmation | Release within 20 minutes; at most one false opening a quarter | (M,M) |
| QS-05 | The check names its owner; severity and the requirement it protects | 0 checks without owner or requirement | (M,L) |
| QS-10 | Checks do not delay publication beyond the 15-minute cycle | Checks add at most 60 seconds per run | (M,L) |

**Why QS-02 is a run-level check.** A value check asks whether this price is possible. A run-level check asks whether this many changes are plausible. We considered a manual approval of every publication and rejected it: 96 publications a day turn approval into a click [1]. The breaker opens when more than 2% of prices move by more than 30% in one run. The web shop keeps the last good prices, and the pricing owner is paged [1].

<a id="sec-lookback"></a>

# What Version 1.1 Corrects: The Lookback

The margin model moved from about 140 SQL scripts on the old warehouse to 46 models on the lakehouse, with 210 tests. The run fell from five hours to 40 minutes [2]. QS-06 governed the move: six weeks of parallel running found differences above 0.1% in four categories. Three came from known defects in the old scripts, which finance accepted as corrections. One came from a rounding difference in the new code, which was fixed [2].

At the first quarterly close after go-live, the model showed 0.6% more margin than the general ledger, about 1.1 million euros, mostly in fresh produce and in the first two months of the quarter [2].

<a id="tbl-lookback"></a>**Table 5.** Why QS-06 passed and the close did not [4] [2]

| What the model did | What the data did |
| :--- | :--- |
| Recomputed margin for sales lines that arrived in the last three days | Supplier invoices for fresh produce are corrected 30 to 60 days after delivery, mostly upward |
| Kept the cost known when the sale was processed | The old model rebuilt everything every night and always used the latest cost |
| Passed six weeks of parallel running | Six weeks were too short for corrections older than three days to show their full effect |

QS-06 tested the move. Nobody had written a scenario for the input that changes after the fact. **QS-07** now says it: a cost correction reprocesses every affected week, through a correction path keyed by product and delivery date. A test compares cost totals per supplier and month between the model and the cost source every night. A monthly full refresh is the safety net [2]. The quarter was restated before the board saw it.

The rule we wrote into the checklist: **an incremental model's lookback must cover every input, not only the main one** [2].

<a id="sec-beginning"></a>

# What Version 2.0 Corrects: The Beginning

The breaker worked. In its first nine months it opened six times. Four were real faults, including a currency file with inverted rates. Two were planned campaigns that someone had forgotten to enter in the calendar, and both were released within 20 minutes [1] [3].

On 6 February 2029 a new country joined the web shop. Its prices were loaded for the first time, so every price "moved" from nothing to a value. The breaker opened on the launch morning, and the country's shop showed no prices for 50 minutes [1]. QS-02 had treated a new product as a price change of infinite size.

- **QS-09** checks first prices against range rules and a review sample, not against a last price that does not exist [1].
- **QS-02** now applies only to products with a published price.
- **QS-11** counts false openings as a quality of their own. A breaker that opens too often is switched off by the people it annoys.
- Launches enter the calendar like campaigns [1].

A breaker needs to know the difference between a change and a beginning.

<a id="sec-fitness_functions"></a>

# Fitness Functions

Nine of the eleven checks run without a person. QS-08 and QS-11 need a finance controller and the pricing owner.

<a id="tbl-fitness-functions"></a>**Table 6.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-07 | Cost-total test every night; monthly full refresh as safety net | Yes | Difference of cost totals per supplier and month between model and cost source: 0 EUR |
| QS-02 | Replay of the 09:10 run of 22 March 2028 in every release | Yes | Breaker decision within 40 seconds; owner paged within 1 minute |
| QS-04 | Planted small faults (0.5% of prices by 15%) once a month | Yes | Mean time to detect under 15 minutes |
| QS-06 | Daily comparison job during the parallel run | Yes | At most 0.1% per category and month |
| QS-09 | Launch fixture with a country without history; review sample of 200 prices | Yes | 0 launches blocked when entered in the calendar; 0 unreviewed first prices |
| QS-01 | Uniqueness check after every join; planted duplicate in the test suite | Yes | 0 duplicated product-country rows published |
| QS-03 | Campaign fixture in the test suite; monthly review of openings | Yes | 0 planned campaigns blocked when entered in the calendar |
| QS-08 | Recompute of one closed quarter twice a year | No | Restatement within 2 working days |
| QS-11 | Monthly report of openings with the cause of each | No | Release within 20 minutes; at most one false opening a quarter |
| QS-05 | Catalogue lint in continuous integration | Yes | 0 checks without owner or requirement |
| QS-10 | Duration recorded per run; alert above 60 seconds | Yes | Checks add at most 60 seconds per run |

Every check names its owner, its severity and the requirement it protects. When the platform's checks were first written as long lists, about 19,000 accumulated on 2,400 tables, and a third of them were warnings that nobody read [5]. The price pipeline has 23 checks today; each has a line in this document or in the catalog behind it [1].

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

<a id="tbl-tradeoffs"></a>**Table 7.** Trade-offs [3]

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Fresh prices against safe prices | Safe wins: an open breaker keeps the last good prices, up to one run old |
| Sensitive breaker against false openings | 2% and 30% stay; false openings are reviewed monthly (QS-11) and the limit is changed only by the pricing owner |
| Incremental speed against complete margin | Correction path plus monthly full refresh; the refresh costs about two hours a month of compute [3] |
| Checks against run time | At most 60 seconds per run; the distribution check takes about 40 [1] |

**Sensitivity point.** The 2% limit is the single most important number in this document. At 5%, the 22 March run would still have stopped, since it moved all affected prices in one country. A fault in one category of 300 products would not. At 1%, normal end-of-day markdowns in fresh food would open the breaker every evening [3].

<a id="sec-review"></a>

# Review and Ownership

The commercial data engineer owns this document. The pricing owner owns QS-01 to QS-04, QS-09 and QS-11; the finance controller owns QS-06 to QS-08. The scenarios are reviewed after every breaker opening that was not a real fault and after every quarterly close.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 11.6: Worked Example — The Day Prices Doubled*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 6.6: Worked Example — Rebuilding the Margin Model*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch06-transformation-and-elt.qmd
3. DocForge data engineering examples (2026). *Every value check passed: illustrative assumptions (cases/price-pipeline/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 6.3: Incremental Models*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch06-transformation-and-elt.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 11.2: Expectations and Assertions*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
