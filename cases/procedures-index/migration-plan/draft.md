---
title: "Migration Plan: Blue-Green Change of the Embedding Model"
subtitle: "A second index beside the live one, dual writes, an alias switch, and both sides of the model"
doc_type: "migration-plan"
program: "Embedding model change 2029, store procedures index"
version: "1.1.0"
status: "Approved"
owner: "Search specialist, data platform"
start: "2029-07-08"
end: "2029-07-24"
language: "en"
date: "2029-07-30"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Search specialist, data platform"
  reviewers:
    - "Assistant team"
    - "Platform operations"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2029-06-25"
      author: "Search specialist, data platform"
      changes: "Blue-green change to Candidate A with dual writes, evaluation, alias switch and two weeks of rollback"
    - version: "1.1.0"
      date: "2029-07-30"
      author: "Search specialist, data platform"
      changes: "After one query instance kept the old model on 12 July: model version on every query, version check across instances after each release, results. Sections marked \"added in 1.1\" are new"
---

# Context and Scope {#sec-context_and_scope}

The evaluation of June 2029 chose Candidate A: recall at 10 from 0.78 to 0.86 on 300 questions, and
from 0.64 to 0.83 in the weakest language. The current model will be retired by its provider in
eight months [@proc-handbook-22-6]. The index holds about 410,000 passages, updated every 10 minutes
with about 300 changed documents a day. The assistant must stay available, with permission filters,
during the change [@proc-handbook-22-6].

Vectors from different models are not comparable. A query embedded with one model cannot search an
index built with another, and a mixed index gives unpredictable results for as long as it is mixed
[@proc-handbook-22-3].

<!-- standards -->

# Baseline {#sec-baseline}

Index A, built with the current model, behind the alias that the assistant reads. Four instances of
the query embedding service embed each question with the current model [@proc-handbook-22-6]
[@proc-assumptions].

# Target {#sec-target}

Index B, built with Candidate A, behind the same alias. Every query embedded with Candidate A. Index A
removed after two weeks [@proc-handbook-22-6].

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

```diagram
type: dataflow
id: fig-bluegreen
orientation: portrait
title: "Blue-green with dual writes"
alt: "Sources feed the ingestion pipeline, which writes every change to both index A with the old model and index B with the new model. Index B is built by full re-embedding, then evaluated with the test set and role tests. The alias switches from A to B, and the query service embeds questions with the model of the index behind the alias."
elements:
  - {id: src, kind: external, label: "38,000 source documents", at: [0, 0]}
  - {id: dual, kind: process, label: "1. Dual writes from marker", at: [1, 0]}
  - {id: a, kind: store, label: "D1 Index A, old model", at: [2, 0]}
  - {id: b, kind: store, label: "D2 Index B, new model", at: [2, 1]}
  - {id: eval, kind: process, label: "2. Test set and role tests", at: [3, 1]}
  - {id: sw, kind: external, label: "Alias switch, Tuesday", at: [3, 0]}
relations:
  - {from: src, to: dual, label: "Changes"}
  - {from: dual, to: a, label: "Old vectors"}
  - {from: dual, to: b, label: "New vectors"}
  - {from: b, to: eval, label: "Passages"}
  - {from: eval, to: sw, label: "Go"}
```

| Step | Date |
| :--- | :--- |
| Index B created; start marker recorded; dual writes begin | Sunday 8 July, 06:00 |
| Full re-embedding into index B, about five hours | Sunday 8 July |
| Evaluation with the test set and role tests, two days | Sunday 8 and Monday 9 July |
| Alias switched to index B | Tuesday 10 July, morning |
| Dual writes stopped, index A removed | Tuesday 24 July |

: Schedule; durations from the handbook [@proc-handbook-22-6], dates assumed [@proc-assumptions] {#tbl-schedule}

# Dependencies {#sec-dependencies}

- Dual writes start from a recorded marker, before the full build reads the sources, so that no change made during the build is missed [@proc-handbook-22-3].
- The query embedding service must use the new model on every instance at the moment of the switch.
- Role tests must confirm that permission filters work on index B before any user reaches it [@proc-handbook-22-6].

# Cutover {#sec-cutover}

The cutover is one alias switch, on a Tuesday morning, when store questions are few and the team is
present. The query service changes model in the same release [@proc-handbook-22-6] [@proc-assumptions].

# Rollback {#sec-rollback}

For two weeks, rollback is a switch of the alias back to index A, which dual writes have kept
current, together with the query service's previous configuration [@proc-handbook-22-3]. Rollback
was not used [@proc-handbook-22-6].

# Validation and Acceptance {#sec-validation_and_acceptance}

- Passage counts in index B match index A.
- Recall at 10 on the 300 questions at least 0.86; weakest language at least 0.80.
- Zero unauthorized passages in role tests on index B.
- (Added in 1.1) Every query instance reports the new model version after the release.

**Results.**

| Measure | Old model | New model |
| :--- | :--- | :--- |
| Recall at 10 (all languages) | 0.78 | 0.86 |
| Recall at 10 (weakest language) | 0.64 | 0.83 |
| Re-embedding time | Not applicable | About 5 h |
| Downtime | Not applicable | 0 |
| Rollback used | Not applicable | No |

: Results [@proc-handbook-22-6] {#tbl-results}

**Costs.** Re-embedding cost about 1,200 euros. Running both indexes for two weeks and two days added
about 900 euros [@proc-handbook-22-6].

# Decommissioning {#sec-decommissioning}

Index A was removed on Tuesday 24 July 2029, two weeks after the switch. Dual writes stopped the same
day [@proc-handbook-22-6] [@proc-assumptions].

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| Changes during the build missed | Index B stale at switch | Dual writes from a recorded marker |
| Permission filter broken on the new schema | Hidden passages shown | Role tests before the switch |
| Queries embedded with the wrong model | Unrelated passages, no error | (1.1) Model version on every query, checked against the index |
| Cost of two indexes | About 900 euros | Old index kept two weeks only |

: Risks [@proc-handbook-22-3] [@proc-handbook-22-6] {#tbl-risks}

## The instance that kept the old model (added in 1.1) {#sec-instance}

On Thursday 12 July, the second day after the switch, the query embedding service still used the old
model for about 8% of requests. One of four service instances had not picked up the new
configuration because it had been restarted from an old image; it had joined late and received a
smaller share of traffic. Its queries, embedded with the old model, searched the new index without an
error, because the dimensions matched, and returned unrelated passages. Users of that instance received poor
answers. Monitoring showed a rise in queries with very low top similarity scores, which led the team
to the instance [@proc-handbook-22-6] [@proc-assumptions].

| Change | State on 30 July |
| :--- | :--- |
| The image fixed and the instance redeployed | Done on 12 July |
| Every query carries the model version used to embed it; the search layer rejects a query whose version does not match the index | Live |
| The deployment pipeline compares the configured model version across all instances after each release | Live |

: Changes after 12 July [@proc-handbook-22-6] {#tbl-instance}

A model change touches two sides, the index and the queries, and both must switch together
[@proc-handbook-22-6]. Store staff in the two weak languages are asked again in the next quarterly
survey.

# Communication {#sec-communication}

- Store operations announced better answers in the two weak languages after the switch, not before it.
- The assistant team was told of the switch window a week ahead (in 1.1: and of the model version check).
