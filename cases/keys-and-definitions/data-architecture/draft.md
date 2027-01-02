# Data Architecture: The Sales Model

*8.5 billion sales lines, five dimensions, and the keys that left the platform without a contract*

2028-05-31
<a id="sec-scope"></a>

# Scope

This document describes the one sales model of the lakehouse. It replaces three: the old warehouse, the online division's Hadoop tables and the acquired chain's report history, each with its own calendar, product hierarchy and store list [1]. That history has been frozen since the acquired chain's reporting was switched off in April 2025. The model covers about 220 own stores and 62 franchise stores, about 240,000 sellable variants, seven years of history and the loyalty members. It feeds finance, merchandising and store reports, and later the semantic layer [1].

It is written for the engineers who change the model, the analysts who query it and the owners of systems that receive extracts from it.

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Each dimension has an owner in the business who decides what its attributes mean. The analytics engineering lead is steward of all of them: the team that builds them, not the team that decides them.

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Commerce | 4 | Finance controller, Head of loyalty, Head of store operations | Analytics engineering lead |
| Merchandising | 2 | Merchandising planning lead, Pricing owner | Analytics engineering lead |
| Platform | 1 | Analytics engineering lead | Analytics engineering lead |
| **Total** | **7** |  |  |

The bus matrix of the first weeks covered five processes and five dimensions. It showed that online orders used a product dimension of their own; the two disagreed on the category of about 9,000 variants. Merchandising became owner of the single product dimension, and the online version is retired after three months of parallel running [2].

<a id="sec-conceptual_model"></a>

# Conceptual Model

We compared three designs.

