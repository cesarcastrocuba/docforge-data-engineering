---
title: "Production Readiness Review: Continuous Delivery for Data Pipelines"
subtitle: "From one batch of fifty changes every Thursday to one change at a time, and the open item we gave a date instead of a block"
doc_type: "readiness"
service: "Delivery of pipeline changes on the central data platform: about 2,400 models in four domains"
review_date: "2028-07-28"
launch_date: "2028-08-01"
decision: "go-with-conditions"
reviewers:
  - "Head of the data platform"
  - "Platform engineers (three)"
  - "Commercial data engineer"
  - "Finance controller"
  - "Security architecture"
  - "Data on-call lead"
language: "en"
date: "2028-07-28"
diagram_style: classic
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Head of the data platform"
  reviewers:
    - "Domain leads of the four domains"
  approvers:
    - "Chief data officer"
  history:
    - version: "1.0.0"
      date: "2028-07-28"
      author: "Head of the data platform"
      changes: "Review before automatic deployment of every merged change; conditions and open items"
---

# Summary and Decision {#sec-summary_and_decision}

**Go, with conditions, for automatic deployment of merged changes from Tuesday 1 August 2028.** The weekly Thursday release ends on 27 July.

Today the platform releases pipeline changes once a week. A platform engineer reviews each change by hand and deploys the batch of 30 to 60 changes. About 18% of releases cause a failure that needs a fix or a rollback, and rollbacks are hard because one batch mixes many changes. Domains wait up to a week for small fixes, and consumers learn of most failures themselves [@price-handbook-19-6].

We considered three paths.

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| More reviewers for the weekly batch | No tooling change | Rejected: does not address batch size or rollback |
| Daily batch with the same manual process | Smaller batches | Rejected: manual effort would grow fivefold |
| Continuous delivery per change with automated checks | Small, reversible changes | Chosen |

: Paths for delivery [@price-handbook-19-6] {#tbl-paths}

Eleven of fifteen checks are met. Three are partial with dates and one is not met, all accepted below. **The decisive open item is OE-03:** the branch build selects models by changed files, and does not build models that use a changed macro. We do not block on it, because the weekly batch has the same blind spot and a larger blast radius. We record it as an accepted risk, with an owner and a date for the fix.

<!-- standards -->

# Scope and Service Description {#sec-scope_and_service}

**In scope:** every change to transformation models, macros, tests and contracts in the platform's repositories, from pull request to production.

**Out of scope:** ingestion connectors and the orchestrator itself, which keep their own release process for now.

| Step | Today | From 1 August |
| :--- | :--- | :--- |
| Checks before merge | Lint and unit tests on some repositories | Lint, unit tests and contract checks on every pull request |
| Test against data | Shared development schema with last year's copy | Changed models built on a branch of production tables; comparison posted in the pull request |
| Approval | One platform engineer for the whole batch | Code owners; owner approval for breaking contracts and regulated reports |
| Deployment | Thursday, by hand | On merge, automatically |
| Customer-facing and finance tables | Overwritten in place | Blue-green switch after post-release checks |
| Alerts | About 60 a night, mostly tasks that succeed on retry | Pages on symptoms of the 60 critical data sets; the rest as tickets |

: The process before and after [@price-handbook-19-2] [@price-handbook-19-4] [@price-handbook-19-6] {#tbl-process}

The shared development schema has already cost us: tests passed there and failed in production on new columns and new stores [@price-handbook-19-2]. A branch of production tables removes that gap.

```diagram
type: dataflow
id: fig-delivery
orientation: portrait
title: "One change from pull request to production"
alt: "An engineer opens a pull request. Continuous integration runs lint, unit tests and contract checks and builds the changed models on a branch of production tables, posting a comparison. After review and merge, the change deploys automatically. Customer-facing and finance tables switch by alias after post-release checks."
elements:
  - {id: eng, kind: external, label: "Engineer", at: [0, 0]}
  - {id: ci, kind: process, label: "1. Checks and branch build", at: [1, 0]}
  - {id: br, kind: store, label: "D1 Branch of production tables", at: [1, 1]}
  - {id: dep, kind: process, label: "2. Deploy on merge", at: [2, 0]}
  - {id: prod, kind: store, label: "D2 Production tables, blue-green where needed", at: [3, 0]}
relations:
  - {from: eng, to: ci, label: "Pull request"}
  - {from: ci, to: br, label: "Changed models"}
  - {from: br, to: ci, label: "Comparison"}
  - {from: ci, to: dep, label: "Merged"}
  - {from: dep, to: prod, label: "Deploy, check, switch"}
```

# Review Method {#sec-review_method}

Six reviewers went through the fifteen questions on 28 July, with the evidence of a pilot: from 10 to 26 July, two domains, merchandising and supply chain, deployed 212 changes one by one on the new path [@price-assumptions]. Each question is met, partial, not met or not applicable. **Go/no-go rule:** any unmet security item blocks the launch. A partial or unmet item with high risk blocks it unless it has an owner, a date and a written reason why it does not block. Items with medium or low risk need an owner and a date.

## Results of the pilot {#sec-pilot}

| Measure | Weekly releases, first half of 2028 | Pilot, 10 to 26 July |
| :--- | :--- | :--- |
| Changes per release | 30 to 60 | 1 |
| Change failure rate | About 18% | 4% (9 of 212) |
| Time from merge to production | Up to 7 days | Median 20 minutes |
| Failures found by consumers | Most | 2 of 9 |

: Pilot; the weekly baseline from the handbook [@price-handbook-19-6], the pilot ours [@price-assumptions] {#tbl-pilot}

Two domains in seventeen days are a small sample. The pilot shows that the process works; it does not show the failure rate of four domains and their shared code. We expect it to settle higher than 4%.

**The comparison step earns its cost.** In the pilot, a change to how gift card sales are treated in the margin model passed its unit tests. The comparison showed that it also moved marketplace margin by 1.8%: commissions were joined through a column that the change renamed [@price-handbook-19-1]. Under the weekly batch, that would have reached finance.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

**Conditions of the go:**

1. The price pipeline deploys automatically only behind its breaker (RE-02, met). A change that disables the breaker needs the pricing owner's approval.
2. Finance tables release blue-green, and the finance controller is told of every change to the margin model within a day.
3. **OE-03 and RE-03 are repaired by 30 September.** Until then, a change to a macro or to shared code is announced in the platform channel, and its author runs a full build of the dependent models by hand before merge.
4. The head of the data platform reports change failure rate, failures found by consumers and time to production every month to the domain leads.

**Why OE-03 does not block.** The weekly batch has the same blind spot: its tests also run only on changed files. A broken macro in a batch of 50 changes is harder to find and slower to roll back than in a single change. The risk is not new; the process makes it smaller and faster to see. Condition 3 depends on discipline, and discipline fails. We write that here so that the first failure of this kind is read as the known gap and not as a verdict on continuous delivery.

# Sign-off {#sec-sign_off}

| Role | Decision | Date |
| :--- | :--- | :--- |
| Head of the data platform | Go with conditions | 28 July 2028 |
| Finance controller | Agrees, with condition 2 | 28 July 2028 |
| Security architecture | Agrees | 28 July 2028 |
| Chief data officer | Approves | 31 July 2028 |

: Sign-off [@price-assumptions] {#tbl-signoff}

The project runs until the end of October with three platform engineers [@price-handbook-19-6] [@price-assumptions]. Cost estimates in pull requests (CO-02) follow in the second half of the year.
