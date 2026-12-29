---
title: "Data Architecture: The Sales Model"
doc_type: data-architecture
subtitle: "8.5 billion sales lines, five dimensions, and the keys that left the platform without a contract"
organisation: "Quillmere Retail Group, central data platform"
language: en
date: "2028-05-31"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Analytics engineering lead"
  reviewers:
    - "Finance controller"
    - "Merchandising planning lead"
    - "Head of store operations"
    - "Data protection officer"
  approvers:
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2027-12-15"
      author: "Analytics engineering lead"
      changes: "Star at sales-line grain, five dimensions, history rules, wide tables for store managers"
    - version: "1.1.0"
      date: "2028-05-31"
      author: "Analytics engineering lead"
      changes: "After the product dimension rebuild of 14 May 2028: hash keys for dimension versions, natural keys in every outbound extract, the boundary rule for keys. Sections marked \"added in 1.1\" are new"
---

# Scope {#sec-scope}

This document describes the one sales model of the lakehouse. It replaces three: the old warehouse, the online division's Hadoop tables and the acquired chain's report history, each with its own calendar, product hierarchy and store list [@keys-handbook-4-6]. That history has been frozen since the acquired chain's reporting was switched off in April 2025. The model covers about 220 own stores and 62 franchise stores, about 240,000 sellable variants, seven years of history and the loyalty members. It feeds finance, merchandising and store reports, and later the semantic layer [@keys-handbook-4-6].

It is written for the engineers who change the model, the analysts who query it and the owners of systems that receive extracts from it.

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Each dimension has an owner in the business who decides what its attributes mean. The analytics engineering lead is steward of all of them: the team that builds them, not the team that decides them.

<!-- data-ownership -->

The bus matrix of the first weeks covered five processes and five dimensions. It showed that online orders used a product dimension of their own; the two disagreed on the category of about 9,000 variants. Merchandising became owner of the single product dimension, and the online version is retired after three months of parallel running [@keys-handbook-4-1].

# Conceptual Model {#sec-conceptual_model}

We compared three designs.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| One wide table built from sources | Fast to deliver | Rejected: three sources; history of regions and categories needed |
| Data Vault, then marts | Full audit, flexible integration | Rejected for sales: few sources, stable keys; used for customers |
| Star at sales-line grain with conformed dimensions | Clear grain, history, reuse | Chosen |

