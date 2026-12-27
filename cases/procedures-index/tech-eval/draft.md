---
title: "Technology Evaluation: Embedding Model for the Store Procedures Index"
doc_type: tech-eval
question: "Which embedding model should the store procedures index use before the current model is retired?"
options:
  - "Current model"
  - "Candidate A"
  - "Candidate B"
  - "Candidate C"
scale: 1-5
recommendation: "Candidate A"
language: en
date: "2029-06-18"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Search specialist, data platform"
  reviewers:
    - "Head of store operations"
    - "Store staff reviewers in five languages"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2029-06-18"
      author: "Search specialist, data platform"
      changes: "Evaluation of three candidates against the current model on the 300-question test set"
---

# Context and Question {#sec-context_and_question}

A year after launch, the store assistant's embedding model is weak in two of the five languages, and
its provider will retire it in eight months. The index holds about 410,000 passages, updated every 10
minutes with about 300 changed documents a day. The assistant must stay available, with permission
filters, during any change [@proc-handbook-22-6].

The test set has grown to 300 questions with judged passages in five languages. On it, the model in
use scores 0.78 recall at 10, below the 0.84 measured on the 120 launch questions. The model did not
get worse; the test grew harder and broader, and the new figure is the baseline [@proc-handbook-22-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Keep the current model until retirement | No work now | Rejected: weak languages hurt staff now, and the deadline would force a rushed change |
| Re-embed in place, document by document | No second index | Rejected: mixed vectors for days, unpredictable results |
| Test candidates, then blue-green with dual writes | Measured choice, no downtime, rollback | Chosen |

: Approaches [@proc-handbook-22-6] {#tbl-approaches}

This document is the first step of the chosen approach: test candidates. The migration plan of this
case covers the change itself.

<!-- standards -->

# Evaluated Options {#sec-options}

- **Current model**: in use since launch; weak in two languages; retired by its provider in eight months [@proc-handbook-22-6].
- **Candidate A**: a multilingual hosted model with the same vector dimension as today, 1,024 [@proc-handbook-22-6] [@proc-assumptions].
- **Candidate B**: a hosted model of the current provider's new generation, also 1,024 dimensions [@proc-assumptions].
- **Candidate C**: an open-weight model run on the platform's own compute [@proc-assumptions].

The candidates are not named, because model names and offers change within months. Section 22.4 of
the handbook lists, as labelled examples, tools that run retrieval evaluations like this one
[@proc-handbook-22-4].

# Criteria and Weights {#sec-criteria_and_weights}

Retrieval quality carries 55% of the weight, split between all languages and the two weakest,
because staff in those languages are the reason to change now. Support horizon carries 15%: a model
retired again in a year would repeat the work. Latency, cost and index size share the rest
[@proc-assumptions].

| Measure | Current model | Candidate A | Candidate B | Candidate C |
| :--- | :--- | :--- | :--- | :--- |
| Recall at 10, all languages | 0.78 | 0.86 | 0.82 | 0.81 |
| Recall at 10, weakest language | 0.64 | 0.83 | 0.71 | 0.68 |
| Query embedding latency, p95 | 45 ms | 70 ms | 45 ms | 90 ms |
| Vector dimension | 1,024 | 1,024 | 1,024 | 768 |
| Full re-embedding | Not applicable | About 1,200 EUR, about 5 h | About 700 EUR, about 4 h | About 400 EUR of compute, about 9 h |
| Running cost of embeddings a month | About 300 EUR | About 450 EUR | About 300 EUR | About 1,100 EUR (own hosting) |
| Provider support | Retired in eight months | Announced for at least two years | Announced for at least two years | Open weights; we operate it |

: Measurements on the 300-question test set; the current model's and Candidate A's recall and Candidate A's re-embedding from the handbook [@proc-handbook-22-6], the rest assumed [@proc-assumptions] {#tbl-recall}

Recall is measured with the queries embedded by the same model as the passages, on a full test index
per candidate, with the permission filter of a store role applied, as in production
[@proc-handbook-22-4] [@proc-assumptions].

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

Each score follows the measurements above on the scale of 1 to 5: for recall, 0.70 or less scores 1 and each 0.04 above adds a point; for the other rows, the best value scores highest [@proc-assumptions].

# Sensitivity Analysis {#sec-sensitivity_analysis}

Candidate A stays first if the weight of the weakest languages falls from 25 to 10 and the 15 points
move to cost: 3.85 against 3.60 for Candidate B, because its lead on recall in all languages still
exceeds Candidate B's advantage on cost. With the weights above, the scores are 4.00, 3.15, 2.50 and
2.40. Candidate B would become first only if recall in all languages counted less than
cost, which the head of store operations rejected [@proc-assumptions].

# Recommendation {#sec-recommendation}

We recommend adopting **Candidate A**. It raised recall at 10 from 0.78 to 0.86 overall, with the
largest gains in the two weak languages, from 0.64 to 0.83 in the weakest [@proc-handbook-22-6]. The
change is made blue-green, with dual writes, two days of evaluation and the old index kept for two
weeks.

**Costs.** The evaluation took a week of one engineer and two days of expert review. Re-embedding
with Candidate A is estimated at about 1,200 euros and about five hours [@proc-handbook-22-6].

# Risks and Mitigations {#sec-risks}

- **Candidate A**: vectors of two models cannot be mixed in one index, even with the same dimension. Mitigation: build a new index beside the live one and switch an alias [@proc-handbook-22-3].
- **Candidate A**: because the dimensions match, a query embedded with the wrong model searches the new index without an error and returns unrelated passages. Mitigation: the query service changes model in the same release as the alias switch [@proc-handbook-22-3].

# References {#sec-references}

- *Data Engineering Handbook*, Section 22.3 on re-indexing and embedding model changes [@proc-handbook-22-3] and Section 22.4 on testing retrieval [@proc-handbook-22-4].
- The case's migration plan for the blue-green change.
