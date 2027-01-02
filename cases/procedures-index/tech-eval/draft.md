# Technology Evaluation: Embedding Model for the Store Procedures Index

2029-06-18
<a id="sec-context_and_question"></a>

# Context and Question

A year after launch, the store assistant's embedding model is weak in two of the five languages, and
its provider will retire it in eight months. The index holds about 410,000 passages, updated every 10
minutes with about 300 changed documents a day. The assistant must stay available, with permission
filters, during any change [1].

The test set has grown to 300 questions with judged passages in five languages. On it, the model in
use scores 0.78 recall at 10, below the 0.84 measured on the 120 launch questions. The model did not
get worse; the test grew harder and broader, and the new figure is the baseline [1].

<a id="tbl-approaches"></a>**Table 1.** Approaches [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Keep the current model until retirement | No work now | Rejected: weak languages hurt staff now, and the deadline would force a rushed change |
| Re-embed in place, document by document | No second index | Rejected: mixed vectors for days, unpredictable results |
| Test candidates, then blue-green with dual writes | Measured choice, no downtime, rollback | Chosen |

This document is the first step of the chosen approach: test candidates. The migration plan of this
case covers the change itself.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

- **Current model**: in use since launch; weak in two languages; retired by its provider in eight months [1].
- **Candidate A**: a multilingual hosted model with the same vector dimension as today, 1,024 [1] [2].
- **Candidate B**: a hosted model of the current provider's new generation, also 1,024 dimensions [2].
- **Candidate C**: an open-weight model run on the platform's own compute [2].

The candidates are not named, because model names and offers change within months. Section 22.4 of
the handbook lists, as labelled examples, tools that run retrieval evaluations like this one
[3].

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

Retrieval quality carries 55% of the weight, split between all languages and the two weakest,
because staff in those languages are the reason to change now. Support horizon carries 15%: a model
retired again in a year would repeat the work. Latency, cost and index size share the rest
[2].

<a id="tbl-recall"></a>**Table 2.** Measurements on the 300-question test set; the current model's and Candidate A's recall and Candidate A's re-embedding from the handbook [1], the rest assumed [2]

| Measure | Current model | Candidate A | Candidate B | Candidate C |
| :--- | :--- | :--- | :--- | :--- |
| Recall at 10, all languages | 0.78 | 0.86 | 0.82 | 0.81 |
| Recall at 10, weakest language | 0.64 | 0.83 | 0.71 | 0.68 |
| Query embedding latency, p95 | 45 ms | 70 ms | 45 ms | 90 ms |
| Vector dimension | 1,024 | 1,024 | 1,024 | 768 |
| Full re-embedding | Not applicable | About 1,200 EUR, about 5 h | About 700 EUR, about 4 h | About 400 EUR of compute, about 9 h |
| Running cost of embeddings a month | About 300 EUR | About 450 EUR | About 300 EUR | About 1,100 EUR (own hosting) |
| Provider support | Retired in eight months | Announced for at least two years | Announced for at least two years | Open weights; we operate it |

Recall is measured with the queries embedded by the same model as the passages, on a full test index
per candidate, with the permission filter of a store role applied, as in production
[3] [2].

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Current model | Candidate A | Candidate B | Candidate C |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Recall at 10 on 300 questions (all languages) | Functional suitability | 30% | 3 | 5 | 4 | 3 |
| Recall at 10 in the weakest language | Functional suitability | 25% | 1 | 4 | 1 | 1 |
| Provider support horizon | Maintainability | 15% | 1 | 4 | 4 | 3 |
| Query embedding latency | Performance efficiency | 10% | 4 | 3 | 4 | 2 |
| Re-embedding and running cost | Cost | 10% | 5 | 3 | 4 | 2 |
| Vector dimension and index size | Performance efficiency | 10% | 3 | 3 | 3 | 4 |
| **Weighted Total** |  |  | 2.50 | **4.00** | 3.15 | 2.40 |
| **Rank** |  |  | 3 | **1** | 2 | 4 |

Each score follows the measurements above on the scale of 1 to 5: for recall, 0.70 or less scores 1 and each 0.04 above adds a point; for the other rows, the best value scores highest [2].

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

Candidate A stays first if the weight of the weakest languages falls from 25 to 10 and the 15 points
move to cost: 3.85 against 3.60 for Candidate B, because its lead on recall in all languages still
exceeds Candidate B's advantage on cost. With the weights above, the scores are 4.00, 3.15, 2.50 and
2.40. Candidate B would become first only if recall in all languages counted less than
cost, which the head of store operations rejected [2].

<a id="sec-recommendation"></a>

# Recommendation

We recommend adopting **Candidate A**. It raised recall at 10 from 0.78 to 0.86 overall, with the
largest gains in the two weak languages, from 0.64 to 0.83 in the weakest [1]. The
change is made blue-green, with dual writes, two days of evaluation and the old index kept for two
weeks.

**Costs.** The evaluation took a week of one engineer and two days of expert review. Re-embedding
with Candidate A is estimated at about 1,200 euros and about five hours [1].

<a id="sec-risks"></a>

# Risks and Mitigations

- **Candidate A**: vectors of two models cannot be mixed in one index, even with the same dimension. Mitigation: build a new index beside the live one and switch an alias [4].
- **Candidate A**: because the dimensions match, a query embedded with the wrong model searches the new index without an error and returns unrelated passages. Mitigation: the query service changes model in the same release as the alias switch [4].

<a id="sec-references"></a>

# References

- *Data Engineering Handbook*, Section 22.3 on re-indexing and embedding model changes [4] and Section 22.4 on testing retrieval [3].
- The case's migration plan for the blue-green change.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 22.6: Worked Example — Changing the Embedding Model*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch22-working-with-vector-and-search-stores.qmd
2. DocForge data engineering examples (2026). *An index that remembers what was withdrawn: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 22.4: Testing Retrieval*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch22-working-with-vector-and-search-stores.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 22.3: Re-Indexing and Embedding Model Changes*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch22-working-with-vector-and-search-stores.qmd
