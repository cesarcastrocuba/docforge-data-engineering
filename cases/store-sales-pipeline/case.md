---
title: The cent that came back
summary: Store sales leave the tills of 220 stores every night and reach fourteen consumers. Three documents follow them through a new file layout, a new way of ingesting two hundred sources and a contract with the point-of-sale team, and show where a number changed on the way although every check was green.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
  section: "1.6, 2.2, 2.3, 2.6, 5.3, 5.6, 12.3, 12.6"
---
# The cent that came back

This is the brief that the data platform team of Quillmere Retail Group works from. Facts marked
*(handbook 2.6)* or similar come from the section of the *Data Engineering Handbook* named in
brackets. Figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells through about 220 own stores, 40 of them from the acquired Vantmoor
chain, a web shop, an app and a marketplace *(handbook 12.6)*. In September 2027 the new central
data platform team, nine engineers who became 14 within a year, received four products: ingestion, orchestration, storage and the catalog
*(handbook 1.6)*. The same month the build of one lakehouse began. This case follows the sales of
the stores from the till to their consumers, from October 2027 to April 2029.

## 2. Business context and drivers

- **A storage review.** The governance office wants a third less storage in two years. Sales
  history is one of the largest tables *(handbook 2.6)*.
- **One way in.** Data reached the platform through four ingestion frameworks, about 140 scripts
  and connectors bought by different teams *(handbook 5.6)*.
- **Changes nobody announced.** About three point-of-sale releases a year broke at least one
  consumer without notice *(handbook 12.6)*.

## 3. Current state

| Area | October 2027 |
| --- | --- |
| Store sales | About 2.4 million lines a day; one semicolon-separated file per store each night *(handbook 2.6)* |
| Sales history | Seven years, about 4.6 TB of text; a typical query on one month runs 12 minutes *(handbook 2.6)* |
| Sources | About 200: 64 databases, 71 file feeds, 48 interfaces and software services, 17 event streams *(handbook 5.6)* |
| Ingestion incidents | About six a month *(handbook 5.6)* |
| Sales events | JSON, about 1.9 KB each; read by 14 consumers *(handbook 2.3, 12.6)* |
| Point-of-sale releases | Four a year, about three of them with an unannounced breaking change *(handbook 12.6)* |

## 4. The problem

*How does a sale keep its value from the till to the fourteenth consumer?* Every step that the
platform adds can change a number without failing.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Cheaper, faster history | Size of sales history; typical month query | 4.6 TB; 12 min | Under 1 TB; under 1 min *(targets assumed)* |
| One way in | Sources on the common framework | 0 of about 200 | 200 within 13 months *(handbook 5.6)* |
| Fewer ingestion incidents | Incidents a month | About 6 | At most 2 *(target assumed)* |
| No silent break | Unannounced breaking changes in store sales | About 3 a year | 0 *(handbook 12.6)* |
| Exact money | Difference between sales history and the general ledger | Never measured | 0 EUR per store and day *(target set in January 2028)* |

The last line was added in January 2028. Its absence is part of this case.

## 6. Scope

**In scope:** the files and events of the stores, the way all sources enter the platform and the
contract of the store sales events.

**Out of scope:** the stock computed from these events, the margin model and the data governance
decisions on retention. They are the subjects of other cases.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of the data platform | One way in, fewer incidents | Sponsor; approves plans (A) |
| Ingestion product lead | A framework that every source fits | Authors the migration plan (R) |
| Data engineer for sales | History that is fast and exact | Authors the decision record (R) |
| Point-of-sale lead | Freedom to change the till software | Owns the contract (A) |
| Finance controller | Sales that agree with the ledger | Reconciles monthly (C, veto on figures) |
| Data protection officer | Consent that is respected everywhere | Decides on affected customers (C) |
| The 14 consumer teams | No surprises | Declare the fields they read (C) |

## 8. Requirements

1. Choose a file layout for sales history from measurements on our own data.
2. Move every source onto one ingestion approach without a consumer noticing anything but fresher data.
3. Make changes to the store sales events possible and predictable for all 14 consumers.

