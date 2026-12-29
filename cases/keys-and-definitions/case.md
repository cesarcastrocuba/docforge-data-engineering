---
title: Bananas with the targets of a garden hose
summary: A rebuilt dimension that passed every test and moved planners' targets to the wrong products, four definitions of net sales, and a column dropped under a reader nobody had listed. Three documents follow the data team as it learns that what leaves the platform is a promise, whether anyone wrote it down or not.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch04-data-modeling-in-practice.qmd
  section: "3.4, 3.6, 4.1, 4.2, 4.6, 15.4, 15.6"
---
# Bananas with the targets of a garden hose

This is the brief that the analytics engineering team of Quillmere Retail Group's data platform works
from. Facts marked *(handbook 4.6)* or similar come from the section of the *Data Engineering
Handbook* named in brackets. Figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group had three versions of sales: the old warehouse, the online division's Hadoop
tables and the acquired chain's report history. Each had its own calendar, product hierarchy and
store list *(handbook 4.6)*. The acquired chain's reporting was switched off in April 2025, so its
history was frozen. The chief data officer asked for one sales model on the new lakehouse within a
quarter. This case follows that model and two things built around it, from October 2027 to March
2029: the definition of net sales, and a change to the order database that the model reads.

## 2. Business context and drivers

- **One sales model.** Finance, merchandising and the stores need the same sales, for about 220 own and 62 franchise stores, about 240,000 sellable variants and seven years of history *(handbook 4.6)*.
- **One number for the executive committee.** Weekly net sales differ between three reports by up to 2.7% *(handbook 15.6)*.
- **A new delivery partner.** It needs structured delivery addresses from the order database before the peak season *(handbook 3.6)*.

## 3. Current state

| Area | October 2027 |
| --- | --- |
| Sales models | Three, with different calendars, hierarchies and store lists *(handbook 4.6)* |
| Product dimensions | Two, disagreeing on the category of about 9,000 variants *(handbook 4.1)* |
| Definitions of net sales | Four, differing on tax, returns, gift cards and the date used *(handbook 15.6)* |
| Order database | About 2.3 TB, up to 4,800 transactions a second; addresses as free text in one column *(handbook 3.6)* |

## 4. The problem

*Who else depends on what we change?* Each of the three changes in this case passed its tests. Each
broke something outside the platform that held on to an internal key, a private formula or a column.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| One sales model | Sales models in use | 3 | 1 within six months of go-live *(handbook 4.6)* |
| Sales that agree with the ledger | Difference per country and year | Not measured | At most 0.01% *(handbook 4.6)* |
| One net sales | Definitions in use; largest difference between reports | 4; 2.7% | 1; 0% *(handbook 15.6)* |
| A change without downtime | Downtime of the order database | Not allowed | 0 *(handbook 3.6)* |
| No surprise outside | Consumers broken by a platform change | Not measured | 0 *(added in May 2028)* |

## 6. Scope

**In scope:** the sales star and the keys it exposes, the semantic layer for net sales and the
change of the address column in the order database.

**Out of scope:** the data governance decisions on who owns each definition and the store systems
that produce the sales, covered by other cases.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief data officer | One model, one number | Sponsor (A) |
| Analytics engineering lead | A model that others can build on | Authors the data architecture and the decision record (R) |
| Merchandising planning lead | Plans attached to the right products | Owns the planning tool (C) |
| Finance controller | Net sales that agree with the ledger | Owns the definition of net sales (A) |
| Order services team | No downtime, a safe change | Authors the migration plan (R) |
| Fraud team | Scores for every order | Consumer of the order database (C) |

## 8. Requirements

1. Describe the sales model, its keys and what it gives to systems outside the platform.
2. Decide where the definition of net sales lives and who owns it.
3. Change the address column of the order database without downtime and without breaking a reader.

## 9. Constraints

- The sales model within a quarter; four engineers *(handbook 4.6)*.
- Net sales owned by finance; every report built on the same definition *(handbook 15.6)*.
- The address change finished before the peak season, eight weeks away *(handbook 3.6)*.

## 10. Assumptions and open questions

The calendar, the identifiers, the names of the reports and the details of the reader inventory are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **data architecture** for the sales model.
2. A **decision record** for net sales.
3. A **migration plan** for the address column.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Data architecture | Requirement 1 | 15 December 2027 | 31 May 2028 |
| Decision record 0001 | Requirement 2 | 14 July 2028 | Amended 1 March 2029 |
| Migration plan | Requirement 3 | 21 August 2028 | 16 October 2028 |

## Trade-offs accepted

- Hash keys for dimension versions are longer than sequence keys, and joins cost slightly more *(handbook 4.6; cost assumed)*.
- Finance owns net sales, so commercial and online teams wait for a finance decision to change it *(handbook 15.6)*.
- The address change took five releases over six weeks instead of one night *(handbook 3.6)*.

## What happened

- **17 January 2028.** The sales star went live with the lakehouse after 11 weeks of four engineers. Finance reconciled annual sales per country to within 0.01% of the ledger *(handbook 4.6; date from the data architecture examples)*.
- **15 May 2028.** After a Sunday rebuild of the product dimension, planners found their category plans on the wrong products. About 70% of sequence keys pointed elsewhere *(handbook 4.6; date assumed)*.
- **July 2028.** The three old sales tables were retired, six months after go-live *(handbook 4.6)*.
- **3 October 2028.** The old address column was dropped. That night the fraud team's scoring produced no results; two suspicious orders shipped, 1,140 euros lost *(handbook 3.6; date assumed)*.
- **November 2028.** Net sales, returns and net sales after returns were live in the semantic layer, owned by finance *(handbook 15.6; date assumed)*.
- **January 2029.** The third monthly reconciliation found 0.6% in one country: bottle deposits counted as sales. Deposit lines left net sales, with a test *(handbook 15.4; month assumed)*.
- **February 2029.** A marketplace dashboard had shown net sales with tax for six weeks, 21% above other reports *(handbook 15.6; date assumed)*.

## Provenance

The facts come from Sections 3.4, 3.6, 4.1, 4.2, 4.6, 15.4 and 15.6 of the *Data Engineering
Handbook*. The lakehouse go-live on 17 January 2028 follows the data architecture examples.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html)
- *Data governance cases*: [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html)
