---
title: "STORE-SALES v4: The Store Sales Event Contract"
subtitle: "What the tills promise to fourteen consumers, and the rounding that no schema could see"
doc_type: "interface-spec"
interface_id: "STORE-SALES"
version: "4.0.0"
provider: "Point-of-sale team"
consumers:
  - "Available stock product"
  - "Replenishment"
  - "Finance"
  - "Loyalty"
  - "Pricing"
  - "Margin model"
  - "Eight sales reports"
style: "event"
contract: "contracts/store-sales.yaml"
sla:
  availability: "Not promised separately; see freshness and completeness in the service levels"
  latency_p95_ms: 30000
  throughput: "About 120 events per second at the Saturday peak (illustrative)"
language: "en"
date: "2029-04-02"
diagram_style: classic
document_control:
  version: "4.0.0"
  status: "Approved"
  owner: "Point-of-sale lead"
  reviewers:
    - "Data engineer for sales"
    - "Finance controller"
    - "Owners of the 14 consumers"
  approvers:
    - "Point-of-sale lead"
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2028-05-02"
      author: "Point-of-sale lead and data engineer for sales"
      changes: "First contract: schema in the registry, semantics of every amount, freshness, consumer declarations, 90-day overlap for breaking changes"
    - version: "2.0.0"
      date: "2028-09-04"
      author: "Point-of-sale lead"
      changes: "Self-checkout lanes: tender details restructured, laneType added, cashierId optional; new topic store-sales.v2; version 1 read until 3 December 2028"
    - version: "3.0.0"
      date: "2029-01-08"
      author: "Point-of-sale lead"
      changes: "One country's new tax structure: taxes as a list of components per line instead of one taxAmount; new topic store-sales.v3; version 2 read until 8 April 2029"
    - version: "4.0.0"
      date: "2029-04-02"
      author: "Point-of-sale lead and finance controller"
      changes: "After the rounding change of March 2029: rounding rules for every amount, discountRounding field, daily reconciliation with the till totals; new topic store-sales.v4; version 3 read until 1 July 2029"
---

# Overview and Parties {#sec-overview}

Store sales leave about 220 stores, 40 of them from the acquired Vantmoor chain, as events. Fourteen consumers read them: the available stock product, replenishment, finance, loyalty, pricing, the margin model and eight reports [@till-handbook-12-6]. This contract says what the events contain, what every amount means, how fresh they are and how they may change.

**Why the contract exists.** The point-of-sale team releases new till software four times a year. In the year before the contract, about three releases broke at least one consumer without notice [@till-handbook-12-6]. The worst one, in February 2028, moved discounts from their own field into the item amount. Margin reports overstated discounts for two weeks before anyone saw it [@till-handbook-12-6] [@till-assumptions].

- **Provider:** the point-of-sale team. It owns the till software, the gateway that publishes the events and this contract.
- **Consumers:** the 14 listed above. Each has declared the fields it reads (@sec-declarations). A new consumer declares before its first read.
- **Contract file:** the AsyncAPI file `contracts/store-sales.yaml`, with the Avro schemas `contracts/receipt-v4.avsc` and `contracts/receipt-v3.avsc`. The registry holds the same schemas. Where a schema and this text differ, this text decides on meaning and the registry on structure.
- **Not part of it:** the till files of the night, which feed sales history and are covered by the decision record on its layout.

We weighed two other answers before writing a contract. Fourteen private defensive checks would not see a change of meaning. Freezing the format would have stopped self-checkout, which the stores needed [@till-handbook-12-6].

<!-- standards -->

# Interaction Diagram {#sec-interaction}

```diagram
type: dataflow
id: fig-contract
orientation: portrait
title: "From the till to fourteen consumers, with the checks of the contract"
alt: "Tills send receipts to the point-of-sale gateway. The gateway's build checks each new schema against the registry and against the consumer declarations. The gateway publishes every receipt to the current topic and, during an overlap, also to the previous one; from 2 to 8 April 2029 also to version 2. Consumers read the topic. The gateway also sends each store's daily till totals, and a daily reconciliation compares them with the events."
elements:
  - {id: till, kind: external, label: "Tills in about 220 stores", at: [0, 0]}
  - {id: gw, kind: process, label: "1. Point-of-sale gateway", at: [1, 0]}
  - {id: reg, kind: store, label: "D1 Registry and declarations", at: [0, 1]}
  - {id: v4, kind: store, label: "D2 store-sales.v4", at: [2, 0]}
  - {id: v3, kind: store, label: "D3 store-sales.v3 (v2 to 8 April), overlap only", at: [2, 1]}
  - {id: cons, kind: external, label: "14 consumers", at: [3, 0]}
  - {id: rec, kind: process, label: "2. Daily reconciliation", at: [1, 1]}
  - {id: own, kind: external, label: "Point-of-sale team, finance", at: [1, 2]}
relations:
  - {from: till, to: gw, label: "Receipts"}
  - {from: gw, to: reg, label: "Schema check in build"}
  - {from: gw, to: v4, label: "Every receipt"}
  - {from: gw, to: v3, label: "During 90 days"}
  - {from: v4, to: cons, label: "Read"}
  - {from: v4, to: rec, label: "Sums per store"}
  - {from: gw, to: rec, label: "Daily till totals"}
  - {from: rec, to: own, label: "Differences"}
```

