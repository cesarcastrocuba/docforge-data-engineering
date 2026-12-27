---
title: "Exercise Plan: Quarterly Restore Drill with the Lakehouse"
subtitle: "The order database and five critical tables, back to the same moment twelve days earlier"
doc_type: "exercise-plan"
exercise_type: "drill"
scenario: "Order database deleted and five critical lake tables corrupted at 10:41 on Saturday 3 June 2028"
exercise_date: "2028-06-15"
version: "1.1.0"
status: "Approved"
owner: "Data platform team"
language: "en"
date: "2028-08-07"
diagram_style: classic
data:
  objectives: "data/objectives.csv"
  injects: "data/injects.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data platform team"
  history:
    - version: "1.0.0"
      date: "2028-05-25"
      author: "Data platform team"
      changes: "Plan for the drill of 15 June 2028"
    - version: "1.1.0"
      date: "2028-08-07"
      author: "Data platform team"
      changes: "Results of the drill, the two tables that could not be restored, and the 14 tables the nightly check found in July. Sections marked \"added in 1.1\" are new"
---

# Overview {#sec-overview}

The governance office has set recovery objectives for 40 of its 60 critical data sets. The order
database must be back within four hours and lose at most fifteen minutes. Critical lake tables must
be restorable to any day within the last 35, matching the central backup retention
[@erase-handbook-18-6].

