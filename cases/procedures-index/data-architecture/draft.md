---
title: "Data Architecture: The Store Procedures Index"
doc_type: data-architecture
subtitle: "From 38,000 documents to 410,000 passages that carry their permissions, and the rule that what is withdrawn leaves"
organisation: "Quillmere Retail Group, data platform and store operations"
language: en
date: "2028-08-01"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Search specialist, data platform"
  reviewers:
    - "Governance office"
    - "Head of store operations"
    - "Procedure owners' representative (version 1.1)"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2028-01-15"
      author: "Search specialist, data platform"
      changes: "Index model, incremental push pipeline, permission fields, freshness objective, weekly reconciliation"
    - version: "1.1.0"
      date: "2028-08-01"
      author: "Search specialist, data platform"
      changes: "After a withdrawn refrigeration procedure was found in answers on 13 July 2028: scope rules, moves out of scope treated as deletions, owner reports, validity beside each citation. Sections marked \"added in 1.1\" are new"
---

# Scope {#sec-scope}

This document describes the data of the store procedures index: what it holds, where each part
comes from, who owns it and how it stays fresh, permissioned and valid. The store knowledge assistant
retrieves from this index to answer staff questions about procedures such as refrigeration checks,
opening routines and returns [@proc-handbook-21-6].

The library holds about 38,000 documents in the 14 shared drives of the collaboration suite and a
document management system. Chunked, they produce about 410,000 passages. About 300 documents change
on a typical day, and permissions change on about 50 [@proc-handbook-21-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Built-in indexer of the search service | Fast start | Rejected for production: partial support for the drives, no contextual headers |
| Nightly full rebuild by own pipeline | Simple to reason about | Rejected: could not meet 15 minutes; nine hours per run |
| Incremental push pipeline with change feeds and permission sync | Fresh, permissioned, controllable | Chosen |

: Ingestion designs [@proc-handbook-21-6] {#tbl-designs}

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Procedure owners own their documents and decide what is valid. The governance office owns the
permission rules. The data platform owns everything the pipeline produces: passages, vectors,
lineage and the index [@proc-handbook-21-6].

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

```diagram
type: er-diagram
id: fig-model
title: "Documents, passages and what each passage carries"
alt: "A source document has one or more passages. Each passage refers to one permission set, one embedding model version and one ingestion run, The validity date on the document was added in version 1.1."
entities:
  - {id: doc, name: source_document, attributes: ["PK source_id", "source_version", "path, folder", "owner", "valid_until (1.1)"], at: [0, 0]}
  - {id: pas, name: passage, attributes: ["PK passage_id", "FK source_id", "FK permission_set_id", "FK model_version", "FK run_id", "header, text, vector"], at: [1, 0]}
  - {id: perm, name: permission_set, attributes: ["PK permission_set_id", "group ids (resolved)", "inherited from folder"], at: [1, 1]}
  - {id: model, name: model_version, attributes: ["PK model_version", "dimension", "provider retirement date"], at: [2, 1]}
  - {id: run, name: ingestion_run, attributes: ["PK run_id", "started, ended", "documents, passages"], at: [2, 0]}
relations:
  - {from: doc, to: pas, from_cardinality: one, to_cardinality: one-or-many, label: is split into}
  - {from: perm, to: pas, from_cardinality: one, to_cardinality: zero-or-many, label: guards}
  - {from: model, to: pas, from_cardinality: one, to_cardinality: zero-or-many, label: embeds}
  - {from: run, to: pas, from_cardinality: one, to_cardinality: zero-or-many, label: writes}
```

**A passage is the unit of retrieval and of permission.** Each one carries the header path of its
section, so that a passage about "temperature limits" knows it belongs to the refrigeration procedure
of a given store format. Each carries the permission set of its document, with inherited folder
permissions made explicit and groups resolved to stable identifiers, not display names
[@proc-handbook-21-5].

**A passage records the model that embedded it.** Vectors from different models are not comparable.
Recording the model version on each passage, and on the index, lets the pipeline cache embeddings by
content and model, and lets a later change of model be planned instead of discovered
[@proc-handbook-21-6] [@proc-assumptions].

| Element | Size |
| :--- | :--- |
| Documents | About 38,000 |
| Passages | About 410,000 |
| Documents changed a day | About 300 |
| Documents whose permissions change a day | About 50 |
| Languages | Five |

: Sizes [@proc-handbook-21-6] {#tbl-sizes}

<!-- data-catalog -->

# Data Flows and Lineage {#sec-data_flows_and_lineage}

```diagram
type: dataflow
id: fig-flows
orientation: portrait
title: "The incremental pipeline, every 10 minutes"
alt: "Change feeds from the drives and the document system report changed content and permissions. Changed documents are extracted with a layout-aware extractor, split by structure with headers and embedded with a cached, versioned model. Passages with permission fields are upserted into the index; removed documents are deleted. A weekly reconciliation compares the index with the sources."
elements:
  - {id: src, kind: external, label: "14 drives and document system", at: [0, 0]}
  - {id: ext, kind: process, label: "1. Extract and chunk", at: [1, 0]}
  - {id: rec, kind: process, label: "3. Weekly reconciliation", at: [0, 1]}
  - {id: emb, kind: process, label: "2. Embed, add permissions", at: [2, 0]}
  - {id: idx, kind: store, label: "D1 Procedures index", at: [1, 1]}
  - {id: lin, kind: store, label: "D2 Lineage of runs", at: [2, 1]}
relations:
  - {from: src, to: ext, label: "Changes, every 10 min"}
  - {from: src, to: rec, label: "Full listing"}
  - {from: ext, to: emb, label: "Passages"}
  - {from: emb, to: idx, label: "Upserts, deletes"}
  - {from: emb, to: lin, label: "Run events"}
  - {from: rec, to: idx, label: "Repairs"}
```

Change feeds give changed content and changed access lists every few minutes. Incremental runs every
10 minutes process only what changed; the weekly reconciliation catches the few changes that events
missed [@proc-handbook-21-5] [@proc-handbook-21-6]. Lineage events record every run: which document
versions went in, which passages came out and with which model [@proc-handbook-21-6].

| Measure | Value |
| :--- | :--- |
| First full ingestion | About 9 hours |
| Incremental run interval | 10 minutes |
| Content changes in answers within 15 minutes | 97% |
| Permission changes within 15 minutes | 99% |
| Recall at 10 on 120 pre-launch questions | 0.84 at launch |

: Measures at launch on 1 June 2028 (added in 1.1) [@proc-handbook-21-6] {#tbl-measures}

# Master and Reference Data {#sec-master_and_reference_data}

Groups and memberships come from the identity provider. The index stores group identifiers; at query
time the assistant gets the user's groups from the identity provider and filters inside the search
query, so no hidden passage takes part in ranking [@proc-handbook-21-5].

# Data Quality {#sec-data_quality}

- **Freshness** is measured per document, from the source's modification time to availability in the index, with separate figures for content, permissions and deletions [@proc-handbook-21-5].
- **Permissions** are tested with real roles: role tests run in continuous integration on every change to the pipeline. (Added in 1.1) Unauthorized passages: 0, after a fix during the pilot [@proc-handbook-21-6].
- **Retrieval** is measured on a test set of 120 questions with judged passages, built before launch [@proc-handbook-21-6].

# Metadata {#sec-metadata}

Each passage keeps its source identifier and version, its header path, its permission set, its model
version and its run. (Added in 1.1) Each document keeps its validity date, shown beside each citation
in the assistant [@proc-handbook-21-6].

# Security and Classification {#sec-security_and_classification}

Passages are internal; permission sets are confidential because they reveal who may read what. Without
permission fields on every passage, a finance memo in the wrong drive becomes an answer for store
staff
[@proc-handbook-21-5].

# Retention and Lifecycle {#sec-retention_and_lifecycle}

Passages live as long as their document is in scope. Removed documents are deleted from the index in
the next run. Retention rules from governance apply to indexed content, and erasure requests reach
the index through the deletion orchestrator [@proc-handbook-21-5].

## The procedure that was withdrawn (added in 1.1) {#sec-archive}

On Thursday 13 July 2028, six weeks after launch, staff in one country received answers from a
refrigeration procedure that had been withdrawn two weeks earlier. The procedure had not been
deleted. Its owner had moved it to an archive folder in the same drive, and the change feed reported
a move, not a deletion. The pipeline treated moves as updates and kept indexing the archived
document. The weekly reconciliation did not catch it either, because the document still existed in a
source [@proc-handbook-21-6] [@proc-assumptions].

| Change | Effect |
| :--- | :--- |
| Archive folders and documents with an expired validity date are out of scope | Withdrawn content leaves the index |
| A move out of scope is treated as a deletion | The next run removes its passages |
| Owners receive a report of their documents in the index, with validity dates | Owners see what staff see |
| The assistant shows the validity date beside each citation | Staff can judge an answer's age |

: Scope rules after 13 July 2028 [@proc-handbook-21-6] {#tbl-scope}

A fresh index must also know what is no longer valid, not only what is new [@proc-handbook-21-6].

# Integration and Interoperability {#sec-integration_and_interoperability}

The pipeline writes to the search service through its push interface, by upsert, not through its
built-in indexer [@proc-handbook-21-4]. The assistant reads through an alias, never an index name, so
that an index can be rebuilt beside the live one and switched [@proc-assumptions].

**Costs (added in 1.1).** Building the pipeline took ten weeks for two data engineers and a search specialist.
Running costs are about 3,500 euros a month: extraction compute, embeddings for changed passages and
the search service. The first full ingestion cost about 1,800 euros [@proc-handbook-21-6].