Events are published by the gateway when a receipt closes. A store that loses its network buffers receipts in the tills and sends them when the connection returns, in their original order and with their original times [@till-assumptions].

# Operations or Messages {#sec-operations}

<!-- interface-operations -->

A sale and a return are both receipts. A return carries negative quantities and refers to the original receipt where the customer brings one.

# Data Model {#sec-data_model}

| Field | Type | Meaning |
| :--- | :--- | :--- |
| eventId | UUID | Unique per event; the key for de-duplication |
| storeId, tillId | Text | Store code and till within the store |
| laneType | staffed or self_checkout | Since version 2 |
| cashierId | Text, optional | Absent on self-checkout lanes since version 2 |
| receiptId | Text | Unique per store and business date |
| businessDate | Date | The store's trading day in local time; a sale after midnight before closing belongs to the day that opened |
| eventTime | Timestamp with offset | When the receipt closed: the store's local time with its UTC offset (ISO 8601, e.g. 2029-04-02T18:05:12+02:00) |
| currency | EUR or CHF | The store's currency |
| discountRounding | line or basket | Since version 4 |
| paymentToken | Text | The payment provider's token; never a card number |
| lines | List | One entry per item line |

: Receipt fields [@till-assumptions] {#tbl-receipt}

| Field | Type | Meaning |
| :--- | :--- | :--- |
| sku | Text | Sellable variant |
| quantity | Decimal(9,3) | Units or kilograms; negative on returns |
| unitPrice | Decimal(12,2) | Gross unit price before discount |
| discountAmount | Decimal(12,2) | Discount of this line, positive |
| lineAmount | Decimal(12,2) | quantity × unitPrice − discountAmount |
| taxes | List of code, rate, amount | Tax components of the line; one entry in most countries, two in one country since version 3 |

: Line fields [@till-assumptions] {#tbl-line}

**Every amount is a decimal.** The Avro schema carries amounts as decimal logical types with scale 2, and quantities with scale 3. No consumer parses an amount as a floating-point number, a rule that sales history learned at a cost of 1,184 euros [@till-handbook-2-6].

## Semantics of the amounts {#sec-semantics}

This section is the part of the contract that no registry can check [@till-handbook-12-1].

1. **lineAmount is after discount and includes tax.** Net amounts are computed by consumers as lineAmount minus the sum of taxes.
2. **Rounding.** Every amount is rounded half-up to the cent. With discountRounding = line, each line's discount is computed and rounded on its own. With discountRounding = basket, the discount is computed on the basket, rounded once, and allocated to the lines in proportion to their gross amounts. The remainder of the allocation, at most a few cents, goes to the line with the largest gross amount. In both modes the sum of the lines' discounts equals the basket's discount exactly.
3. **Returns** carry negative quantities, negative lineAmount and negative taxes. A discount on a returned item is returned with it.
4. **Business date** decides which day a sale belongs to, for every consumer. Event time is for ordering and freshness only.
5. **Gift cards** sold at the till are a line with a reserved product group and no tax. They are sales of the till and not net sales; finance excludes them [@till-assumptions].

Rules 2 and 5 were added in version 4. @sec-change_log says why.

# Errors {#sec-errors}

An event carries a completed receipt; there is no reply. Faults are handled on each side.

| Fault | Who sees it | What happens |
| :--- | :--- | :--- |
| A schema that breaks compatibility | The gateway's build | The registry refuses it; the release cannot be built |
| A field a consumer declared is removed or changes type | The gateway's build | The declaration check fails the build [@till-handbook-12-2] |
| An event that does not match its schema | The gateway | Not published; logged and alerted to the point-of-sale team |
| An event published twice | Every consumer | De-duplicated by eventId |
| Sums of a store's events differ from its till total | Daily reconciliation | Ticket to the point-of-sale team; finance informed above 1 euro per store and day |

: Faults and where they are caught [@till-handbook-12-2] [@till-assumptions] {#tbl-errors}

# Delivery, Retries and Access {#sec-delivery}

- **Idempotency.** Delivery is at least once. The eventId makes every event idempotent for its consumers: each records the eventIds it has applied and ignores a repeat [@till-handbook-12-4].
- **Timeouts and retries.** The gateway waits up to 5 seconds for the event log to confirm a write, then retries with exponential backoff and jitter for up to 10 minutes. After that, receipts wait in the gateway's own outbox and are sent in order when the log is back [@till-assumptions].
- **Rate limits.** The topic has no limit for its writer. Each consumer group has a read quota, so a consumer that reloads seven days cannot slow the others [@till-assumptions].
- **Authentication.** Writer and readers authenticate with mutual TLS and a service account per application. Accounts are granted when a declaration is merged and removed when it is withdrawn [@till-assumptions].

# Security {#sec-security}

The events contain no names, addresses or card numbers. The paymentToken is the payment provider's token and cannot be turned back into a card number on the platform. Loyalty card numbers are not in the events; loyalty matches receipts through its own reference [@till-assumptions]. The class of the topic is Internal. Only the gateway's service account may write.

# Non-Functional Requirements and SLA {#sec-nfr_sla}

| Promise | Value | Measured by |
| :--- | :--- | :--- |
| Freshness | 95% of events within 30 seconds of the sale | Event time against publication time, per store and hour |
| Completeness | All events within 24 hours, also from stores that were offline | Daily reconciliation with till totals |
| Duplicates | Possible; at least once | Consumers de-duplicate |
| Retention on the topic | 7 days | A consumer that falls further behind reloads from the platform's copy |
| Overlap of versions | 90 days for every breaking change | Both topics written during the overlap |

: Service levels [@till-handbook-12-6] [@till-assumptions] {#tbl-sla}

A breach of freshness or completeness for more than one day in a month is reported to the consumers and to the head of the data platform. Two breaches in a quarter put the topic on the agenda of the domain owners' monthly meeting [@till-handbook-12-4].

# Versioning and Deprecation {#sec-versioning}

- **Minor versions** add an optional field, or clarify a meaning in a way that consumers can follow within a week. They are announced a week ahead [@till-handbook-12-3].
- **Major versions** remove or rename a field, change a type, make a required field optional or change a meaning so that a consumer's result would change. They are published on a new topic beside the old one for 90 days [@till-handbook-12-3].
- **A field that changes meaning gets a new name.** It never keeps the old one.
- Each overlap costs about 2,000 euros of double storage and processing [@till-handbook-12-6].

Version 2 made cashierId optional. That looks harmless and was a breaking change: two reports grouped sales by cashier and would have dropped self-checkout sales without notice [@till-assumptions].

## Consumer declarations {#sec-declarations}

| Consumer | Fields declared | Since |
| :--- | :--- | :--- |
| Available stock product | storeId, sku, quantity, eventTime, eventId | 1.0.0 |
| Replenishment | storeId, sku, quantity, businessDate | 1.0.0 |
| Finance | All amounts, taxes, businessDate, currency | 1.0.0 |
| Loyalty | receiptId, storeId, lineAmount, businessDate | 1.0.0 |
| Pricing | sku, unitPrice, discountAmount, storeId | 1.0.0 |
| Margin model | sku, quantity, lineAmount, discountAmount, taxes, businessDate | 1.0.0 |
| Eight reports | Declared one by one; two read cashierId | 1.0.0 |

: The 14 declared consumers [@till-handbook-12-6] [@till-assumptions] {#tbl-declarations}

The gateway's build checks every new schema against these declarations [@till-handbook-12-2]. Asking "who uses this field" takes minutes; before the contract it took days [@till-handbook-12-6].

# Change Log {#sec-change_log}

**Version 4.0.0, 2 April 2029.** In March 2029, in the eleventh month of the contract, a point-of-sale release changed the rounding of discounts from line level to basket level. Every field kept its name and type. The registry accepted the schema, and no declaration failed [@till-handbook-12-6].

Margin figures shifted by about 0.2% in the stores with the new release. A finance analyst found it on 12 March, in the monthly reconciliation [@till-handbook-12-6] [@till-assumptions]. Version 3.0 had defined discount amounts and not their rounding. On a basket of many discounted lines, rounding each line and rounding the basket give different totals, and both are correct under a contract that is silent.

| Change | Why |
| :--- | :--- |
| Rounding rules for every amount (@sec-semantics, rule 2) | The release had broken a promise that was never written |
| discountRounding field, required in version 4 | Consumers see which rule a receipt follows; stores move to basket rounding release by release |
| Gift cards stated as till sales, not net sales (rule 5) | Found while writing rule 2: two reports counted them as net sales |
| Daily reconciliation of event sums with the till totals per store | The monthly reconciliation found the shift after weeks; the daily one finds it the next morning |

: What version 4 changed [@till-handbook-12-6] [@till-assumptions] {#tbl-changes}

The rounding change is republished as a new major version beside the old one, as the contract requires for a change of meaning [@till-handbook-12-6]. Version 3 stays on its topic until 1 July 2029, still rounded per line as version 3 promised: for stores that now round per basket, the point-of-sale gateway recomputes each line's discount at line level before publishing to version 3. Basket rounding appears only in version 4. From 2 to 8 April 2029 the gateway writes three topics; version 2, like version 3, receives discounts recomputed per line. Consumers that compute margins or discounts move first: the margin model and finance have committed to read version 4 by 30 April [@till-assumptions].

**From 2 May 2028 to this version.**

| Measure | Year before | Under the contract |
| :--- | :--- | :--- |
| Unannounced breaking changes | 3 | 1, the change of meaning above |
| Versioned breaking changes | None | 3, each with a 90-day overlap: self-checkout, tax structure and now rounding |
| Consumers with declared dependencies | 0 | 14 |
| Time to answer "who uses this field" | Days | Minutes |
| Incidents in sales-based reports | 7 | 2 |

: The contract so far [@till-handbook-12-6] {#tbl-year}

The rounding change is one of the two incidents. The semantic part of a contract is never finished: each incident shows what it still leaves unsaid [@till-handbook-12-6].
