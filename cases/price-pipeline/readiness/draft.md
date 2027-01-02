# Production Readiness Review: Continuous Delivery for Data Pipelines

*From one batch of fifty changes every Thursday to one change at a time, and the open item we gave a date instead of a block*

2028-07-28
<a id="sec-summary_and_decision"></a>

# Summary and Decision

**Go, with conditions, for automatic deployment of merged changes from Tuesday 1 August 2028.** The weekly Thursday release ends on 27 July.

Today the platform releases pipeline changes once a week. A platform engineer reviews each change by hand and deploys the batch of 30 to 60 changes. About 18% of releases cause a failure that needs a fix or a rollback, and rollbacks are hard because one batch mixes many changes. Domains wait up to a week for small fixes, and consumers learn of most failures themselves [1].

We considered three paths.

<a id="tbl-paths"></a>**Table 1.** Paths for delivery [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| More reviewers for the weekly batch | No tooling change | Rejected: does not address batch size or rollback |
| Daily batch with the same manual process | Smaller batches | Rejected: manual effort would grow fivefold |
| Continuous delivery per change with automated checks | Small, reversible changes | Chosen |

Eleven of fifteen checks are met. Three are partial with dates and one is not met, all accepted below. **The decisive open item is OE-03:** the branch build selects models by changed files, and does not build models that use a changed macro. We do not block on it, because the weekly batch has the same blind spot and a larger blast radius. We record it as an accepted risk, with an owner and a date for the fix.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

**In scope:** every change to transformation models, macros, tests and contracts in the platform's repositories, from pull request to production.

**Out of scope:** ingestion connectors and the orchestrator itself, which keep their own release process for now.

<a id="tbl-process"></a>**Table 2.** The process before and after [2] [3] [1]

| Step | Today | From 1 August |
| :--- | :--- | :--- |
| Checks before merge | Lint and unit tests on some repositories | Lint, unit tests and contract checks on every pull request |
| Test against data | Shared development schema with last year's copy | Changed models built on a branch of production tables; comparison posted in the pull request |
| Approval | One platform engineer for the whole batch | Code owners; owner approval for breaking contracts and regulated reports |
| Deployment | Thursday, by hand | On merge, automatically |
| Customer-facing and finance tables | Overwritten in place | Blue-green switch after post-release checks |
| Alerts | About 60 a night, mostly tasks that succeed on retry | Pages on symptoms of the 60 critical data sets; the rest as tickets |

The shared development schema has already cost us: tests passed there and failed in production on new columns and new stores [2]. A branch of production tables removes that gap.

<a id="fig-delivery"></a>

![An engineer opens a pull request. Continuous integration runs lint, unit tests and contract checks and builds the changed models on a branch of production tables, posting a comparison. After review and merge, the change deploys automatically. Customer-facing and finance tables switch by alias after post-release checks.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: One change from pull request to production

<a id="sec-review_method"></a>

# Review Method

Six reviewers went through the fifteen questions on 28 July, with the evidence of a pilot: from 10 to 26 July, two domains, merchandising and supply chain, deployed 212 changes one by one on the new path [4]. Each question is met, partial, not met or not applicable. **Go/no-go rule:** any unmet security item blocks the launch. A partial or unmet item with high risk blocks it unless it has an owner, a date and a written reason why it does not block. Items with medium or low risk need an owner and a date.

<a id="sec-pilot"></a>

## Results of the pilot

<a id="tbl-pilot"></a>**Table 3.** Pilot; the weekly baseline from the handbook [1], the pilot ours [4]

| Measure | Weekly releases, first half of 2028 | Pilot, 10 to 26 July |
| :--- | :--- | :--- |
| Changes per release | 30 to 60 | 1 |
| Change failure rate | About 18% | 4% (9 of 212) |
| Time from merge to production | Up to 7 days | Median 20 minutes |
| Failures found by consumers | Most | 2 of 9 |

Two domains in seventeen days are a small sample. The pilot shows that the process works; it does not show the failure rate of four domains and their shared code. We expect it to settle higher than 4%.

**The comparison step earns its cost.** In the pilot, a change to how gift card sales are treated in the margin model passed its unit tests. The comparison showed that it also moved marketplace margin by 1.8%: commissions were joined through a column that the change renamed [5]. Under the weekly batch, that would have reached finance.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 4.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 6 | 4 | 2 | 0 | 66.7% |
| Security | 2 | 2 | 0 | 0 | 100.0% |
| Reliability | 3 | 2 | 1 | 0 | 66.7% |
| Performance efficiency | 1 | 1 | 0 | 0 | 100.0% |
| Cost optimization | 2 | 1 | 0 | 1 | 50.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **15** | **11** | **3** | **1** | **73.3%** |

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 5.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OE-03 | Operational excellence | Does the branch build include every model a change can reach? | Partial | High | Platform engineers | 2028-09-30 |
| RE-03 | Reliability | Is shared code owned and tested like a product? | Partial | High | Head of the data platform | 2028-09-30 |
| OE-06 | Operational excellence | Is on-call paged on symptoms of critical data sets rather than on task failures? | Partial | Medium | Data on-call lead | 2028-08-31 |
| CO-02 | Cost optimization | Do pull requests show the expected change in compute cost? | Not met | Low | Platform engineers | 2028-12-31 |

**Conditions of the go:**

1. The price pipeline deploys automatically only behind its breaker (RE-02, met). A change that disables the breaker needs the pricing owner's approval.
2. Finance tables release blue-green, and the finance controller is told of every change to the margin model within a day.
3. **OE-03 and RE-03 are repaired by 30 September.** Until then, a change to a macro or to shared code is announced in the platform channel, and its author runs a full build of the dependent models by hand before merge.
4. The head of the data platform reports change failure rate, failures found by consumers and time to production every month to the domain leads.

**Why OE-03 does not block.** The weekly batch has the same blind spot: its tests also run only on changed files. A broken macro in a batch of 50 changes is harder to find and slower to roll back than in a single change. The risk is not new; the process makes it smaller and faster to see. Condition 3 depends on discipline, and discipline fails. We write that here so that the first failure of this kind is read as the known gap and not as a verdict on continuous delivery.

<a id="sec-sign_off"></a>

# Sign-off

<a id="tbl-signoff"></a>**Table 6.** Sign-off [4]

| Role | Decision | Date |
| :--- | :--- | :--- |
| Head of the data platform | Go with conditions | 28 July 2028 |
| Finance controller | Agrees, with condition 2 | 28 July 2028 |
| Security architecture | Agrees | 28 July 2028 |
| Chief data officer | Approves | 31 July 2028 |

The project runs until the end of October with three platform engineers [1] [4]. Cost estimates in pull requests (CO-02) follow in the second half of the year.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 19.6: Worked Example — From Weekly Releases to Daily*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 19.2: Environments and Test Data*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 19.4: Incidents and On-Call*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.qmd
4. DocForge data engineering examples (2026). *Every value check passed: illustrative assumptions (cases/price-pipeline/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 19.1: Continuous Integration and Delivery for Data*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch19-dataops-delivery-observability-and-cost.qmd