## 9. Constraints

- The till systems and other sources cannot be changed without their owners' agreement *(handbook 2.6, 5.6)*.
- Card numbers never enter the platform; the payment provider tokenizes them *(assumed, as in the other books of the library)*.
- Raw data stays as received for 13 months, as the retention policy requires *(handbook 2.6)*; expiry becomes automatic on 1 September 2028.
- Three weeks for the history work; a year for the ingestion move *(handbook 2.6, 5.6)*.

## 10. Assumptions and open questions

The calendar, the names of the topics, the engineer-days by month and the details of the contract
fields are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **decision record** for the layout of sales history.
2. A **migration plan** for the two hundred sources.
3. An **interface specification** for the store sales events, the contract itself.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Decision record 0001 | Requirement 1 | 22 November 2027 | Amended 10 January and 20 March 2028 |
| Migration plan | Requirement 2 | 4 October 2027 | 14 August 2028 |
| Interface specification | Requirement 3 | 2 May 2028 | 2 April 2029 |

## Trade-offs accepted

- Raw till files are kept for 13 months beside the columnar table, so recent history exists twice in different forms *(handbook 2.6)*.
- Managed connectors cost about 90,000 euros a year more; retiring four frameworks saves about 160,000 *(handbook 5.6)*.
- Interface connectors read 30 minutes again on every run and remove the duplicates afterward *(handbook 5.6)*.
- Each breaking change of the store sales events runs on two topics for 90 days, about 2,000 euros each time *(handbook 12.6)*.

## What happened

- **November to December 2027.** History was rewritten in sorted columnar files with Zstandard.
  Size fell from 4.6 TB to 0.35 TB and a month query from 12 minutes to 40 seconds *(handbook 2.6)*.
- **20 December 2027.** Finance found the new table 1,184 euros lower than the ledger over seven
  years. Three-decimal discount lines from the acquired chain's old tills, in use from November 2024 until 2026, had been read as floating-point numbers and rounded down. After the fix, history, rewritten again over a January weekend, matched to
  the cent for the first time; the old text table had been 37 euros off as well *(handbook 2.6; dates assumed)*.
- **March 2028.** The new sum check caught a store whose new till firmware wrote every amount with three decimals *(handbook 2.6)*.
- **Before May 2028.** The sales events moved from JSON to Avro with a registry; field names had been 60 % of each message *(handbook 2.3)*.
- **2 May 2028.** The store sales contract took effect, with consumer declarations and a 90-day
  overlap for breaking changes *(handbook 12.6; date assumed)*.
- **18 July 2028.** A customer was still receiving a newsletter three weeks after withdrawing consent.
  A watermark without overlap had missed 2,870 consent records, about 600 of them withdrawals *(handbook 5.6; date assumed)*.
- **October 2028.** All sources were on the framework, after 13 months. Ingestion incidents fell from
  about six a month to two *(handbook 5.6)*.
- **March 2029.** A point-of-sale release moved the rounding of discounts from the line to the
  basket. Every field kept its name and type, and margin moved by about 0.2 % in the stores with the
  release. On 2 April the contract was republished as version 4, with the rounding written down
  *(handbook 12.6; date assumed)*.
- **May 2029.** A year under the contract: one unannounced breaking change, the rounding, and three versioned ones,
  incidents in sales-based reports down from seven to two *(handbook 12.6)*.

## Provenance

The facts come from Sections 1.6, 2.2, 2.3, 2.6, 5.3, 5.6, 12.3 and 12.6 of the *Data Engineering
Handbook*. The calendar fits the other case sites of the data books: the lakehouse build from
September 2027 and the raw-zone expiry of 13 months from 1 September 2028.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [The Order API and its events](https://cesarcastrocuba.github.io/docforge-software-architecture/site/order-api/index.html)
- *Solutions architecture cases*: [Streaming telemetry platform](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/telemetry/index.html)
- *Data architecture cases*: [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)
