# Incident Postmortem: The Day Prices Doubled

*Eleven thousand eight hundred products at twice their price, and nine checks that each looked at one price*

2028-05-12
<a id="sec-summary"></a>

# Summary

On Wednesday 22 March 2028, the web shop showed double prices for about 11,800 sellable variants in one country, for 2 hours 40 minutes. Every check on the price pipeline passed. A customer service agent noticed after three complaints. By then 214 orders had been placed [1].

**The prices were wrong as a whole and plausible one by one.** A supplier change had left two promotion rows for each affected product. The join doubled the rows, and a later aggregation summed them. Every doubled price was still positive, still below 50,000 euros and still not null [1].

No customer paid the double price. Each could keep the order at the correct price, with the difference refunded and a goodwill voucher, or cancel it with a larger voucher. The cost was about 31,000 euros [1] [2].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 2h 30m |
| Time to mitigate | Detected → Mitigated | 10m |
| Time to resolve | Mitigated → Resolved | 5d 4h 10m |
| Total duration | Started → Resolved | 5d 6h 50m |
| Impact duration | Started → Mitigated | 2h 40m |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact; 11,800, 2 h 40 min, 214, 31,000 euros and three complaints from the handbook [1], the split assumed [2]

| Measure | Value |
| :--- | :--- |
| Sellable variants with double prices | About 11,800, in one country |
| Duration | 2 hours 40 minutes |
| Orders placed at double prices | 214 |
| Orders kept at the correct price / cancelled with a voucher | 151 / 63 |
| Goodwill vouchers on kept orders (151 × 50 euros) | About 7,600 euros |
| Vouchers on cancelled orders (63 × 150 euros) | About 9,500 euros |
| Returns of shipped orders and customer service time | About 13,900 euros |
| Total cost | About 31,000 euros |
| Complaints before detection | 3 |

An overcharge costs more than an undercharge of the same size. Keeping a double price was never an option: the customer had not agreed to it knowingly, and consumer law and our own terms require the correct price. The cost above leaves out the customers who saw double prices and bought elsewhere, which we cannot count.

<a id="sec-root_causes"></a>

# Root Causes

<a id="fig-doubled"></a>