: Designs for the sales model [@keys-handbook-4-6] {#tbl-designs}

**The grain is one line on a receipt or an online order.** Every measure is additive at that grain: quantity, gross amount, discount, net amount, tax.

```diagram
type: er-diagram
id: fig-star
title: "The sales star"
alt: "The sales line fact refers to five dimensions: date, store, product, loyalty member and promotion, each by a surrogate key, plus the receipt or order number as a degenerate dimension. Store and product keep type 2 history; promotion is type 1."
entities:
  - {id: fact, name: sales_line, attributes: ["PK sales_line_key", "FK date_key", "FK store_version_key", "FK product_version_key", "FK member_key [0..1]", "FK promotion_key [0..1]", "receipt_or_order_no", "quantity", "gross, discount, net, tax"], at: [1, 1]}
  - {id: date, name: date, attributes: ["PK date_key", "retail week", "holiday per country"], at: [0, 0]}
  - {id: store, name: store_version, attributes: ["PK store_version_key", "store_code (natural)", "region, format", "current_region", "valid_from, valid_to"], at: [0, 1]}
  - {id: prod, name: product_version, attributes: ["PK product_version_key", "sku (natural)", "category, brand", "valid_from, valid_to"], at: [0, 2]}
  - {id: mem, name: loyalty_member, attributes: ["PK member_key (pseudonymous)", "segment, home store"], at: [2, 0]}
  - {id: promo, name: promotion, attributes: ["PK promotion_key", "promotion_id (natural)", "type, country"], at: [2, 2]}
relations:
  - {from: date, to: fact, from_cardinality: one, to_cardinality: zero-or-many, label: dates}
  - {from: store, to: fact, from_cardinality: one, to_cardinality: zero-or-many, label: sells}
  - {from: prod, to: fact, from_cardinality: one, to_cardinality: zero-or-many, label: is sold in}
  - {from: mem, to: fact, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: buys}
  - {from: promo, to: fact, from_cardinality: zero-or-one, to_cardinality: zero-or-many, label: applies to}
```

**History.** Store and product keep type 2 history: a change of region, format, category or brand creates a new version with valid-from and valid-to dates, and a sale points to the version valid on its business date [@keys-handbook-4-2]. Each store version also carries the current region, so a report can choose "region at the time" or "region today" with one field [@keys-handbook-4-2] [@keys-assumptions]. Promotions are type 1: a corrected promotion overwrites the old one.

## Volumes {#sec-volumes}

| Element | Design | Size |
| :--- | :--- | :--- |
| Fact: sales line | One row per line on a receipt or online order | About 8.5 billion rows, 7 years |
| Date | Generated, retail week, holidays per country | 10 years |
| Store | Type 2 on region and format; own and franchise | About 300 rows, about 520 versions |
| Product | Type 2 on category and brand | About 240,000 variants, about 410,000 versions |
| Customer | Loyalty members only, pseudonymized key | About 4.6 million |
| Promotion | Type 1 | About 38,000 |

: The star; all sizes from the handbook [@keys-handbook-4-6] {#tbl-volumes}

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

```diagram
type: dataflow
id: fig-flows
orientation: portrait
title: "From three sources to one star, and out to the planning tool"
alt: "Store sales events, online orders and the acquired chain's history are loaded into the sales star. The star feeds the wide store table, the reports and the semantic layer. A weekly extract of the product dimension goes to the merchandising planning tool outside the platform; since version 1.1 it carries natural keys."
elements:
  - {id: src, kind: external, label: "Store sales, online orders, acquired history", at: [0, 0]}
  - {id: build, kind: process, label: "1. Build the star", at: [1, 0]}
  - {id: star, kind: store, label: "D1 Sales star", at: [2, 0]}
  - {id: wide, kind: process, label: "2. Wide tables and extracts", at: [2, 1]}
  - {id: rep, kind: external, label: "Reports, semantic layer", at: [3, 0]}
  - {id: plan, kind: external, label: "Planning tool: natural keys", at: [3, 1]}
relations:
  - {from: src, to: build, label: "Lines, dimensions"}
  - {from: build, to: star, label: "Fact and versions"}
  - {from: star, to: wide, label: "Nightly"}
  - {from: star, to: rep, label: "Queries"}
  - {from: wide, to: plan, label: "Weekly product extract"}
```

Store managers use a self-service tool that handles joins badly. A wide table of daily sales per store, product and hour, with 74 columns, is built from the star and answers about 80% of their questions. When the product hierarchy changes, it is rebuilt overnight [@keys-handbook-4-4]. Lineage of every column is collected from the transformation code.

## Keys that leave the platform (added in 1.1) {#sec-keys}

On Sunday 14 May 2028, in the fifth month, we rebuilt the product dimension from the raw history. Some category changes had been loaded in the wrong order during the initial backfill. The rebuild passed every test [@keys-handbook-4-6] [@keys-assumptions].

On Monday merchandising planners found their category plans attached to the wrong products. Organic bananas carried the targets of a garden hose. The planning tool received a weekly extract of the product dimension and stored our surrogate keys in its own database. Version 1.0 assigned those keys as sequence numbers in load order. The rebuild loaded versions in a different order, and about 70% of keys pointed to other products [@keys-handbook-4-6].

The planners had entered six weeks of work against those keys. We restored the old mapping from the previous extract and translated every plan through the natural keys. It took two days, and three planners re-entered the changes of Monday morning [@keys-handbook-4-6].

| Rule | Since or due |
| :--- | :--- |
| Dimension version keys are hashes of source, natural key and valid-from time; a rebuild produces identical keys | 31 May 2028 |
| Every extract to a system outside the platform carries natural keys; the receiving system matches on them | 31 May 2028; the planning tool due 7 June |
| **Surrogate keys are internal to the platform.** Anything outside receives natural keys or a published identifier with a contract | 31 May 2028 |
| Every outbound extract is listed with its receiving system and owner | Due 30 June 2028 |

: The boundary rule for keys [@keys-handbook-4-6] [@keys-assumptions] {#tbl-keys}

The rule had been true in our heads from the start. Nobody had written it down, so nobody had checked it against the planning tool.

# Master and Reference Data {#sec-master_and_reference_data}

Products come from product information management, stores from the store master in the ERP, promotions from the promotion system. The platform never edits them; a wrong category is corrected in the source and arrives as a new version. Loyalty members come from the customer data product with a pseudonymous key; customer names and contact data never enter the star.

# Data Quality {#sec-data_quality}

- **Money.** Finance reconciles annual sales per country with the general ledger; the difference is within 0.01% [@keys-handbook-4-6].
- **Joins.** Every model that joins to promotions compares the number of lines before and after the join. A product with two promotions on one day once made margin look 1.8% better for a week [@keys-handbook-3-2].
- **Keys (added in 1.1).** A test rebuilds a sample dimension twice in different orders and requires identical keys.
- **History.** No two versions of a product or store may overlap in time.

# Metadata {#sec-metadata}

Every table and column is documented in the catalog from the transformation code, with owner, class and grain. Outbound extracts are catalog entries of their own, with the receiving system as consumer (added in 1.1).

# Security and Classification {#sec-security_and_classification}

The fact and the store, product and promotion dimensions are Internal. The loyalty member dimension is Confidential: it holds a pseudonymous key and segments, and its link to a person exists only in the customer data product. Access to it is granted per role through the catalog.

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Sales lines are kept for seven years plus the current year, the period for accounting records. The three old sales tables are retired over the six months after go-live [@keys-handbook-4-6]. Dimension versions are never deleted while a fact points to them.

# Integration and Interoperability {#sec-integration_and_interoperability}

The model took 11 weeks with four engineers. Queries by store managers on the wide tables run in a median of two seconds [@keys-handbook-4-6]. The semantic layer will read the star for its metrics; the definition of net sales is decided there, not here.
