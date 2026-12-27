---
title: "Migration Plan: First Rotation of the Lakehouse Keys"
subtitle: "Re-wrap 2,400 table keys, escrow the new versions, retire the old ones within 30 days"
doc_type: "migration-plan"
program: "Yearly rotation of key-encryption keys, 2028"
version: "1.1.0"
status: "Approved"
owner: "Data platform team"
start: "2028-10-02"
end: "2028-10-29"
language: "en"
date: "2028-11-13"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Data platform team"
  reviewers:
    - "Security team"
    - "Operations data engineers (version 1.1)"
  approvers:
    - "Head of the data platform"
    - "Head of security"
  history:
    - version: "1.0.0"
      date: "2028-10-02"
      author: "Data platform team"
      changes: "Re-wrap with inventory and escrow; disable old versions after a restore test from the vault"
    - version: "1.1.0"
      date: "2028-11-13"
      author: "Data platform team"
      changes: "After the refrigeration stream stopped on 29 October: running jobs and their library versions listed before disabling, a minimum library version in the deployment pipeline, results. Sections marked \"added in 1.1\" are new"
---

# Context and Scope {#sec-context_and_scope}

The lakehouse holds about 0.9 petabytes in about 2,400 tables. Each table has its own data keys,
wrapped by key-encryption keys per domain and data class in the cloud key service. The protection
standard requires yearly rotation of key-encryption keys and retirement of old versions within 30
days. The recovery vault needs escrowed copies of every key version that protects its backups.
Nobody has rotated these keys since the lakehouse was built [@erase-handbook-17-6].

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Re-encrypt all data with new keys | Clean break | Rejected: days of compute and high cost for no added safety |
| Automatic rotation, never retire old versions | No work | Rejected: policy requires retirement; old versions would accumulate |
| Re-wrap all table keys with an inventory, then retire | Hours, not days; meets policy | Chosen |

