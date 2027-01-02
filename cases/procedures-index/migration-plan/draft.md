# Migration Plan: Blue-Green Change of the Embedding Model

*A second index beside the live one, dual writes, an alias switch, and both sides of the model*

2029-07-30
<a id="sec-context_and_scope"></a>

# Context and Scope

The evaluation of June 2029 chose Candidate A: recall at 10 from 0.78 to 0.86 on 300 questions, and
from 0.64 to 0.83 in the weakest language. The current model will be retired by its provider in
eight months [1]. The index holds about 410,000 passages, updated every 10 minutes
with about 300 changed documents a day. The assistant must stay available, with permission filters,
during the change [1].

Vectors from different models are not comparable. A query embedded with one model cannot search an
index built with another, and a mixed index gives unpredictable results for as long as it is mixed
[2].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

Index A, built with the current model, behind the alias that the assistant reads. Four instances of
the query embedding service embed each question with the current model [1]
[3].

<a id="sec-target"></a>

# Target

Index B, built with Candidate A, behind the same alias. Every query embedded with Candidate A. Index A
removed after two weeks [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 1.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| EM-01 | Index B with the same schema, 1,024 dimensions, for Candidate A | Replatform | 1 | Low | Search specialist | Empty index with permission fields and model version | — |
| EM-02 | Start marker recorded; dual writes of every change to indexes A and B | Refactor | 1 | Medium | Data engineers | Every change after the marker written to both, each with its own model | EM-01 |
| EM-03 | Full re-embedding of about 410,000 passages into index B | Replatform | 2 | Medium | Data engineers | About 5 hours; counts match index A | EM-02 |
| EM-04 | Evaluation on index B: test set and role tests | Retain | 3 | Medium | Search specialist | Recall at 10 at least 0.86 on 300 questions; 0 unauthorized passages | EM-03 |
| EM-05 | Query embedding service configured for Candidate A on all instances | Refactor | 4 | Medium | Assistant team | Every instance reports the new model version (check added in 1.1) | EM-04 |
| EM-06 | Alias switched from A to B | Refactor | 4 | Low | Search specialist | No downtime; rollback is a switch back | EM-05 |
| EM-07 | Dual writes stopped and index A removed after two weeks | Retire | 5 | Low | Search specialist | Index A deleted; current model's cache cleared | EM-06 |

<a id="tbl-migration-strategies"></a>**Table 2.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 14.3% |
| Retain | 1 | 14.3% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 2 | 28.6% |
| Refactor | 3 | 42.9% |
| **Total** | **7** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 3.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | EM-01 — Index B with the same schema, 1,024 dimensions, for Candidate A; EM-02 — Start marker recorded; dual writes of every change to indexes A and B | 2 |
| 2 | EM-03 — Full re-embedding of about 410,000 passages into index B | 1 |
| 3 | EM-04 — Evaluation on index B: test set and role tests | 1 |
| 4 | EM-05 — Query embedding service configured for Candidate A on all instances; EM-06 — Alias switched from A to B | 2 |
| 5 | EM-07 — Dual writes stopped and index A removed after two weeks | 1 |

<a id="fig-bluegreen"></a>

![Sources feed the ingestion pipeline, which writes every change to both index A with the old model and index B with the new model. Index B is built by full re-embedding, then evaluated with the test set and role tests. The alias switches from A to B, and the query service embeds questions with the model of the index behind the alias.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Blue-green with dual writes

<a id="tbl-schedule"></a>**Table 4.** Schedule; durations from the handbook [1], dates assumed [3]

| Step | Date |
| :--- | :--- |
| Index B created; start marker recorded; dual writes begin | Sunday 8 July, 06:00 |
| Full re-embedding into index B, about five hours | Sunday 8 July |
| Evaluation with the test set and role tests, two days | Sunday 8 and Monday 9 July |
| Alias switched to index B | Tuesday 10 July, morning |
| Dual writes stopped, index A removed | Tuesday 24 July |

<a id="sec-dependencies"></a>

# Dependencies

- Dual writes start from a recorded marker, before the full build reads the sources, so that no change made during the build is missed [2].
- The query embedding service must use the new model on every instance at the moment of the switch.
- Role tests must confirm that permission filters work on index B before any user reaches it [1].

<a id="sec-cutover"></a>

# Cutover

The cutover is one alias switch, on a Tuesday morning, when store questions are few and the team is
present. The query service changes model in the same release [1] [3].

<a id="sec-rollback"></a>

# Rollback

For two weeks, rollback is a switch of the alias back to index A, which dual writes have kept
current, together with the query service's previous configuration [2]. Rollback
was not used [1].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

- Passage counts in index B match index A.
- Recall at 10 on the 300 questions at least 0.86; weakest language at least 0.80.
- Zero unauthorized passages in role tests on index B.
- (Added in 1.1) Every query instance reports the new model version after the release.

**Results.**

<a id="tbl-results"></a>**Table 5.** Results [1]

| Measure | Old model | New model |
| :--- | :--- | :--- |
| Recall at 10 (all languages) | 0.78 | 0.86 |
| Recall at 10 (weakest language) | 0.64 | 0.83 |
| Re-embedding time | Not applicable | About 5 h |
| Downtime | Not applicable | 0 |
| Rollback used | Not applicable | No |

**Costs.** Re-embedding cost about 1,200 euros. Running both indexes for two weeks and two days added
about 900 euros [1].

<a id="sec-decommissioning"></a>

# Decommissioning

Index A was removed on Tuesday 24 July 2029, two weeks after the switch. Dual writes stopped the same
day [1] [3].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 6.** Risks [2] [1]

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Changes during the build missed | Index B stale at switch | Dual writes from a recorded marker |
| Permission filter broken on the new schema | Hidden passages shown | Role tests before the switch |
| Queries embedded with the wrong model | Unrelated passages, no error | (1.1) Model version on every query, checked against the index |
| Cost of two indexes | About 900 euros | Old index kept two weeks only |

<a id="sec-instance"></a>

## The instance that kept the old model (added in 1.1)

On Thursday 12 July, the second day after the switch, the query embedding service still used the old
model for about 8% of requests. One of four service instances had not picked up the new
configuration because it had been restarted from an old image; it had joined late and received a
smaller share of traffic. Its queries, embedded with the old model, searched the new index without an
error, because the dimensions matched, and returned unrelated passages. Users of that instance received poor
answers. Monitoring showed a rise in queries with very low top similarity scores, which led the team
to the instance [1] [3].

<a id="tbl-instance"></a>**Table 7.** Changes after 12 July [1]

| Change | State on 30 July |
| :--- | :--- |
| The image fixed and the instance redeployed | Done on 12 July |
| Every query carries the model version used to embed it; the search layer rejects a query whose version does not match the index | Live |
| The deployment pipeline compares the configured model version across all instances after each release | Live |

A model change touches two sides, the index and the queries, and both must switch together
[1]. Store staff in the two weak languages are asked again in the next quarterly
survey.

<a id="sec-communication"></a>

# Communication

- Store operations announced better answers in the two weak languages after the switch, not before it.
- The assistant team was told of the switch window a week ahead (in 1.1: and of the model version check).

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 22.6: Worked Example — Changing the Embedding Model*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch22-working-with-vector-and-search-stores.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 22.3: Re-Indexing and Embedding Model Changes*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch22-working-with-vector-and-search-stores.qmd
3. DocForge data engineering examples (2026). *An index that remembers what was withdrawn: illustrative assumptions (cases/procedures-index/assumptions.yaml)*.
