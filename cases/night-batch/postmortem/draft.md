---
title: "Incident Postmortem: The Backfill That Reached the Warehouse"
subtitle: "Ninety intervals started at once, a replica that held its primary back, and a morning shift that waited forty minutes"
doc_type: "postmortem"
incident_id: "DPL-2028-04"
service: "Stock snapshot graph and the warehouse management database"
severity: "sev2"
status: "final"
authors:
  - "Orchestration product lead"
  - "Engineer who started the backfill"
  - "Warehouse operations manager"
date: "2028-05-02"
started: "2028-04-18T05:34:00+02:00"
detected: "2028-04-18T06:20:00+02:00"
mitigated: "2028-04-18T06:45:00+02:00"
resolved: "2028-04-18T14:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Orchestration product lead"
  reviewers:
    - "Warehouse operations manager"
    - "Supply chain data engineers"
    - "Database team of the warehouse management system"
  approvers:
    - "Head of the data platform"
  history:
    - version: "1.0.0"
      date: "2028-05-02"
      author: "Orchestration product lead"
      changes: "Final version after the joint review of 20 April and the second run of the backfill"
---

# Summary {#sec-summary}

On Tuesday 18 April 2028 at 05:30, a backfill of 90 days for the new stock snapshot graph started all 90 intervals at once. Each ran a heavy query on a replica of the warehouse management database, the system that directs picking in the distribution center [@night-handbook-9-6].

**The replica fell behind, and the primary waited for it.** A setting chosen years earlier for safety made the primary hold its writes until the replica confirmed them. Write latency rose from milliseconds to seconds, and hand scanners timed out. The morning shift's picking started 40 minutes late, and about 300 store deliveries left late that day [@night-handbook-9-6].

The warehouse team found the load and stopped it within 20 minutes of opening its incident. We learned of it from their channel [@night-handbook-9-6].

<!-- postmortem-metrics -->

<!-- standards -->

This review names roles, not people. The engineer who started the backfill is one of its authors, by choice.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Delay of morning picking | About 40 minutes |
| Store deliveries that left late | About 300 |
| Duration of high write latency on the primary | About 57 minutes, 05:48 to 06:45 |
| Orders lost or picked wrongly | None found |
| Data wrong in the platform | None; the backfill was cleared and rerun |

