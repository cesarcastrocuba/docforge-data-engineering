---
title: A restore is a time machine
summary: Forty-three customers who had asked to be erased came back from a twelve-day-old backup, a refrigeration stream stopped on the day old key versions were disabled, and two lake tables could not be restored at all. Three documents follow the data platform team through the work that makes deletion, encryption and recovery prove themselves.
source:
  title: Data Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch18-backup-restore-and-recovery-drills.qmd
  section: "16.4, 16.6, 17.2, 17.5, 17.6, 18.2, 18.4, 18.5, 18.6"
---
# A restore is a time machine

This is the brief that Quillmere Retail Group's data platform team works from. Facts marked
*(handbook 16.6)* or similar come from the section of the *Data Engineering Handbook* named in
brackets. Figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores and online in nine countries. Its lakehouse, live since
January 2028, holds about 0.9 petabytes in about 2,400 tables *(handbook 17.6)*. The governance
office sets the rules: erasure within one month, yearly rotation of key-encryption keys, recovery
objectives for 40 of its 60 critical data sets *(handbook 16.6, 17.6, 18.6)*. The data platform team
writes the code that keeps those rules. This case follows that team from January 2028 to February
2029.

## 2. Business context and drivers

- **People ask to be forgotten.** About 1,100 erasure requests a year arrive, each with a one-month deadline *(handbook 16.6)*.
- **Keys must be rotated and old versions retired.** The protection standard asks for yearly rotation of key-encryption keys and retirement of old versions within 30 days *(handbook 17.6)*.
- **Recovery promises must be shown.** The order database must be back within four hours, losing at most fifteen minutes; critical lake tables must be restorable to any day of the last 35 *(handbook 18.6)*.

## 3. Current state

| Area | January 2028 |
| --- | --- |
| Erasure | Tickets from the privacy office to system owners; 19 days on average; about 12 tickets per request *(handbook 16.6)* |
| Copies of customer data | 23 data sets beyond the source systems, including the web shop's search index and two tools fed by reverse ETL *(handbook 16.6)* |
| Audit of erasure | 14 of 20 sampled erased customers still in the lakehouse *(handbook 16.6)* |
| Lake keys | Data keys per table, wrapped by key-encryption keys per domain and data class; never rotated *(handbook 17.6)* |
| Restore drills | Databases only; the lakehouse never part of one *(handbook 18.6)* |

## 4. The problem

*How do you prove that something is gone, that a key change breaks nothing, and that a backup comes
back?* Each of the three promises had been written down. None had been tested against the systems
that copy, cache and restore data.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Erasure on time | Mean days to complete | 19 | Under 7 *(target assumed)* |
| Erasure everywhere | Audit sample still present | 14 of 20 | 0 of 20 *(handbook 16.6)* |
| Keys rotated without data rewrite | Bytes rewritten for rotation | Not done | 0 *(handbook 17.6)* |
| Old key versions retired | Days from re-wrap to retirement | Not done | At most 30 *(handbook 17.6)* |
| Lake restorable | Critical tables restorable to day minus 12 in a drill | Never tested | All *(handbook 18.6)* |

## 6. Scope

**In scope:** the deletion orchestrator and its hooks, the yearly rotation of the lake's
key-encryption keys, and the restore drill that joins the order database and the lakehouse.

**Out of scope:** the retention schedule and the recovery tiers themselves, which the governance
office owns; the recovery vault and its isolation, which security owns.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Privacy office | Requests completed on time, with evidence | Verifies requests and scope (A) |
| Head of the data platform | One way to delete, rotate and restore | Sponsor of the three changes (A) |
| Data platform engineers | Code that runs the rules | Author the design, the plan and the drill (R) |
| Security team | Keys escrowed; vault usable | Approves disabling old key versions (C, veto) |
| Order system team | The order database restored in time | Runs the database restore (R) |
| Data product owners | Hooks that work; tables that come back | Add hooks; accept retention changes (C) |

## 8. Requirements

1. Design how an erasure request reaches every place that holds the person, and how it is proven.
2. Rotate the lake's key-encryption keys without rewriting data and retire old versions within 30 days.
3. Show in a drill that the order database and critical lake tables can be restored to the same moment.

## 9. Constraints

- Snapshots of tables with personal data expire after seven days, so that deleted rows are gone from history within the legal deadline *(handbook 16.4, 16.6)*.
- Central backups keep 35 days *(handbook 16.6, 18.6)*.
- New key versions are escrowed in the recovery vault before any data key is re-wrapped *(handbook 17.6)*.
- Drills run in an isolated environment, never in production *(handbook 18.4)*.

## 10. Assumptions and open questions

The calendar, the targets and some details of each event are illustrative; `assumptions.yaml` lists
them.

## 11. What is asked of the team

1. A **low-level design** of the deletion orchestrator.
2. An **exercise plan** for the first restore drill that includes the lakehouse.
3. A **migration plan** for the first rotation of the lake's keys.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Low-level design: deletion orchestrator | Requirement 1 | 10 January 2028 | 12 February 2029 |
| Exercise plan: quarterly restore drill | Requirement 3 | 25 May 2028 | 7 August 2028 |
| Migration plan: rotation of the lake's keys | Requirement 2 | 2 October 2028 | 13 November 2028 |

## Trade-offs accepted

- Deletes in open tables run once a day, in a batch, to keep rewrites cheap: about 600 euros a month *(handbook 16.6)*.
- Personal tables keep seven-day snapshots and meet their recovery window with table backups instead *(handbook 18.6)*.
- One legacy system without an interface still gets a manual ticket *(handbook 16.6)*.
- Longer retention on 14 tables costs about 3,000 euros a month *(handbook 18.6)*.

## What happened

- **Tuesday 2 May 2028.** The deletion orchestrator went live, after four months of work by three engineers *(handbook 16.6; date assumed)*.
- **Thursday 15 June 2028.** The drill restored the order database in 3 hours 10 minutes, and three of five lake tables. Two curated tables had only seven days of snapshots *(handbook 18.6; date assumed)*.
- **July 2028.** A nightly check of backup promises found 14 more tables with retention shorter than their recovery window *(handbook 18.6; month assumed)*.
- **Tuesday 17 October 2028.** About 2,400 table keys were re-wrapped in about three hours, with no data rewritten *(handbook 17.6; date assumed)*.
- **Sunday 29 October 2028.** Old key versions were disabled. An hour later the stream of refrigeration readings stopped; 25 minutes of readings were replayed *(handbook 17.6; date assumed)*.
- **Tuesday 23 January 2029.** A customer service database was restored from a backup 12 days old. Forty-three erased customers came back and reached the lakehouse the next night *(handbook 16.6; date assumed)*.
- **May 2029.** After a year: erasure in 4 days on average, 0 of 20 in the audit sample, 32 data sets covered automatically *(handbook 16.6)*.

## Provenance

The facts come from Sections 16.4, 16.6, 17.2, 17.5, 17.6, 18.2, 18.4, 18.5 and 18.6 of the *Data
Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Detection and response cases*: [Restoring click and collect from the recovery vault](https://cesarcastrocuba.github.io/docforge-detection-response/site/click-and-collect-vault/index.html)
- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Data architecture cases*: [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html)
- *Data governance cases*: [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html)
