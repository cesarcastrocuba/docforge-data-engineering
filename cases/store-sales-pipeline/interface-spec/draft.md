# STORE-SALES v4: The Store Sales Event Contract

*What the tills promise to fourteen consumers, and the rounding that no schema could see*

2029-04-02
<a id="sec-overview"></a>

# Overview and Parties

Store sales leave about 220 stores, 40 of them from the acquired Vantmoor chain, as events. Fourteen consumers read them: the available stock product, replenishment, finance, loyalty, pricing, the margin model and eight reports [1]. This contract says what the events contain, what every amount means, how fresh they are and how they may change.

**Why the contract exists.** The point-of-sale team releases new till software four times a year. In the year before the contract, about three releases broke at least one consumer without notice [1]. The worst one, in February 2028, moved discounts from their own field into the item amount. Margin reports overstated discounts for two weeks before anyone saw it [1] [2].

- **Provider:** the point-of-sale team. It owns the till software, the gateway that publishes the events and this contract.
- **Consumers:** the 14 listed above. Each has declared the fields it reads ([Consumer declarations](#sec-declarations)). A new consumer declares before its first read.
- **Contract file:** the AsyncAPI file `contracts/store-sales.yaml`, with the Avro schemas `contracts/receipt-v4.avsc` and `contracts/receipt-v3.avsc`. The registry holds the same schemas. Where a schema and this text differ, this text decides on meaning and the registry on structure.
- **Not part of it:** the till files of the night, which feed sales history and are covered by the decision record on its layout.

We weighed two other answers before writing a contract. Fourteen private defensive checks would not see a change of meaning. Freezing the format would have stopped self-checkout, which the stores needed [1].

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-interaction"></a>

# Interaction Diagram

<a id="fig-contract"></a>

![Tills send receipts to the point-of-sale gateway. The gateway's build checks each new schema against the registry and against the consumer declarations. The gateway publishes every receipt to the current topic and, during an overlap, also to the previous one; from 2 to 8 April 2029 also to version 2. Consumers read the topic. The gateway also sends each store's daily till totals, and a daily reconciliation compares them with the events.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: From the till to fourteen consumers, with the checks of the contract

Events are published by the gateway when a receipt closes. A store that loses its network buffers receipts in the tills and sends them when the connection returns, in their original order and with their original times [2].

<a id="sec-operations"></a>

# Operations or Messages

<a id="tbl-messages"></a>**Table 1.** Interface messages

| Channel | Operation | Message |
| :--- | :--- | :--- |
| store-sales.v4 | send publishStoreSales | SaleCompleted |
| store-sales.v4 | send publishStoreSales | ReturnCompleted |
| store-sales.v3 | send publishStoreSalesV3 | SaleCompletedV3 |
| store-sales.v3 | send publishStoreSalesV3 | ReturnCompletedV3 |
| store-sales.v4 | receive consumeStoreSales | SaleCompleted |
| store-sales.v4 | receive consumeStoreSales | ReturnCompleted |

A sale and a return are both receipts. A return carries negative quantities and refers to the original receipt where the customer brings one.

<a id="sec-data_model"></a>

# Data Model

<a id="tbl-receipt"></a>**Table 2.** Receipt fields [2]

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

<a id="tbl-line"></a>**Table 3.** Line fields [2]

| Field | Type | Meaning |
| :--- | :--- | :--- |
| sku | Text | Sellable variant |
| quantity | Decimal(9,3) | Units or kilograms; negative on returns |
| unitPrice | Decimal(12,2) | Gross unit price before discount |
| discountAmount | Decimal(12,2) | Discount of this line, positive |
| lineAmount | Decimal(12,2) | quantity × unitPrice − discountAmount |
| taxes | List of code, rate, amount | Tax components of the line; one entry in most countries, two in one country since version 3 |

**Every amount is a decimal.** The Avro schema carries amounts as decimal logical types with scale 2, and quantities with scale 3. No consumer parses an amount as a floating-point number, a rule that sales history learned at a cost of 1,184 euros [3].

<a id="sec-semantics"></a>

## Semantics of the amounts

This section is the part of the contract that no registry can check [4].

1. **lineAmount is after discount and includes tax.** Net amounts are computed by consumers as lineAmount minus the sum of taxes.
2. **Rounding.** Every amount is rounded half-up to the cent. With discountRounding = line, each line's discount is computed and rounded on its own. With discountRounding = basket, the discount is computed on the basket, rounded once, and allocated to the lines in proportion to their gross amounts. The remainder of the allocation, at most a few cents, goes to the line with the largest gross amount. In both modes the sum of the lines' discounts equals the basket's discount exactly.
3. **Returns** carry negative quantities, negative lineAmount and negative taxes. A discount on a returned item is returned with it.
4. **Business date** decides which day a sale belongs to, for every consumer. Event time is for ordering and freshness only.
5. **Gift cards** sold at the till are a line with a reserved product group and no tax. They are sales of the till and not net sales; finance excludes them [2].

Rules 2 and 5 were added in version 4. [Change Log](#sec-change_log) says why.

<a id="sec-errors"></a>

# Errors

An event carries a completed receipt; there is no reply. Faults are handled on each side.

<a id="tbl-errors"></a>**Table 4.** Faults and where they are caught [5] [2]

| Fault | Who sees it | What happens |
| :--- | :--- | :--- |
| A schema that breaks compatibility | The gateway's build | The registry refuses it; the release cannot be built |
| A field a consumer declared is removed or changes type | The gateway's build | The declaration check fails the build [5] |
| An event that does not match its schema | The gateway | Not published; logged and alerted to the point-of-sale team |
| An event published twice | Every consumer | De-duplicated by eventId |
| Sums of a store's events differ from its till total | Daily reconciliation | Ticket to the point-of-sale team; finance informed above 1 euro per store and day |

<a id="sec-delivery"></a>

# Delivery, Retries and Access

- **Idempotency.** Delivery is at least once. The eventId makes every event idempotent for its consumers: each records the eventIds it has applied and ignores a repeat [6].
- **Timeouts and retries.** The gateway waits up to 5 seconds for the event log to confirm a write, then retries with exponential backoff and jitter for up to 10 minutes. After that, receipts wait in the gateway's own outbox and are sent in order when the log is back [2].
- **Rate limits.** The topic has no limit for its writer. Each consumer group has a read quota, so a consumer that reloads seven days cannot slow the others [2].
- **Authentication.** Writer and readers authenticate with mutual TLS and a service account per application. Accounts are granted when a declaration is merged and removed when it is withdrawn [2].

<a id="sec-security"></a>

# Security

The events contain no names, addresses or card numbers. The paymentToken is the payment provider's token and cannot be turned back into a card number on the platform. Loyalty card numbers are not in the events; loyalty matches receipts through its own reference [2]. The class of the topic is Internal. Only the gateway's service account may write.

<a id="sec-nfr_sla"></a>

# Non-Functional Requirements and SLA

<a id="tbl-sla"></a>**Table 5.** Service levels [1] [2]

| Promise | Value | Measured by |
| :--- | :--- | :--- |
| Freshness | 95% of events within 30 seconds of the sale | Event time against publication time, per store and hour |
| Completeness | All events within 24 hours, also from stores that were offline | Daily reconciliation with till totals |
| Duplicates | Possible; at least once | Consumers de-duplicate |
| Retention on the topic | 7 days | A consumer that falls further behind reloads from the platform's copy |
| Overlap of versions | 90 days for every breaking change | Both topics written during the overlap |

A breach of freshness or completeness for more than one day in a month is reported to the consumers and to the head of the data platform. Two breaches in a quarter put the topic on the agenda of the domain owners' monthly meeting [6].

<a id="sec-versioning"></a>

# Versioning and Deprecation

- **Minor versions** add an optional field, or clarify a meaning in a way that consumers can follow within a week. They are announced a week ahead [7].
- **Major versions** remove or rename a field, change a type, make a required field optional or change a meaning so that a consumer's result would change. They are published on a new topic beside the old one for 90 days [7].
- **A field that changes meaning gets a new name.** It never keeps the old one.
- Each overlap costs about 2,000 euros of double storage and processing [1].

Version 2 made cashierId optional. That looks harmless and was a breaking change: two reports grouped sales by cashier and would have dropped self-checkout sales without notice [2].

<a id="sec-declarations"></a>

## Consumer declarations

<a id="tbl-declarations"></a>**Table 6.** The 14 declared consumers [1] [2]

| Consumer | Fields declared | Since |
| :--- | :--- | :--- |
| Available stock product | storeId, sku, quantity, eventTime, eventId | 1.0.0 |
| Replenishment | storeId, sku, quantity, businessDate | 1.0.0 |
| Finance | All amounts, taxes, businessDate, currency | 1.0.0 |
| Loyalty | receiptId, storeId, lineAmount, businessDate | 1.0.0 |
| Pricing | sku, unitPrice, discountAmount, storeId | 1.0.0 |
| Margin model | sku, quantity, lineAmount, discountAmount, taxes, businessDate | 1.0.0 |
| Eight reports | Declared one by one; two read cashierId | 1.0.0 |

The gateway's build checks every new schema against these declarations [5]. Asking "who uses this field" takes minutes; before the contract it took days [1].

<a id="sec-change_log"></a>

# Change Log

**Version 4.0.0, 2 April 2029.** In March 2029, in the eleventh month of the contract, a point-of-sale release changed the rounding of discounts from line level to basket level. Every field kept its name and type. The registry accepted the schema, and no declaration failed [1].

Margin figures shifted by about 0.2% in the stores with the new release. A finance analyst found it on 12 March, in the monthly reconciliation [1] [2]. Version 3.0 had defined discount amounts and not their rounding. On a basket of many discounted lines, rounding each line and rounding the basket give different totals, and both are correct under a contract that is silent.

<a id="tbl-changes"></a>**Table 7.** What version 4 changed [1] [2]

| Change | Why |
| :--- | :--- |
| Rounding rules for every amount ([Semantics of the amounts](#sec-semantics), rule 2) | The release had broken a promise that was never written |
| discountRounding field, required in version 4 | Consumers see which rule a receipt follows; stores move to basket rounding release by release |
| Gift cards stated as till sales, not net sales (rule 5) | Found while writing rule 2: two reports counted them as net sales |
| Daily reconciliation of event sums with the till totals per store | The monthly reconciliation found the shift after weeks; the daily one finds it the next morning |

The rounding change is republished as a new major version beside the old one, as the contract requires for a change of meaning [1]. Version 3 stays on its topic until 1 July 2029, still rounded per line as version 3 promised: for stores that now round per basket, the point-of-sale gateway recomputes each line's discount at line level before publishing to version 3. Basket rounding appears only in version 4. From 2 to 8 April 2029 the gateway writes three topics; version 2, like version 3, receives discounts recomputed per line. Consumers that compute margins or discounts move first: the margin model and finance have committed to read version 4 by 30 April [2].

**From 2 May 2028 to this version.**

<a id="tbl-year"></a>**Table 8.** The contract so far [1]

| Measure | Year before | Under the contract |
| :--- | :--- | :--- |
| Unannounced breaking changes | 3 | 1, the change of meaning above |
| Versioned breaking changes | None | 3, each with a 90-day overlap: self-checkout, tax structure and now rounding |
| Consumers with declared dependencies | 0 | 14 |
| Time to answer "who uses this field" | Days | Minutes |
| Incidents in sales-based reports | 7 | 2 |

The rounding change is one of the two incidents. The semantic part of a contract is never finished: each incident shows what it still leaves unsaid [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 12.6: Worked Example — A Contract for Store Sales*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch12-data-contracts-in-code.qmd
2. DocForge data engineering examples (2026). *The cent that came back: illustrative assumptions (cases/store-sales-pipeline/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.6: Worked Example — Shrinking the Sales Files*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 12.1: What a Contract Holds*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch12-data-contracts-in-code.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 12.2: Contracts in Continuous Integration*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch12-data-contracts-in-code.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 12.4: Duties of Producers and Consumers*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch12-data-contracts-in-code.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 12.3: Breaking Changes*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch12-data-contracts-in-code.qmd