: Impact on 18 April 2028; 40 minutes and about 300 deliveries from the handbook [@night-handbook-9-6], the rest from our records [@night-assumptions] {#tbl-impact}

Stores received their goods later in the day. Fresh products had a shorter selling day in the stores served first by the late trucks. We did not measure the effect on sales or waste, because the data needed to separate it from an ordinary Tuesday after a holiday does not exist.

# Root Causes {#sec-root_causes}

```diagram
type: dataflow
id: fig-chain
orientation: portrait
title: "How a backfill in the data platform slowed a scanner in the warehouse"
alt: "The orchestrator starts 90 intervals of the backfill at once. Each sends a heavy query to the warehouse management replica. The replica falls behind in replication, and replication makes the primary wait for the replica under load, so its writes slow down. Hand scanners in the distribution center wait for the primary and time out."
elements:
  - {id: eng, kind: external, label: "Engineer: backfill of 90 days", at: [0, 1]}
  - {id: orch, kind: process, label: "1. Orchestrator: 90 intervals at once", at: [0, 0]}
  - {id: rep, kind: store, label: "D1 Warehouse replica", at: [1, 0]}
  - {id: repl, kind: process, label: "2. Replication: primary waits", at: [1, 1]}
  - {id: pri, kind: store, label: "D2 Warehouse primary", at: [2, 1]}
  - {id: wms, kind: process, label: "3. Warehouse management", at: [2, 0]}
  - {id: scan, kind: external, label: "Hand scanners, morning shift", at: [3, 0]}
relations:
  - {from: eng, to: orch, label: "05:30, no limit"}
  - {from: orch, to: rep, label: "90 heavy queries"}
  - {from: rep, to: repl, label: "Lag"}
  - {from: repl, to: pri, label: "Writes wait"}
  - {from: pri, to: wms, label: "Slow writes"}
  - {from: wms, to: scan, label: "Timeouts"}
```

**The orchestrator did what it was told.** The graph had no concurrency limit. An orchestrator that can start 90 tasks at once will [@night-handbook-9-3]. Our migration plan had named this risk and given pools as the response. It had left the choice to each graph, and this graph had not made it.

**The replica was not separate from the primary.** We read from a replica so that our queries would not touch the warehouse's own users. Under load, the configuration made the primary wait for the replica to confirm writes. A failure in a system we thought was isolated passed straight through to the system it protected [@night-handbook-9-6].

**Nothing told us.** The graph did not fail. The replica's alerts went to the warehouse team, as they should. Our own monitors watched our tasks, which were running normally from their point of view.

**The time of day.** 05:30 was chosen so that the backfill would be finished before the working day. It was half an hour before the morning shift, and the queries were still running when it began.

# Trigger {#sec-trigger}

The stock snapshot pipeline needed 90 days of history before supply chain could use it. The engineer started the backfill before a morning break, expecting it to run quietly for a few hours [@night-handbook-9-6]. Backfills had been started this way on other graphs before. None of those graphs read an operational source.

# Resolution {#sec-resolution}

At 06:40 the warehouse team killed the 90 sessions. The orchestrator retried 14 intervals, as its retry policy said, and they were killed again at 06:44. Write latency returned to normal at 06:45 [@night-assumptions]. At 07:10 the data team paused the graph.

The backfill ran again in the agreed nightly window, 22:00 to 04:00, from Saturday 29 April, two intervals at a time, through a pool of two slots for the warehouse replica. It finished on the third night, Tuesday 2 May at 03:40, outside working hours, and nobody in the warehouse noticed it [@night-assumptions].

# Detection {#sec-detection}

The warehouse team detected the incident from its scanners, not from its database: the first sign was the morning shift's complaints at 06:00. They traced the load to the replica within 20 minutes of opening the incident [@night-handbook-9-6]. The sessions all came from one service account with a generic name, so the next step, finding whose graph it was, took a message to the platform channel.

We would not have detected it at all. That is the finding that action NB-PM-05 answers.

# Action Items {#sec-action_items}

The first three actions make the safe way the default. The fourth removes the setting that let our trouble reach the primary.

<!-- postmortem-actions -->

**Limits by source, not by graph.** A pool belongs to the source and is shared by every graph that reads it. Its slots are agreed with the source owner, who can lower them in a busy week without asking us [@night-handbook-9-6].

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The warehouse team traced the load in 20 minutes and stopped it without waiting for us.
- The data was never wrong: the backfill wrote nothing that had to be repaired, because each interval overwrites its own day.
- The engineer who started the backfill volunteered to write the runbook for backfills, due 12 May (NB-PM-06) [@night-handbook-9-6].

## What went wrong {#sec-went_wrong}

- A risk named in our plan was left to each graph to handle.
- Our monitoring could not see harm that we caused outside the platform.
- The retry policy restarted 14 intervals that a person had just stopped. A retry cannot tell an outage from a decision.
- The margin model's backfill in March had run eight intervals at a time on weekends [@night-handbook-9-3]. We did not turn that good practice into a rule.

## Where we got lucky {#sec-got_lucky}

- It was the Tuesday after Easter Monday, a quiet trading day, not the Saturday before Easter, when stores need their fullest deliveries.
- The warehouse primary slowed down and did not stop. Picking resumed as soon as the queries were killed.
- The warehouse team's on-call engineer knew the replica setting and suspected it at once.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Run history of the stock snapshot graph, 17 April to 2 May 2028.
- Database monitoring of the warehouse replica and primary, 05:00 to 08:00 on 18 April.
- The backfill runbook, version 1.0, due 12 May 2028.
- Version 1.1 of the migration plan, due 8 May 2028, with the rules for operational sources.