![The base price list and the promotions per country are joined. After the supplier change, the promotions contain two rows for each affected product, so the join produces two rows per product. A later aggregation sums them into a doubled price. Value checks for null, positive and below 50,000 euros pass, and the web shop publishes the prices.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: How two promotion rows became a doubled price that every check accepted

**Our checks asked the wrong question.** Each of the nine checks looked at one value: not null, positive, below a limit. They could not see that a join had produced too many rows, or that thousands of prices had changed at once [1]. A check on a value catches a broken value. A check on a run catches a broken run.

**The data broke a rule that nobody had written.** "One active promotion per product and country" was true in every test and in every run before. The promotion system did not enforce it, and our pipeline relied on it without checking [3].

**Detection came from customers.** We had no signal on the distribution of prices. The mean time to detect a price fault had been about two hours in the year before, with three faults reaching the shop [1]. This one took 2 hours 30 minutes from publication to the pricing owner's call.

<a id="sec-trigger"></a>

# Trigger

On Tuesday afternoon, merchandising in one country replaced a supplier. The promotions of the old supplier were entered again under the new one, and the old rows were not ended [2]. The 09:10 run on Wednesday was the first to read both.

<a id="sec-resolution"></a>

# Resolution

At 11:50 we republished the prices of 08:55, the last run before the fault, and stopped the pipeline. The cause was found at 13:30, and the old promotion rows were ended. The pipeline ran again at 14:15 with a uniqueness check written for that run alone [2].

We considered three responses for the long term.

<a id="tbl-responses"></a>**Table 3.** Responses [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Fix the join and add a uniqueness test | Quick, targets the cause | Kept, but not enough: the next fault would be different |
| Manual approval of every price publication | Human judgment | Rejected: 96 publications a day; approval would become a click |
| Distribution checks and a circuit breaker on publication | Catches unforeseen faults by their effect | Chosen, with the uniqueness test |

The breaker compares each new price with the last published one. If more than 2% of prices move by more than 30% in one run, the breaker opens: the web shop keeps the last good prices, and the pricing owner is paged. Planned campaigns announce themselves in the shared calendar and raise the limit for their run [1].

The loyalty pipeline already does something similar. It writes to a branch of its table and compares total points with the loyalty system before merging [4]. We had the pattern in the building.

<a id="sec-detection"></a>

# Detection

The first complaint came at 11:05, almost two hours after the fault. The agent who took the third call at 11:35 wrote to the pricing owner, who confirmed within five minutes [2]. Customer service had no defined path for "the prices look wrong". The agent's message was good judgment, not procedure.

With the breaker, the 09:10 run would have moved about 11,800 of the country's prices by 100%. That is far above 2%, and the run would have stopped before publication [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| PR-01 · Check uniqueness of product and country after every join in the price pipeline; verified by a test with a duplicated promotion row that stops the run | P0 · Prevent |
| PR-02 · Compare each new price with the last published one; if more than 2% of prices move by more than 30% in one run, keep the last good prices in the web shop and page the pricing owner; verified by a replay of the 09:10 run of 22 March | P0 · Prevent |
| PR-03 · Let planned price campaigns announce themselves in the shared calendar, raising the limit for their run only; verified with the spring campaign | P0 · Process |
| PR-04 · Alert the pricing owner when price volume or the share of changed prices leaves its normal band, also below the breaker; verified by planted runs | P1 · Detect |
| PR-05 · End old promotion rows automatically when a supplier is replaced, in the promotion system; verified by a supplier change in test | P1 · Prevent |
| PR-06 · Give customer service a direct line to the pricing owner for suspected price faults, with a threshold of two similar calls; verified in a drill | P1 · Detect |
| PR-07 · Give every check on the price pipeline an owner, a severity and the requirement it protects; delete checks without one | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| PR-01 | Commercial data engineer | 2028-04-07 | Done | COM-301 |
| PR-02 | Commercial data engineer | 2028-05-08 | Done | COM-302 |
| PR-03 | Pricing owner | 2028-05-08 | Done | COM-303 |
| PR-04 | Commercial data engineer | 2028-05-31 | Open | COM-304 |
| PR-05 | Merchandising systems team | 2028-06-30 | Open | MER-118 |
| PR-06 | Customer service lead | 2028-04-28 | Done | CS-77 |
| PR-07 | Commercial data engineer | 2028-06-30 | Open | COM-305 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The agent did not wait for a fourth complaint.
- Republishing the previous run took ten minutes, because every publication is kept.
- The decision on the 214 orders took a day, and customers were told what they were promised, not what the price should have been.

<a id="sec-went_wrong"></a>

## What went wrong

- Nine green checks gave confidence that they had not earned.
- A rule that every query relied on was written nowhere and checked nowhere.
- Ten more runs published the same wrong prices before anyone looked.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The prices doubled. Halved prices would have sold far more and drawn fewer complaints.
- It happened in one country on a Wednesday morning, not across all nine on a campaign weekend.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -16:40 2028-03-21 16:30+01:00 | In one country, promotions of a supplier who replaced another are entered again under the new supplier; the old rows are not ended | Promotion system audit log |
| +0:00 09:10+01:00 | The 09:10 run joins base prices with promotions; two promotion rows per affected product double the rows, and the aggregation sums them; all nine checks pass | Run history |
| +0:02 09:12+01:00 | The web shop shows double prices for about 11,800 sellable variants in that country | Web shop logs |
| +0:15 09:25+01:00 | The first order at a doubled price is placed; ten more runs publish the same prices by 11:40 | Order records |
| +1:55 11:05+01:00 | A customer calls customer service about a price twice the one in the printed leaflet | Contact center |
| +2:25 11:35+01:00 | The third complaint of the morning; the agent writes to the pricing owner | Contact center |
| +2:30 11:40+01:00 | The pricing owner confirms doubled prices and calls the data team | Pricing channel |
| +2:40 11:50+01:00 | The data team republishes the prices of 08:55 and stops the pipeline; the web shop shows correct prices | Run history |
| +4:20 13:30+01:00 | The cause is found: two promotion rows per product after the supplier change; the old rows are ended in the promotion system | Investigation note |
| +5:05 14:15+01:00 | The pipeline runs again with a uniqueness check added by hand to this run | Run history |
| +26:50 2028-03-23 12:00+01:00 | All 214 orders are identified; the head of e-commerce decides: each customer keeps the order at the correct price with a refund and a voucher, or cancels with a larger voucher | Minutes |
| +126:50 2028-03-27 16:00+01:00 | 151 orders kept at the correct price, 63 cancelled with a voucher; about 31,000 euros in all | Customer service report |
| +167:50 2028-03-29 09:00+01:00 | Review with pricing, customer service and the data team | Minutes |

<a id="sec-supporting_information"></a>

# Supporting Information

- List of the 214 orders with the shown and the correct price, and the customer's choice.
- Run history of 22 March 2028, 08:55 to 14:15.
- The replay of the 09:10 run against the breaker, 2 May 2028.

**One question remains open.** The breaker's limit of 2% and 30% is a guess that the replay supports. A year of openings will tell whether it stops too often or too little.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 11.6: Worked Example — The Day Prices Doubled*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
2. DocForge data engineering examples (2026). *Every value check passed: illustrative assumptions (cases/price-pipeline/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 11.2: Expectations and Assertions*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 11.4: Quarantine and Circuit Breakers*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch11-data-testing-and-quality-engineering.qmd