Our drills have covered databases only. The lakehouse has never been part of one. This drill, the
quarterly drill of the governance office's second year, combines both: restore the order database
and five critical tables to one moment twelve days earlier, from backups, in an isolated
environment [@erase-handbook-18-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Database only, as before | Known procedure | Rejected: the lake had never been tested |
| Lake tables only, by time travel | Quick | Rejected: tests snapshots, not backups |
| Database and lake tables to the same moment, from backups | Realistic, tests consistency | Chosen |

: Drill designs [@erase-handbook-18-6] {#tbl-designs}

<!-- standards -->

# Objectives and Capabilities {#sec-objectives_and_capabilities}

Objectives come from the governance register. Each has a criterion written before the drill, so
the drill cannot be declared a success because it finished [@erase-handbook-18-4].

<!-- exercise-objectives -->

# Scenario {#sec-scenario}

On Saturday 3 June 2028 at 10:41, an operator error deletes the order database, and a faulty job
corrupts five critical lake tables from the same moment. The players know the moment of loss and
nothing about the state of the backups [@erase-assumptions].

# Participants and Roles {#sec-participants_and_roles}

| Role | Who | Duty |
| :--- | :--- | :--- |
| Exercise director | Head of the data platform | Starts and ends play; owns the after-action report |
| Recovery lead | Senior data platform engineer | Runs the recovery as in an incident |
| Players | Order system DBA, data platform engineer | Restore and verify |
| Controller | Security engineer | Gives injects; holds the escrowed keys |
| Evaluator | Governance office analyst | Records times against the criteria |
| Finance analyst | Finance | Reconciles orders with payments |

: Participants; six people take part for the day, and the finance analyst joins for the reconciliation [@erase-handbook-18-6] [@erase-assumptions] {#tbl-roles}

# Schedule and Injects {#sec-schedule_and_injects}

<!-- msel -->

<!-- objective-coverage -->

# Evaluation {#sec-evaluation}

The evaluator records recovery time from the decision to restore (IN-01) to the system verified and
usable, not to the end of the copy. Recovery point is the gap between the restore point and the
moment of loss. Times are kept for each step: finding backups, getting keys, restoring, verifying
and reconnecting [@erase-handbook-18-4].

Verification is where most drills find their real problems. A restore can finish with missing
tables or an empty schema; without verification the drill measures the time to copy files, not to
recover [@erase-handbook-18-4].

# Logistics {#sec-logistics}

- Thursday 15 June 2028, 08:30 to 15:30, in the platform team's room and on the incident channel.
- An isolated cloud account with no network path to production. Restore compute and storage are budgeted at about 2,000 euros [@erase-handbook-18-6].
- Keys come from escrow, as in a real recovery, not from the production key service [@erase-handbook-18-4].

# Safety and Ground Rules {#sec-safety_and_ground_rules}

- Nothing in production is touched. Restored systems never connect to production pipelines.
- The stop word is "real incident"; the controller ends play if a production incident needs the players.
- Restored data holds personal data: the isolated account is deleted within 48 hours of the end of play [@erase-assumptions].

# After-Action Review {#sec-after_action_review}

The hot wash follows the end of play. The after-action report is due within two weeks; the
exercise director owns the improvement plan.

## Results (added in 1.1) {#sec-results}

| Measure | Objective | Result |
| :--- | :--- | :--- |
| Order database recovery time | 4 h | 3 h 10 min |
| Order database recovery point | 15 min | 5 min |
| Lake tables restorable to day minus 12 | 5 of 5 | 3 of 5 |
| Recomputation time for the two missing tables | Not applicable | About 9 h (estimated) |
| Reconciliation orders against payments | Exact | Exact after 40 min of matching |

: Results of 15 June 2028 [@erase-handbook-18-6] {#tbl-results}

```diagram
type: dataflow
id: fig-drill
orientation: portrait
title: "What the drill restored, and from where"
alt: "The order database is restored from a physical backup and logs to 10:41 on 3 June. Three lake tables are restored from table backups to the same moment. Two curated tables have snapshots of seven days only and no backup, so they can only be recomputed from raw data, in about nine hours. All restored data is verified before it counts."
elements:
  - {id: dbb, kind: store, label: "D1 Physical backup and logs", at: [0, 0]}
  - {id: tb, kind: store, label: "D2 Table backups, 3 tables", at: [0, 1]}
  - {id: rest, kind: process, label: "1. Restore to 10:41, 3 June", at: [1, 0]}
  - {id: raw, kind: store, label: "D3 Raw data, 2 tables", at: [1, 1]}
  - {id: ver, kind: process, label: "2. Verify and reconcile", at: [2, 0]}
  - {id: rec, kind: process, label: "3. Recompute, about 9 h", at: [2, 1]}
  - {id: lead, kind: external, label: "Recovery lead", at: [3, 0]}
relations:
  - {from: dbb, to: rest, label: "Database"}
  - {from: tb, to: rest, label: "Tables"}
  - {from: rest, to: ver, label: "Restored"}
  - {from: raw, to: rec, label: "Not run in the drill"}
  - {from: rec, to: lead, label: "Estimate"}
  - {from: ver, to: lead, label: "Results"}
```

The order database, 2.3 terabytes, was restored by 11:00 and declared verified and usable at 11:40,
3 hours 10 minutes after the decision to restore: 2 hours 30 minutes of restore and 40 minutes of
checks. Counts matched and integrity checks passed. The archived logs reached 10:36, five minutes
before the moment of loss. Orders then reconciled exactly with payment references, after 40 minutes of
matching. Three of the five lake tables came back from table backups.
Two could not: they were curated tables classed for recomputation, with seven-day snapshot expiry
and no backup. Recomputation from raw data was possible but would take nine hours, beyond the day
[@erase-handbook-18-6].

**Changes.** Both curated tables were moved from recomputation to table backups, with 35-day
snapshot retention. Tables with personal data keep their seven-day expiry and meet the window with table
backups instead. A rule followed: any table listed as critical in the governance register must have
a backup promise of at least its recovery window, checked nightly [@erase-handbook-18-6].

## What the nightly check found (added in 1.1) {#sec-nightly}

Once deployed in July, the nightly check found 14 more tables in the register whose snapshot expiry
was shorter than their recovery window. All had been set to seven days by a cost optimization during
the migration to the lakehouse, reviewed for cost and not for recovery [@erase-handbook-18-6].

| Change | Cost or effect |
| :--- | :--- |
| Longer retention restored on the 14 tables | About 3,000 euros a month |
| Retention settings in infrastructure code linked to the register | A pull request that lowers retention below a critical table's window fails |
| Governance and platform owners both review retention changes | One setting, two owners |

: Changes after the nightly check [@erase-handbook-18-6] {#tbl-nightly}

Cost and recovery decisions touch the same setting, and both owners must see the change
[@erase-handbook-18-6].
