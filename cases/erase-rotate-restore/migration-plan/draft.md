# Migration Plan: First Rotation of the Lakehouse Keys

*Re-wrap 2,400 table keys, escrow the new versions, retire the old ones within 30 days*

2028-11-13
<a id="sec-context_and_scope"></a>

# Context and Scope

The lakehouse holds about 0.9 petabytes in about 2,400 tables. Each table has its own data keys,
wrapped by key-encryption keys per domain and data class in the cloud key service. The protection
standard requires yearly rotation of key-encryption keys and retirement of old versions within 30
days. The recovery vault needs escrowed copies of every key version that protects its backups.
Nobody has rotated these keys since the lakehouse was built [1].

<a id="tbl-methods"></a>**Table 1.** Methods [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Re-encrypt all data with new keys | Clean break | Rejected: days of compute and high cost for no added safety |
| Automatic rotation, never retire old versions | No work | Rejected: policy requires retirement; old versions would accumulate |
| Re-wrap all table keys with an inventory, then retire | Hours, not days; meets policy | Chosen |

Re-wrapping replaces the key-encryption key and wraps each data key again; data files are not
touched. Re-encrypting 0.9 petabytes would take days; re-wrapping a few thousand data keys takes
hours [2]. Re-wrapping does not help if a data key itself is exposed: only
rewriting those files with new keys does. This plan is the scheduled rotation, not a response to a
leak [2].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

36 key-encryption keys, one version each since the build, wrapping the data keys of about 2,400
tables [3]. Jobs fetch data keys through the shared crypto library; its current
version keeps unwrapped keys in memory only and fetches them again after a restart [4] [3].

<a id="sec-target"></a>

# Target

New versions active and escrowed, every table key wrapped with them, old versions disabled within
30 days, and the same job ready for next year's rotation [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| KR-01 | New versions of the 36 key-encryption keys, per domain and data class | Refactor | 1 | Low | Security team | New versions active; new data keys wrapped with them | — |
| KR-02 | Escrow of the new versions in the recovery vault | Refactor | 1 | Low | Security team | Copies in the vault before any re-wrap | KR-01 |
| KR-03 | Inventory of table keys from the catalog (about 2,400 tables) | Refactor | 1 | Medium | Data platform engineers | Every table with its wrapped data keys and key version | — |
| KR-04 | Re-wrap job: unwrap with the old version, wrap with the new, table name as context | Refactor | 2 | Medium | Data platform engineers | Inventory shows 0 table keys on old versions; 0 bytes rewritten | KR-02, KR-03 |
| KR-05 | Restore test of a table backup with keys from the vault | Retain | 3 | Low | Data platform engineers | Restored table readable with escrowed versions | KR-04 |
| KR-06 | Running jobs listed with their crypto library version (added in 1.1) | Refactor | 3 | Medium | Data platform engineers | No running job below the minimum library version | KR-04 |
| KR-07 | Disable old versions of the key-encryption keys | Retire | 4 | Medium | Security team | Within 30 days of the re-wrap; no job fails | KR-05, KR-06 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 14.3% |
| Retain | 1 | 14.3% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 0 | 0.0% |
| Refactor | 5 | 71.4% |
| **Total** | **7** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | KR-01 — New versions of the 36 key-encryption keys, per domain and data class; KR-02 — Escrow of the new versions in the recovery vault; KR-03 — Inventory of table keys from the catalog (about 2,400 tables) | 3 |
| 2 | KR-04 — Re-wrap job: unwrap with the old version, wrap with the new, table name as context | 1 |
| 3 | KR-05 — Restore test of a table backup with keys from the vault; KR-06 — Running jobs listed with their crypto library version (added in 1.1) | 2 |
| 4 | KR-07 — Disable old versions of the key-encryption keys | 1 |

<a id="fig-rotation"></a>

![The security team creates new versions of the key-encryption keys and escrows copies in the recovery vault. The re-wrap job reads the inventory of table keys from the catalog, unwraps each data key with the old version and wraps it with the new one, writing progress to the inventory. A restore test from the vault comes before the old versions are disabled.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Rotation with escrow and inventory

<a id="tbl-schedule"></a>**Table 5.** Schedule; durations from the handbook [1], dates assumed [3]

| Step | Date |
| :--- | :--- |
| Job and inventory built (three weeks, one engineer) | 11 September to 29 September |
| New versions created and escrowed (a day of coordination with security) | Monday 16 October |
| Re-wrap | Tuesday 17 October, about three hours |
| Restore test from the vault | Friday 27 October |
| Old versions disabled | Sunday 29 October |

<a id="sec-dependencies"></a>

# Dependencies

- Escrow in the vault before any data key is re-wrapped (KR-02 before KR-04).
- The inventory comes from the catalog; a table missing from the catalog is missing from the rotation.
- Security approves disabling old versions only after the inventory shows zero dependencies and the restore test succeeds [1].

<a id="sec-cutover"></a>

# Cutover

There is no cutover for readers. Old versions remain available for decryption until re-wrapping is
complete and the inventory shows no dependency [2].

<a id="sec-rollback"></a>

# Rollback

Until old versions are disabled, nothing is lost: data keys wrapped with either version can be
unwrapped. A disabled version can be enabled again by the security team; a destroyed version
cannot, which is why this plan disables old versions for daily use and does not destroy them. Their
escrowed copies stay in the vault until the last backup they protect has expired [1].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

- The inventory shows zero table keys on old versions.
- A table backup restores and reads with keys taken from the vault.
- (Added in 1.1) No running job uses a crypto library below the minimum version.

**Results.**

<a id="tbl-results"></a>**Table 6.** Results [1]

| Measure | Value |
| :--- | :--- |
| Tables re-wrapped | About 2,400 |
| Data rewritten | 0 bytes |
| Duration of re-wrap | About 3 hours |
| Key service calls | About 19,000 |
| Jobs that failed during rotation | 1 streaming job |
| Time to retire old versions | 12 days |

<a id="sec-decommissioning"></a>

# Decommissioning

Old versions were disabled for daily use on Sunday 29 October 2028, twelve days after the re-wrap,
within the 30-day limit. Their escrowed copies stay in the recovery vault until the last backup they
protect has expired [1].

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 7.** Risks [2] [1]

| Risk | Effect | Response |
| :--- | :--- | :--- |
| A table missing from the inventory | Its data unreadable after disablement | Inventory from the catalog; zero dependencies checked before disabling |
| Backups protected by old versions | Vault restore fails | Escrow and a restore test from the vault before disabling |
| A job holding an old wrapped key | The job stops at its next unwrap | (1.1) Running jobs and library versions listed before disabling |
| Key service rate limits | Re-wrap slows | Batches; about 19,000 calls spread over three hours |

<a id="sec-stream"></a>

## The stream that kept an old key (added in 1.1)

On the day the old versions were disabled, the streaming job that writes refrigeration readings
stopped. It ran an old version of the shared crypto library, from before the library stopped keeping
wrapped keys in checkpoints. At start it had stored its data key, wrapped with the old version, in its checkpoint. The inventory
listed table keys, not keys held in job checkpoints. An hour after disablement a worker restarted
and tried to unwrap the stored key. The key service refused, and the job could no longer write.
About 25 minutes of readings were buffered in the stream and replayed after a restart with the
current library [1].

The review found 11 more jobs on old library versions. They had not failed only because they had
restarted since the re-wrap and fetched fresh keys [1].

<a id="tbl-stream"></a>**Table 8.** Changes after 29 October [1] [3]

| Change | State on 13 November |
| :--- | :--- |
| The deployment pipeline rejects jobs using a crypto library below the minimum version | Live |
| The rotation runbook lists running jobs and their library versions before disabling anything | Part of the runbook |
| The 11 jobs upgraded to the current library | Done |

Rotation tests not only keys but every job that ever cached one [1].

<a id="sec-communication"></a>

# Communication

- Domain teams received the schedule on 2 October and the disablement date a week ahead.
- (Added in 1.1) Owners of streaming jobs are told directly, with the minimum library version.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 17.6: Worked Example — Rotating the Lake's Keys*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 17.5: Key Rotation in Practice*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.qmd
3. DocForge data engineering examples (2026). *A restore is a time machine: illustrative assumptions (cases/erase-rotate-restore/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 17.2: Envelope Encryption with Key Services*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch17-encryption-and-secrets-in-data-code.qmd
