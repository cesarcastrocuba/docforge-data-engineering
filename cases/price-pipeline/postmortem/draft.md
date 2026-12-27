---
title: "Incident Postmortem: The Day Prices Doubled"
subtitle: "Eleven thousand eight hundred products at twice their price, and nine checks that each looked at one price"
doc_type: "postmortem"
incident_id: "COM-2028-03"
service: "Price publication to the web shop"
severity: "sev1"
status: "final"
authors:
  - "Commercial data engineer"
  - "Pricing owner"
  - "Customer service lead"
date: "2028-05-12"
started: "2028-03-22T09:10:00+01:00"
detected: "2028-03-22T11:40:00+01:00"
mitigated: "2028-03-22T11:50:00+01:00"
resolved: "2028-03-27T17:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Commercial data engineer"
  reviewers:
    - "Pricing owner"
    - "Customer service lead"
    - "Merchandising systems team"
  approvers:
    - "Head of e-commerce"
  history:
    - version: "1.0.0"
      date: "2028-04-05"
      author: "Commercial data engineer"
      changes: "Reviewed version after the review of 29 March and the handling of all 214 orders; issued for comment while the P0 actions ran"
    - version: "1.1.0"
      date: "2028-05-12"
      author: "Commercial data engineer"
      changes: "Final version once the three P0 actions were closed: uniqueness check live 7 April, breaker and campaign calendar live 8 May after the replay of 2 May"
---

# Summary {#sec-summary}

On Wednesday 22 March 2028, the web shop showed double prices for about 11,800 sellable variants in one country, for 2 hours 40 minutes. Every check on the price pipeline passed. A customer service agent noticed after three complaints. By then 214 orders had been placed [@price-handbook-11-6].

**The prices were wrong as a whole and plausible one by one.** A supplier change had left two promotion rows for each affected product. The join doubled the rows, and a later aggregation summed them. Every doubled price was still positive, still below 50,000 euros and still not null [@price-handbook-11-6].

No customer paid the double price. Each could keep the order at the correct price, with the difference refunded and a goodwill voucher, or cancel it with a larger voucher. The cost was about 31,000 euros [@price-handbook-11-6] [@price-assumptions].

<!-- postmortem-metrics -->

<!-- standards -->

# Impact {#sec-impact}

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

: Impact; 11,800, 2 h 40 min, 214, 31,000 euros and three complaints from the handbook [@price-handbook-11-6], the split assumed [@price-assumptions] {#tbl-impact}

An overcharge costs more than an undercharge of the same size. Keeping a double price was never an option: the customer had not agreed to it knowingly, and consumer law and our own terms require the correct price. The cost above leaves out the customers who saw double prices and bought elsewhere, which we cannot count.

# Root Causes {#sec-root_causes}

```diagram
type: dataflow
id: fig-doubled
orientation: portrait
title: "How two promotion rows became a doubled price that every check accepted"
alt: "The base price list and the promotions per country are joined. After the supplier change, the promotions contain two rows for each affected product, so the join produces two rows per product. A later aggregation sums them into a doubled price. Value checks for null, positive and below 50,000 euros pass, and the web shop publishes the prices."
elements:
  - {id: base, kind: store, label: "D1 Base price list", at: [0, 0]}
  - {id: promo, kind: store, label: "D2 Promotions: two rows per product", at: [0, 1]}
  - {id: join, kind: process, label: "1. Join and aggregate", at: [1, 0]}
  - {id: check, kind: process, label: "2. Value checks: pass", at: [2, 0]}
  - {id: shop, kind: external, label: "Web shop: double prices", at: [3, 0]}
relations:
  - {from: base, to: join, label: "One row"}
  - {from: promo, to: join, label: "Two rows"}
  - {from: join, to: check, label: "Summed prices"}
  - {from: check, to: shop, label: "Published"}
```

**Our checks asked the wrong question.** Each of the nine checks looked at one value: not null, positive, below a limit. They could not see that a join had produced too many rows, or that thousands of prices had changed at once [@price-handbook-11-6]. A check on a value catches a broken value. A check on a run catches a broken run.

**The data broke a rule that nobody had written.** "One active promotion per product and country" was true in every test and in every run before. The promotion system did not enforce it, and our pipeline relied on it without checking [@price-handbook-11-2].

**Detection came from customers.** We had no signal on the distribution of prices. The mean time to detect a price fault had been about two hours in the year before, with three faults reaching the shop [@price-handbook-11-6]. This one took 2 hours 30 minutes from publication to the pricing owner's call.

# Trigger {#sec-trigger}

On Tuesday afternoon, merchandising in one country replaced a supplier. The promotions of the old supplier were entered again under the new one, and the old rows were not ended [@price-assumptions]. The 09:10 run on Wednesday was the first to read both.

# Resolution {#sec-resolution}

At 11:50 we republished the prices of 08:55, the last run before the fault, and stopped the pipeline. The cause was found at 13:30, and the old promotion rows were ended. The pipeline ran again at 14:15 with a uniqueness check written for that run alone [@price-assumptions].

We considered three responses for the long term.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Fix the join and add a uniqueness test | Quick, targets the cause | Kept, but not enough: the next fault would be different |
| Manual approval of every price publication | Human judgment | Rejected: 96 publications a day; approval would become a click |
| Distribution checks and a circuit breaker on publication | Catches unforeseen faults by their effect | Chosen, with the uniqueness test |

: Responses [@price-handbook-11-6] {#tbl-responses}

The breaker compares each new price with the last published one. If more than 2% of prices move by more than 30% in one run, the breaker opens: the web shop keeps the last good prices, and the pricing owner is paged. Planned campaigns announce themselves in the shared calendar and raise the limit for their run [@price-handbook-11-6].

The loyalty pipeline already does something similar. It writes to a branch of its table and compares total points with the loyalty system before merging [@price-handbook-11-4]. We had the pattern in the building.

# Detection {#sec-detection}

The first complaint came at 11:05, almost two hours after the fault. The agent who took the third call at 11:35 wrote to the pricing owner, who confirmed within five minutes [@price-assumptions]. Customer service had no defined path for "the prices look wrong". The agent's message was good judgment, not procedure.

With the breaker, the 09:10 run would have moved about 11,800 of the country's prices by 100%. That is far above 2%, and the run would have stopped before publication [@price-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The agent did not wait for a fourth complaint.
- Republishing the previous run took ten minutes, because every publication is kept.
- The decision on the 214 orders took a day, and customers were told what they were promised, not what the price should have been.

## What went wrong {#sec-went_wrong}

- Nine green checks gave confidence that they had not earned.
- A rule that every query relied on was written nowhere and checked nowhere.
- Ten more runs published the same wrong prices before anyone looked.

## Where we got lucky {#sec-got_lucky}

- The prices doubled. Halved prices would have sold far more and drawn fewer complaints.
- It happened in one country on a Wednesday morning, not across all nine on a campaign weekend.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- List of the 214 orders with the shown and the correct price, and the customer's choice.
- Run history of 22 March 2028, 08:55 to 14:15.
- The replay of the 09:10 run against the breaker, 2 May 2028.

**One question remains open.** The breaker's limit of 2% and 30% is a guess that the replay supports. A year of openings will tell whether it stops too often or too little.