<a id="tbl-designs"></a>**Table 2.** Designs for the sales model [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| One wide table built from sources | Fast to deliver | Rejected: three sources; history of regions and categories needed |
| Data Vault, then marts | Full audit, flexible integration | Rejected for sales: few sources, stable keys; used for customers |
| Star at sales-line grain with conformed dimensions | Clear grain, history, reuse | Chosen |

**The grain is one line on a receipt or an online order.** Every measure is additive at that grain: quantity, gross amount, discount, net amount, tax.

<a id="fig-star"></a>

![The sales line fact refers to five dimensions: date, store, product, loyalty member and promotion, each by a surrogate key, plus the receipt or order number as a degenerate dimension. Store and product keep type 2 history; promotion is type 1.](draft_files/diagram-1.svg)

Figure 1. Entity-relationship diagram: The sales star

**History.** Store and product keep type 2 history: a change of region, format, category or brand creates a new version with valid-from and valid-to dates, and a sale points to the version valid on its business date [3]. Each store version also carries the current region, so a report can choose "region at the time" or "region today" with one field [3] [4]. Promotions are type 1: a corrected promotion overwrites the old one.

<a id="sec-volumes"></a>

## Volumes

<a id="tbl-volumes"></a>**Table 3.** The star; all sizes from the handbook [1]

| Element | Design | Size |
| :--- | :--- | :--- |
| Fact: sales line | One row per line on a receipt or online order | About 8.5 billion rows, 7 years |
| Date | Generated, retail week, holidays per country | 10 years |
| Store | Type 2 on region and format; own and franchise | About 300 rows, about 520 versions |
| Product | Type 2 on category and brand | About 240,000 variants, about 410,000 versions |
| Customer | Loyalty members only, pseudonymized key | About 4.6 million |
| Promotion | Type 1 | About 38,000 |

<a id="tbl-data-catalog"></a>**Table 4.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Date | Platform | Analytics engineering lead | Analytics engineering lead |
| Loyalty member | Commerce | Head of loyalty | Analytics engineering lead |
| Product | Merchandising | Merchandising planning lead | Analytics engineering lead |
| Promotion | Merchandising | Pricing owner | Analytics engineering lead |
| Sales line (fact) | Commerce | Finance controller | Analytics engineering lead |
| Store | Commerce | Head of store operations | Analytics engineering lead |
| Wide store table | Commerce | Head of store operations | Analytics engineering lead |

<a id="tbl-data-classification"></a>**Table 5.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Date | Public | Generated calendar | Ten years | Consistency |
| Loyalty member | Confidential | Customer data product | As the customer data product | Uniqueness, Validity |
| Product | Internal | Product information management | All versions | Accuracy, Uniqueness, Consistency |
| Promotion | Internal | Promotion system | Seven years | Uniqueness, Validity |
| Sales line (fact) | Internal | Store sales events and online orders | Seven years plus the current year | Accuracy, Completeness, Timeliness |
| Store | Internal | Store master in the ERP | All versions | Accuracy, Consistency |
| Wide store table | Internal | Derived from the star | Rebuilt nightly | Consistency, Timeliness |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

<a id="fig-flows"></a>

![Store sales events, online orders and the acquired chain's history are loaded into the sales star. The star feeds the wide store table, the reports and the semantic layer. A weekly extract of the product dimension goes to the merchandising planning tool outside the platform; since version 1.1 it carries natural keys.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: From three sources to one star, and out to the planning tool

Store managers use a self-service tool that handles joins badly. A wide table of daily sales per store, product and hour, with 74 columns, is built from the star and answers about 80% of their questions. When the product hierarchy changes, it is rebuilt overnight [5]. Lineage of every column is collected from the transformation code.

<a id="sec-keys"></a>

## Keys that leave the platform (added in 1.1)

On Sunday 14 May 2028, in the fifth month, we rebuilt the product dimension from the raw history. Some category changes had been loaded in the wrong order during the initial backfill. The rebuild passed every test [1] [4].

On Monday merchandising planners found their category plans attached to the wrong products. Organic bananas carried the targets of a garden hose. The planning tool received a weekly extract of the product dimension and stored our surrogate keys in its own database. Version 1.0 assigned those keys as sequence numbers in load order. The rebuild loaded versions in a different order, and about 70% of keys pointed to other products [1].

The planners had entered six weeks of work against those keys. We restored the old mapping from the previous extract and translated every plan through the natural keys. It took two days, and three planners re-entered the changes of Monday morning [1].

<a id="tbl-keys"></a>**Table 6.** The boundary rule for keys [1] [4]

| Rule | Since or due |
| :--- | :--- |
| Dimension version keys are hashes of source, natural key and valid-from time; a rebuild produces identical keys | 31 May 2028 |
| Every extract to a system outside the platform carries natural keys; the receiving system matches on them | 31 May 2028; the planning tool due 7 June |
| **Surrogate keys are internal to the platform.** Anything outside receives natural keys or a published identifier with a contract | 31 May 2028 |
| Every outbound extract is listed with its receiving system and owner | Due 30 June 2028 |

The rule had been true in our heads from the start. Nobody had written it down, so nobody had checked it against the planning tool.

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

Products come from product information management, stores from the store master in the ERP, promotions from the promotion system. The platform never edits them; a wrong category is corrected in the source and arrives as a new version. Loyalty members come from the customer data product with a pseudonymous key; customer names and contact data never enter the star.

<a id="sec-data_quality"></a>

# Data Quality

- **Money.** Finance reconciles annual sales per country with the general ledger; the difference is within 0.01% [1].
- **Joins.** Every model that joins to promotions compares the number of lines before and after the join. A product with two promotions on one day once made margin look 1.8% better for a week [6].
- **Keys (added in 1.1).** A test rebuilds a sample dimension twice in different orders and requires identical keys.
- **History.** No two versions of a product or store may overlap in time.

<a id="sec-metadata"></a>

# Metadata

Every table and column is documented in the catalog from the transformation code, with owner, class and grain. Outbound extracts are catalog entries of their own, with the receiving system as consumer (added in 1.1).

<a id="sec-security_and_classification"></a>

# Security and Classification

The fact and the store, product and promotion dimensions are Internal. The loyalty member dimension is Confidential: it holds a pseudonymous key and segments, and its link to a person exists only in the customer data product. Access to it is granted per role through the catalog.

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

Sales lines are kept for seven years plus the current year, the period for accounting records. The three old sales tables are retired over the six months after go-live [1]. Dimension versions are never deleted while a fact points to them.

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

The model took 11 weeks with four engineers. Queries by store managers on the wide tables run in a median of two seconds [1]. The semantic layer will read the star for its metrics; the definition of net sales is decided there, not here.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 4.6: Worked Example — Building the Sales Star*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch04-data-modeling-in-practice.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 4.1: Dimensional Models Built*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch04-data-modeling-in-practice.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 4.2: Slowly Changing Dimensions*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch04-data-modeling-in-practice.qmd
4. DocForge data engineering examples (2026). *Bananas with the targets of a garden hose: illustrative assumptions (cases/keys-and-definitions/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 4.4: Wide Tables and One Big Table*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch04-data-modeling-in-practice.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 3.2: SQL Well Written*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch03-working-with-databases-from-code.qmd
