---
title: An index that remembers what was withdrawn
summary: Store staff asked an assistant about refrigeration checks and got answers from a procedure withdrawn two weeks earlier; a year later, one service instance in four searched a new index with an old model. Three documents follow the team that feeds the store procedures index from 38,000 documents to every answer.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch21-building-ingestion-for-retrieval.qmd
  section: "21.1, 21.4, 21.5, 21.6, 22.3, 22.4, 22.6"
---
# An index that remembers what was withdrawn

This is the brief that the search and data engineers behind Quillmere Retail Group's store knowledge
assistant work from. Facts marked *(handbook 21.6)* or similar come from the section of the *Data
Engineering Handbook* named in brackets. Figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 own stores and 62 franchise stores in nine countries, in five
languages. Its store knowledge assistant answers staff questions about procedures such as
refrigeration checks, opening routines and returns, citing the passages it used *(handbook 21.6)*.
The assistant retrieves from an index fed by a pipeline that the data platform owns. This case
follows that pipeline from its design in late 2027 to a change of embedding model in July 2029.

## 2. Business context and drivers

- **A procedure is an instruction.** Staff act on what the assistant says; an answer from an outdated procedure can make them do the wrong thing *(handbook 21.5)*.
- **Permissions must hold.** The governance office requires that answers respect document permissions *(handbook 21.6)*.
- **Fresh within 15 minutes.** Changes in the library must appear in answers within 15 minutes *(handbook 21.6)*.
- **Models expire.** Embedding models are retired by their providers, with months of notice *(handbook 22.3)*.

## 3. Current state

| Area | November 2027 |
| --- | --- |
| Library | About 38,000 documents in 14 shared drives of the collaboration suite and a document management system *(handbook 21.6)* |
| Change rate | About 300 documents a day; permissions change on about 50 *(handbook 21.6)* |
| Passages after chunking | About 410,000 *(handbook 21.6)* |
| Search service | Managed search with vector and keyword search and a built-in indexer *(handbook 21.6)* |
| Test set | None yet *(handbook 21.6)* |

The search service is not named in the handbook. Readers may picture a managed service such as
Azure AI Search, Elasticsearch or OpenSearch, which Section 21.4 lists as market examples of December
2026; the names are labelled examples, and nothing in this case depends on one product.

## 4. The problem

*How does an index stay fresh, permissioned and right about what no longer applies, through a change
of the model that built it?* Freshness and permissions can be measured. Validity and model versions
fail quietly: every passage is still there, and every query still returns something.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Fresh answers | Content changes in answers within 15 minutes | Not measured | At least 95% *(target assumed)* |
| Permissions hold | Permission changes within 15 minutes | Not measured | At least 99% *(target assumed)* |
| No hidden passage shown | Unauthorized passages in role tests | Not measured | 0 *(handbook 21.6)* |
| Good retrieval | Recall at 10 on the test set | None | At least 0.80 *(target assumed)* |
| Model changes without downtime | Minutes unavailable during a model change | Not done | 0 *(handbook 22.6)* |

## 6. Scope

**In scope:** the ingestion pipeline from the drives and the document system to the index, the index's
data model, and the change of embedding model.

**Out of scope:** the choice of search store and the permission model of the library, which the data
architecture and governance teams decide; the assistant's prompts and answer generation.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of store operations | Correct, current answers for staff | Sponsor (A) |
| Procedure owners | Their documents shown, with validity | Own content and its validity (R) |
| Data engineers (two) and a search specialist | A pipeline that meets its targets | Author the documents (R) |
| Governance office | Permissions respected; withdrawn content gone | Sets freshness and permission rules (C, veto) |
| Store staff in five languages | Answers in their language | Judge passages for the test set (C) |
| Platform operations | Two indexes for a few weeks, not months | Approve the switch (C) |

## 8. Requirements

1. Describe the data the index holds and how documents, passages, permissions and models relate.
2. Choose an embedding model before the current one is retired, on measured recall.
3. Change the embedding model without downtime and with a rollback.

## 9. Constraints

- The pipeline runs every 10 minutes; a full rebuild takes about nine hours *(handbook 21.6)*.
- Vectors from different models are not comparable; a query must be embedded with the index's model *(handbook 22.3)*.
- Permission filters apply inside the search query, not after it *(handbook 21.5)*.

## 10. Assumptions and open questions

The calendar, the targets and some details of each event are illustrative; `assumptions.yaml` lists
them.

## 11. What is asked of the team

1. A **data architecture** of the procedures index.
2. A **technology evaluation** of embedding models.
3. A **migration plan** for the blue-green change of model.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Data architecture: the procedures index | Requirement 1 | 15 January 2028 | 1 August 2028 |
| Technology evaluation: embedding models | Requirement 2 | 18 June 2029 | 18 June 2029 |
| Migration plan: blue-green change of model | Requirement 3 | 25 June 2029 | 30 July 2029 |

## Trade-offs accepted

- Running costs of about 3,500 euros a month for extraction, embeddings of changed passages and the search service *(handbook 21.6)*.
- A weekly reconciliation, because change feeds miss a few events *(handbook 21.6)*.
- Two indexes for two weeks and two days after a model change, about 900 euros *(handbook 22.6)*.

## What happened

- **November 2027 to January 2028.** Ten weeks of work by two data engineers and a search specialist built the incremental pipeline *(handbook 21.6; months assumed)*.
- **7 February to 30 April 2028.** Pilot in a first set of stores; the role tests found unauthorized passages, fixed before launch *(handbook 21.6; dates and timing of the fix assumed)*.
- **Thursday 1 June 2028.** The whole library opened, after a first full ingestion of about nine hours costing about 1,800 euros. Recall at 10 was 0.84 on 120 questions *(handbook 21.6; date assumed)*.
- **Thursday 13 July 2028.** Staff in one country received answers from a refrigeration procedure withdrawn two weeks earlier and moved to an archive folder *(handbook 21.6; date assumed)*.
- **June 2029.** On 300 questions in five languages, the model in use scored 0.78, and its provider announced retirement in eight months. Three candidates were tested *(handbook 22.6)*.
- **Tuesday 10 July 2029.** The index alias switched to a new index built with the new model, recall 0.86 *(handbook 22.6; date assumed)*.
- **Thursday 12 July 2029.** About 8% of queries were still embedded with the old model by one instance restarted from an old image *(handbook 22.6; date assumed)*.

## Provenance

The facts come from Sections 21.1, 21.4, 21.5, 21.6, 22.3, 22.4 and 22.6 of the *Data Engineering
Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html)
- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)
- *Data architecture cases*: [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html)
