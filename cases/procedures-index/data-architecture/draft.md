# Data Architecture: The Store Procedures Index

*From 38,000 documents to 410,000 passages that carry their permissions, and the rule that what is withdrawn leaves*

2028-08-01
<a id="sec-scope"></a>

# Scope

This document describes the data of the store procedures index: what it holds, where each part
comes from, who owns it and how it stays fresh, permissioned and valid. The store knowledge assistant
retrieves from this index to answer staff questions about procedures such as refrigeration checks,
opening routines and returns [1].

The library holds about 38,000 documents in the 14 shared drives of the collaboration suite and a
document management system. Chunked, they produce about 410,000 passages. About 300 documents change
on a typical day, and permissions change on about 50 [1].

<a id="tbl-designs"></a>**Table 1.** Ingestion designs [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Built-in indexer of the search service | Fast start | Rejected for production: partial support for the drives, no contextual headers |
| Nightly full rebuild by own pipeline | Simple to reason about | Rejected: could not meet 15 minutes; nine hours per run |
| Incremental push pipeline with change feeds and permission sync | Fresh, permissioned, controllable | Chosen |

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Procedure owners own their documents and decide what is valid. The governance office owns the
permission rules. The data platform owns everything the pipeline produces: passages, vectors,
lineage and the index [1].

<a id="tbl-data-ownership"></a>**Table 2.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Platform | 4 | Data engineers, Governance office, Search specialist | Data engineers, Search specialist |
| Store operations | 3 | Head of store operations, Procedure owner | Data engineers, Search specialist |
| **Total** | **7** |  |  |

<a id="sec-conceptual_model"></a>

# Conceptual Model

<a id="fig-model"></a>

![A source document has one or more passages. Each passage refers to one permission set, one embedding model version and one ingestion run, The validity date on the document was added in version 1.1.](draft_files/diagram-1.svg)

Figure 1. Entity-relationship diagram: Documents, passages and what each passage carries

**A passage is the unit of retrieval and of permission.** Each one carries the header path of its
section, so that a passage about "temperature limits" knows it belongs to the refrigeration procedure
of a given store format. Each carries the permission set of its document, with inherited folder
permissions made explicit and groups resolved to stable identifiers, not display names
[2].

**A passage records the model that embedded it.** Vectors from different models are not comparable.
Recording the model version on each passage, and on the index, lets the pipeline cache embeddings by
content and model, and lets a later change of model be planned instead of discovered
[1] [3].

<a id="tbl-sizes"></a>**Table 3.** Sizes [1]

| Element | Size |
| :--- | :--- |
| Documents | About 38,000 |
| Passages | About 410,000 |
| Documents changed a day | About 300 |
| Documents whose permissions change a day | About 50 |
| Languages | Five |

<a id="tbl-data-catalog"></a>**Table 4.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Embedding model version | Platform | Search specialist | Search specialist |
| Index and alias | Platform | Search specialist | Search specialist |
| Ingestion run | Platform | Data engineers | Data engineers |
| Passage | Store operations | Head of store operations | Data engineers |
| Permission set | Platform | Governance office | Data engineers |
| Source document | Store operations | Procedure owner | Search specialist |
| Test question | Store operations | Head of store operations | Search specialist |

<a id="tbl-data-classification"></a>**Table 5.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Embedding model version | Internal | Model registry | Until no index uses it | Consistency |
| Index and alias | Internal | Search service | Old index two weeks after a switch | Availability |
| Ingestion run | Internal | Lineage store | Six years | Completeness |
| Passage | Internal | Procedures index | Until its document leaves scope | Completeness, Consistency |
| Permission set | Confidential | Drive and document system access lists, resolved by the identity provider | As long as a passage refers to it | Accuracy, Timeliness |
| Source document | Internal | Shared drives and document management system | As the source keeps it | Timeliness, Validity |
| Test question | Internal | Test set repository | Kept while the assistant runs | Accuracy |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

<a id="fig-flows"></a>

![Change feeds from the drives and the document system report changed content and permissions. Changed documents are extracted with a layout-aware extractor, split by structure with headers and embedded with a cached, versioned model. Passages with permission fields are upserted into the index; removed documents are deleted. A weekly reconciliation compares the index with the sources.](draft_files/diagram-2.svg)

Figure 2. Data flow diagram: The incremental pipeline, every 10 minutes

Change feeds give changed content and changed access lists every few minutes. Incremental runs every
10 minutes process only what changed; the weekly reconciliation catches the few changes that events
missed [2] [1]. Lineage events record every run: which document
versions went in, which passages came out and with which model [1].

<a id="tbl-measures"></a>**Table 6.** Measures at launch on 1 June 2028 (added in 1.1) [1]

| Measure | Value |
| :--- | :--- |
| First full ingestion | About 9 hours |
| Incremental run interval | 10 minutes |
| Content changes in answers within 15 minutes | 97% |
| Permission changes within 15 minutes | 99% |
| Recall at 10 on 120 pre-launch questions | 0.84 at launch |

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

Groups and memberships come from the identity provider. The index stores group identifiers; at query
time the assistant gets the user's groups from the identity provider and filters inside the search
query, so no hidden passage takes part in ranking [2].

<a id="sec-data_quality"></a>

# Data Quality

- **Freshness** is measured per document, from the source's modification time to availability in the index, with separate figures for content, permissions and deletions [2].
- **Permissions** are tested with real roles: role tests run in continuous integration on every change to the pipeline. (Added in 1.1) Unauthorized passages: 0, after a fix during the pilot [1].
- **Retrieval** is measured on a test set of 120 questions with judged passages, built before launch [1].

<a id="sec-metadata"></a>

# Metadata

Each passage keeps its source identifier and version, its header path, its permission set, its model
version and its run. (Added in 1.1) Each document keeps its validity date, shown beside each citation
in the assistant [1].

<a id="sec-security_and_classification"></a>

# Security and Classification

Passages are internal; permission sets are confidential because they reveal who may read what. Without
permission fields on every passage, a finance memo in the wrong drive becomes an answer for store
staff
[2].

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

Passages live as long as their document is in scope. Removed documents are deleted from the index in
the next run. Retention rules from governance apply to indexed content, and erasure requests reach
the index through the deletion orchestrator [2].

<a id="sec-archive"></a>

## The procedure that was withdrawn (added in 1.1)

On Thursday 13 July 2028, six weeks after launch, staff in one country received answers from a
refrigeration procedure that had been withdrawn two weeks earlier. The procedure had not been
deleted. Its owner had moved it to an archive folder in the same drive, and the change feed reported
a move, not a deletion. The pipeline treated moves as updates and kept indexing the archived
document. The weekly reconciliation did not catch it either, because the document still existed in a
source [1] [3].

<a id="tbl-scope"></a>**Table 7.** Scope rules after 13 July 2028 [1]

| Change | Effect |
| :--- | :--- |
| Archive folders and documents with an expired validity date are out of scope | Withdrawn content leaves the index |
| A move out of scope is treated as a deletion | The next run removes its passages |
| Owners receive a report of their documents in the index, with validity dates | Owners see what staff see |
| The assistant shows the validity date beside each citation | Staff can judge an answer's age |

A fresh index must also know what is no longer valid, not only what is new [1].

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

The pipeline writes to the search service through its push interface, by upsert, not through its
built-in indexer [4]. The assistant reads through an alias, never an index name, so
that an index can be rebuilt beside the live one and switched [3].

**Costs (added in 1.1).** Building the pipeline took ten weeks for two data engineers and a search specialist.
Running costs are about 3,500 euros a month: extraction compute, embeddings for changed passages and
the search service. The first full ingestion cost about 1,800 euros [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 21.6: Worked Example — Feeding the Store Procedures Index*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch21-building-ingestion-for-retrieval.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 21.5: Fresh and Permissioned Indexes*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch21-building-ingestion-for-retrieval.qmd
3. DocForge data engineering examples (2026). *An index that remembers what was withdrawn: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 21.4: Indexers and Push Interfaces*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch21-building-ingestion-for-retrieval.qmd