: Methods [@erase-handbook-17-6] {#tbl-methods}

Re-wrapping replaces the key-encryption key and wraps each data key again; data files are not
touched. Re-encrypting 0.9 petabytes would take days; re-wrapping a few thousand data keys takes
hours [@erase-handbook-17-5]. Re-wrapping does not help if a data key itself is exposed: only
rewriting those files with new keys does. This plan is the scheduled rotation, not a response to a
leak [@erase-handbook-17-5].

<!-- standards -->

# Baseline {#sec-baseline}

36 key-encryption keys, one version each since the build, wrapping the data keys of about 2,400
tables [@erase-assumptions]. Jobs fetch data keys through the shared crypto library; its current
version keeps unwrapped keys in memory only and fetches them again after a restart [@erase-handbook-17-2] [@erase-assumptions].

# Target {#sec-target}

New versions active and escrowed, every table key wrapped with them, old versions disabled within
30 days, and the same job ready for next year's rotation [@erase-handbook-17-6].

# Strategy by Workload {#sec-strategy_by_workload}

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

```diagram
type: dataflow
id: fig-rotation
orientation: portrait
title: "Rotation with escrow and inventory"
alt: "The security team creates new versions of the key-encryption keys and escrows copies in the recovery vault. The re-wrap job reads the inventory of table keys from the catalog, unwraps each data key with the old version and wraps it with the new one, writing progress to the inventory. A restore test from the vault comes before the old versions are disabled."
elements:
  - {id: sec, kind: external, label: "Security team", at: [0, 0]}
  - {id: inv, kind: store, label: "D1 Inventory of table keys", at: [0, 1]}
  - {id: esc, kind: process, label: "1. New versions, escrowed", at: [1, 0]}
  - {id: job, kind: process, label: "2. Re-wrap job", at: [1, 1]}
  - {id: vault, kind: store, label: "D2 Recovery vault: escrow", at: [2, 0]}
  - {id: tbl, kind: store, label: "D3 2,400 wrapped keys", at: [2, 1]}
  - {id: test, kind: process, label: "3. Restore test from vault", at: [3, 0]}
  - {id: ks, kind: external, label: "Key service: old versions disabled", at: [3, 1]}
relations:
  - {from: sec, to: esc, label: "Approves"}
  - {from: inv, to: job, label: "Tables"}
  - {from: esc, to: job, label: "New version"}
  - {from: esc, to: vault, label: "Copies"}
  - {from: job, to: tbl, label: "Re-wrapped"}
  - {from: vault, to: test, label: "Escrowed keys"}
  - {from: test, to: ks, label: "Passed"}
```

| Step | Date |
| :--- | :--- |
| Job and inventory built (three weeks, one engineer) | 11 September to 29 September |
| New versions created and escrowed (a day of coordination with security) | Monday 16 October |
| Re-wrap | Tuesday 17 October, about three hours |
| Restore test from the vault | Friday 27 October |
| Old versions disabled | Sunday 29 October |

: Schedule; durations from the handbook [@erase-handbook-17-6], dates assumed [@erase-assumptions] {#tbl-schedule}

# Dependencies {#sec-dependencies}

- Escrow in the vault before any data key is re-wrapped (KR-02 before KR-04).
- The inventory comes from the catalog; a table missing from the catalog is missing from the rotation.
- Security approves disabling old versions only after the inventory shows zero dependencies and the restore test succeeds [@erase-handbook-17-6].

# Cutover {#sec-cutover}

There is no cutover for readers. Old versions remain available for decryption until re-wrapping is
complete and the inventory shows no dependency [@erase-handbook-17-5].

# Rollback {#sec-rollback}

Until old versions are disabled, nothing is lost: data keys wrapped with either version can be
unwrapped. A disabled version can be enabled again by the security team; a destroyed version
cannot, which is why this plan disables old versions for daily use and does not destroy them. Their
escrowed copies stay in the vault until the last backup they protect has expired [@erase-handbook-17-6].

# Validation and Acceptance {#sec-validation_and_acceptance}

- The inventory shows zero table keys on old versions.
- A table backup restores and reads with keys taken from the vault.
- (Added in 1.1) No running job uses a crypto library below the minimum version.

**Results.**

| Measure | Value |
| :--- | :--- |
| Tables re-wrapped | About 2,400 |
| Data rewritten | 0 bytes |
| Duration of re-wrap | About 3 hours |
| Key service calls | About 19,000 |
| Jobs that failed during rotation | 1 streaming job |
| Time to retire old versions | 12 days |

: Results [@erase-handbook-17-6] {#tbl-results}

# Decommissioning {#sec-decommissioning}

Old versions were disabled for daily use on Sunday 29 October 2028, twelve days after the re-wrap,
within the 30-day limit. Their escrowed copies stay in the recovery vault until the last backup they
protect has expired [@erase-handbook-17-6].

# Risks {#sec-risks}

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A table missing from the inventory | Its data unreadable after disablement | Inventory from the catalog; zero dependencies checked before disabling |
| Backups protected by old versions | Vault restore fails | Escrow and a restore test from the vault before disabling |
| A job holding an old wrapped key | The job stops at its next unwrap | (1.1) Running jobs and library versions listed before disabling |
| Key service rate limits | Re-wrap slows | Batches; about 19,000 calls spread over three hours |

: Risks [@erase-handbook-17-5] [@erase-handbook-17-6] {#tbl-risks}

## The stream that kept an old key (added in 1.1) {#sec-stream}

On the day the old versions were disabled, the streaming job that writes refrigeration readings
stopped. It ran an old version of the shared crypto library, from before the library stopped keeping
wrapped keys in checkpoints. At start it had stored its data key, wrapped with the old version, in its checkpoint. The inventory
listed table keys, not keys held in job checkpoints. An hour after disablement a worker restarted
and tried to unwrap the stored key. The key service refused, and the job could no longer write.
About 25 minutes of readings were buffered in the stream and replayed after a restart with the
current library [@erase-handbook-17-6].

The review found 11 more jobs on old library versions. They had not failed only because they had
restarted since the re-wrap and fetched fresh keys [@erase-handbook-17-6].

| Change | State on 13 November |
| :--- | :--- |
| The deployment pipeline rejects jobs using a crypto library below the minimum version | Live |
| The rotation runbook lists running jobs and their library versions before disabling anything | Part of the runbook |
| The 11 jobs upgraded to the current library | Done |

: Changes after 29 October [@erase-handbook-17-6] [@erase-assumptions] {#tbl-stream}

Rotation tests not only keys but every job that ever cached one [@erase-handbook-17-6].

# Communication {#sec-communication}

- Domain teams received the schedule on 2 October and the disablement date a week ahead.
- (Added in 1.1) Owners of streaming jobs are told directly, with the minimum library version.
