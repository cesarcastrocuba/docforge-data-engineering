# Exercise Plan: Quarterly Restore Drill with the Lakehouse

*The order database and five critical tables, back to the same moment twelve days earlier*

2028-08-07
<a id="sec-overview"></a>

# Overview

The governance office has set recovery objectives for 40 of its 60 critical data sets. The order
database must be back within four hours and lose at most fifteen minutes. Critical lake tables must
be restorable to any day within the last 35, matching the central backup retention
[1].

Our drills have covered databases only. The lakehouse has never been part of one. This drill, the
quarterly drill of the governance office's second year, combines both: restore the order database
and five critical tables to one moment twelve days earlier, from backups, in an isolated
environment [1].

<a id="tbl-designs"></a>**Table 1.** Drill designs [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Database only, as before | Known procedure | Rejected: the lake had never been tested |
| Lake tables only, by time travel | Quick | Rejected: tests snapshots, not backups |
| Database and lake tables to the same moment, from backups | Realistic, tests consistency | Chosen |

This document follows [Homeland Security Exercise and Evaluation Program (HSEEP) 2020](https://www.fema.gov/emergency-managers/national-preparedness/exercises/hseep) and [NIST SP 800-84](https://csrc.nist.gov/pubs/sp/800/84/final). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-objectives_and_capabilities"></a>

# Objectives and Capabilities

Objectives come from the governance register. Each has a criterion written before the drill, so
the drill cannot be declared a success because it finished [2].

<a id="tbl-exercise-objectives"></a>**Table 2.** Exercise objectives

| ID | Objective | Capability | Evaluation criterion |
| :--- | :--- | :--- | :--- |
| OB-01 | Restore the order database to the chosen moment within its recovery time | Database recovery | Verified and usable within 4 hours of the decision to restore |
| OB-02 | Lose no more data than the recovery point allows | Database recovery | Gap between restore point and moment of loss at most 15 minutes |
| OB-03 | Restore five critical lake tables to the same moment from backups | Lake recovery | 5 of 5 tables at the state of day minus 12, from backups, not from time travel |
| OB-04 | Show that restored data is complete and consistent | Verification | Counts and totals match; orders reconcile exactly with payment references |
| OB-05 | Measure each step against the objectives | Measurement | Times recorded for finding backups, keys, restoring, verifying and reconnecting |

<a id="sec-scenario"></a>

# Scenario

On Saturday 3 June 2028 at 10:41, an operator error deletes the order database, and a faulty job
corrupts five critical lake tables from the same moment. The players know the moment of loss and
nothing about the state of the backups [3].

<a id="sec-participants_and_roles"></a>

# Participants and Roles

<a id="tbl-roles"></a>**Table 3.** Participants; six people take part for the day, and the finance analyst joins for the reconciliation [1] [3]

| Role | Who | Duty |
| :--- | :--- | :--- |
| Exercise director | Head of the data platform | Starts and ends play; owns the after-action report |
| Recovery lead | Senior data platform engineer | Runs the recovery as in an incident |
| Players | Order system DBA, data platform engineer | Restore and verify |
| Controller | Security engineer | Gives injects; holds the escrowed keys |
| Evaluator | Governance office analyst | Records times against the criteria |
| Finance analyst | Finance | Reconciles orders with payments |

<a id="sec-schedule_and_injects"></a>

# Schedule and Injects

<a id="tbl-msel"></a>**Table 4.** Master Scenario Events List (MSEL)

| ID | Time | Inject | From | To | Expected action | Objectives |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| IN-01 | 08:30 | Scenario: the order database was deleted on Saturday 3 June at 10:41; five critical lake tables are corrupted from the same moment | Exercise director | Recovery lead | Declare the restore; record the decision time; the recovery clock starts | OB-01, OB-05 |
| IN-02 | 08:32 | Recovery lead asks for the backups and keys for the isolated environment | Controller | Order system DBA and data platform engineer | Locate physical backup, logs and table backups; fetch keys from escrow | OB-01, OB-03, OB-05 |
| IN-03 | 08:45 | Start the database restore to the moment of loss, 10:41 on 3 June | Recovery lead | Order system DBA | Restore the physical backup; replay archived logs as close to 10:41 as they allow; record the point reached | OB-01, OB-02 |
| IN-04 | 09:00 | Start restoring the five lake tables to the same moment | Recovery lead | Data platform engineer | Restore each table from its table-level backup; record which backup each restore used | OB-03, OB-05 |
| IN-05 | 10:30 | Controller asks for proof that each restored table is at its state of 3 June, not a later or earlier one | Controller | Data platform engineer | Show the backup or snapshot used per table and its timestamp; record any table that cannot be shown | OB-03, OB-04 |
| IN-06 | 11:00 | Database restore reports complete | Order system DBA | Recovery lead | Run counts, integrity checks and data tests before declaring it usable | OB-01, OB-04 |
| IN-07 | 11:40 | Reconcile restored orders with payment references | Recovery lead | Finance analyst and data platform engineer | Match orders and payments; explain every difference | OB-04 |
| IN-08 | 15:00 | Exercise director calls the end of play | Exercise director | All | Record final times and open findings for the hot wash | OB-05 |

<a id="tbl-objective-coverage"></a>**Table 5.** Objectives and the injects that test them

| ID | Objective | Injects that test it | Count |
| :--- | :--- | :--- | ---: |
| OB-01 | Restore the order database to the chosen moment within its recovery time | IN-01, IN-02, IN-03, IN-06 | 4 |
| OB-02 | Lose no more data than the recovery point allows | IN-03 | 1 |
| OB-03 | Restore five critical lake tables to the same moment from backups | IN-02, IN-04, IN-05 | 3 |
| OB-04 | Show that restored data is complete and consistent | IN-05, IN-06, IN-07 | 3 |
| OB-05 | Measure each step against the objectives | IN-01, IN-02, IN-04, IN-08 | 4 |

<a id="sec-evaluation"></a>

# Evaluation

The evaluator records recovery time from the decision to restore (IN-01) to the system verified and
usable, not to the end of the copy. Recovery point is the gap between the restore point and the
moment of loss. Times are kept for each step: finding backups, getting keys, restoring, verifying
and reconnecting [2].

Verification is where most drills find their real problems. A restore can finish with missing
tables or an empty schema; without verification the drill measures the time to copy files, not to
recover [2].

<a id="sec-logistics"></a>

# Logistics

- Thursday 15 June 2028, 08:30 to 15:30, in the platform team's room and on the incident channel.
- An isolated cloud account with no network path to production. Restore compute and storage are budgeted at about 2,000 euros [1].
- Keys come from escrow, as in a real recovery, not from the production key service [2].

<a id="sec-safety_and_ground_rules"></a>

# Safety and Ground Rules

- Nothing in production is touched. Restored systems never connect to production pipelines.
- The stop word is "real incident"; the controller ends play if a production incident needs the players.
- Restored data holds personal data: the isolated account is deleted within 48 hours of the end of play [3].

<a id="sec-after_action_review"></a>

# After-Action Review

The hot wash follows the end of play. The after-action report is due within two weeks; the
exercise director owns the improvement plan.

<a id="sec-results"></a>

## Results (added in 1.1)

<a id="tbl-results"></a>**Table 6.** Results of 15 June 2028 [1]

| Measure | Objective | Result |
| :--- | :--- | :--- |
| Order database recovery time | 4 h | 3 h 10 min |
| Order database recovery point | 15 min | 5 min |
| Lake tables restorable to day minus 12 | 5 of 5 | 3 of 5 |
| Recomputation time for the two missing tables | Not applicable | About 9 h (estimated) |
| Reconciliation orders against payments | Exact | Exact after 40 min of matching |

<a id="fig-drill"></a>

![The order database is restored from a physical backup and logs to 10:41 on 3 June. Three lake tables are restored from table backups to the same moment. Two curated tables have snapshots of seven days only and no backup, so they can only be recomputed from raw data, in about nine hours. All restored data is verified before it counts.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: What the drill restored, and from where

The order database, 2.3 terabytes, was restored by 11:00 and declared verified and usable at 11:40,
3 hours 10 minutes after the decision to restore: 2 hours 30 minutes of restore and 40 minutes of
checks. Counts matched and integrity checks passed. The archived logs reached 10:36, five minutes
before the moment of loss. Orders then reconciled exactly with payment references, after 40 minutes of
matching. Three of the five lake tables came back from table backups.
Two could not: they were curated tables classed for recomputation, with seven-day snapshot expiry
and no backup. Recomputation from raw data was possible but would take nine hours, beyond the day
[1].

**Changes.** Both curated tables were moved from recomputation to table backups, with 35-day
snapshot retention. Tables with personal data keep their seven-day expiry and meet the window with table
backups instead. A rule followed: any table listed as critical in the governance register must have
a backup promise of at least its recovery window, checked nightly [1].

<a id="sec-nightly"></a>

## What the nightly check found (added in 1.1)

Once deployed in July, the nightly check found 14 more tables in the register whose snapshot expiry
was shorter than their recovery window. All had been set to seven days by a cost optimization during
the migration to the lakehouse, reviewed for cost and not for recovery [1].

<a id="tbl-nightly"></a>**Table 7.** Changes after the nightly check [1]

| Change | Cost or effect |
| :--- | :--- |
| Longer retention restored on the 14 tables | About 3,000 euros a month |
| Retention settings in infrastructure code linked to the register | A pull request that lowers retention below a critical table's window fails |
| Governance and platform owners both review retention changes | One setting, two owners |

Cost and recovery decisions touch the same setting, and both owners must see the change
[1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 18.6: Worked Example — The Quarterly Restore Drill*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch18-backup-restore-and-recovery-drills.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 18.4: Restore Drills*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch18-backup-restore-and-recovery-drills.qmd
3. DocForge data engineering examples (2026). *A restore is a time machine: illustrative assumptions (cases/erase-rotate-restore/assumptions.yaml)*.
