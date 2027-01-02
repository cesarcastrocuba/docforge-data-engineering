# Incident Postmortem: The Backfill That Reached the Warehouse

*Ninety intervals started at once, a replica that held its primary back, and a morning shift that waited forty minutes*

2028-05-02
<a id="sec-summary"></a>

# Summary

On Tuesday 18 April 2028 at 05:30, a backfill of 90 days for the new stock snapshot graph started all 90 intervals at once. Each ran a heavy query on a replica of the warehouse management database, the system that directs picking in the distribution center [1].

**The replica fell behind, and the primary waited for it.** A setting chosen years earlier for safety made the primary hold its writes until the replica confirmed them. Write latency rose from milliseconds to seconds, and hand scanners timed out. The morning shift's picking started 40 minutes late, and about 300 store deliveries left late that day [1].

The warehouse team found the load and stopped it within 20 minutes of opening its incident. We learned of it from their channel [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 46m |
| Time to mitigate | Detected → Mitigated | 25m |
| Time to resolve | Mitigated → Resolved | 7h 15m |
| Total duration | Started → Resolved | 8h 26m |
| Impact duration | Started → Mitigated | 1h 11m |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles, not people. The engineer who started the backfill is one of its authors, by choice.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact on 18 April 2028; 40 minutes and about 300 deliveries from the handbook [1], the rest from our records [2]

| Measure | Value |
| :--- | :--- |
| Delay of morning picking | About 40 minutes |
| Store deliveries that left late | About 300 |
| Duration of high write latency on the primary | About 57 minutes, 05:48 to 06:45 |
| Orders lost or picked wrongly | None found |
| Data wrong in the platform | None; the backfill was cleared and rerun |

Stores received their goods later in the day. Fresh products had a shorter selling day in the stores served first by the late trucks. We did not measure the effect on sales or waste, because the data needed to separate it from an ordinary Tuesday after a holiday does not exist.

<a id="sec-root_causes"></a>

# Root Causes

<a id="fig-chain"></a>

![The orchestrator starts 90 intervals of the backfill at once. Each sends a heavy query to the warehouse management replica. The replica falls behind in replication, and replication makes the primary wait for the replica under load, so its writes slow down. Hand scanners in the distribution center wait for the primary and time out.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: How a backfill in the data platform slowed a scanner in the warehouse

**The orchestrator did what it was told.** The graph had no concurrency limit. An orchestrator that can start 90 tasks at once will [3]. Our migration plan had named this risk and given pools as the response. It had left the choice to each graph, and this graph had not made it.

**The replica was not separate from the primary.** We read from a replica so that our queries would not touch the warehouse's own users. Under load, the configuration made the primary wait for the replica to confirm writes. A failure in a system we thought was isolated passed straight through to the system it protected [1].

**Nothing told us.** The graph did not fail. The replica's alerts went to the warehouse team, as they should. Our own monitors watched our tasks, which were running normally from their point of view.

**The time of day.** 05:30 was chosen so that the backfill would be finished before the working day. It was half an hour before the morning shift, and the queries were still running when it began.

<a id="sec-trigger"></a>

# Trigger

The stock snapshot pipeline needed 90 days of history before supply chain could use it. The engineer started the backfill before a morning break, expecting it to run quietly for a few hours [1]. Backfills had been started this way on other graphs before. None of those graphs read an operational source.

<a id="sec-resolution"></a>

# Resolution

At 06:40 the warehouse team killed the 90 sessions. The orchestrator retried 14 intervals, as its retry policy said, and they were killed again at 06:44. Write latency returned to normal at 06:45 [2]. At 07:10 the data team paused the graph.

The backfill ran again in the agreed nightly window, 22:00 to 04:00, from Saturday 29 April, two intervals at a time, through a pool of two slots for the warehouse replica. It finished on the third night, Tuesday 2 May at 03:40, outside working hours, and nobody in the warehouse noticed it [2].

<a id="sec-detection"></a>

# Detection

The warehouse team detected the incident from its scanners, not from its database: the first sign was the morning shift's complaints at 06:00. They traced the load to the replica within 20 minutes of opening the incident [1]. The sessions all came from one service account with a generic name, so the next step, finding whose graph it was, took a message to the platform channel.

We would not have detected it at all. That is the finding that action NB-PM-05 answers.

<a id="sec-action_items"></a>

# Action Items

The first three actions make the safe way the default. The fourth removes the setting that let our trouble reach the primary.

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| NB-PM-01 · Give every graph that reads an operational source a pool for that source, with slots agreed with its owner; verified when a graph without a pool fails its deployment | P0 · Prevent |
| NB-PM-02 · Set the default backfill concurrency to two and require a reason in the run history; verified by a test backfill that asks for 90 and receives two | P0 · Prevent |
| NB-PM-03 · Allow backfills of operational sources only in a window outside business hours and with a note in the source owner's channel; verified by the orchestrator refusing a start at 05:30 | P0 · Prevent |
| NB-PM-04 · Review the replica setting that makes the primary wait for the replica under load, and change it; verified by a load test on the replica with the primary's latency recorded | P1 · Prevent |
| NB-PM-05 · Send alerts of the platform's service accounts on operational databases to the data team's on-call as well; verified with a planted alert | P1 · Detect |
| NB-PM-06 · Write the runbook for backfills: reason, window, pool, concurrency, who to tell, how to stop; verified by a new engineer running a backfill from it alone | P1 · Process |
| NB-PM-07 · Give each graph's service account the name of the graph, not a shared name; verified by listing sessions on the replica | P1 · Detect |
| NB-PM-08 · Add the warehouse team as reviewer of every graph that reads its systems | P1 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| NB-PM-01 | Orchestration product lead | 2028-04-25 | Done | DPL-412 |
| NB-PM-02 | Orchestration product lead | 2028-04-25 | Done | DPL-413 |
| NB-PM-03 | Orchestration product lead | 2028-04-25 | Done | DPL-414 |
| NB-PM-04 | Warehouse operations manager | 2028-05-31 | Open | WMS-207 |
| NB-PM-05 | Head of the data platform | 2028-05-15 | Open | DPL-415 |
| NB-PM-06 | Engineer who started the backfill | 2028-05-12 | Open | DPL-416 |
| NB-PM-07 | Orchestration product lead | 2028-05-31 | Open | DPL-417 |
| NB-PM-08 | Orchestration product lead | 2028-05-08 | Open | DPL-418 |

**Limits by source, not by graph.** A pool belongs to the source and is shared by every graph that reads it. Its slots are agreed with the source owner, who can lower them in a busy week without asking us [1].

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The warehouse team traced the load in 20 minutes and stopped it without waiting for us.
- The data was never wrong: the backfill wrote nothing that had to be repaired, because each interval overwrites its own day.
- The engineer who started the backfill volunteered to write the runbook for backfills, due 12 May (NB-PM-06) [1].

<a id="sec-went_wrong"></a>

## What went wrong

- A risk named in our plan was left to each graph to handle.
- Our monitoring could not see harm that we caused outside the platform.
- The retry policy restarted 14 intervals that a person had just stopped. A retry cannot tell an outage from a decision.
- The margin model's backfill in March had run eight intervals at a time on weekends [3]. We did not turn that good practice into a rule.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was the Tuesday after Easter Monday, a quiet trading day, not the Saturday before Easter, when stores need their fullest deliveries.
- The warehouse primary slowed down and did not stop. Picking resumed as soon as the queries were killed.
- The warehouse team's on-call engineer knew the replica setting and suspected it at once.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -158:34 2028-04-11 15:00+02:00 | The new stock snapshot graph passes review; it reads the warehouse management replica, and its backfill of 90 daily intervals is planned for "after the first runs" | Pull request |
| -6:04 2028-04-17 23:30+02:00 | The stock snapshot graph runs its first nightly interval without problems | Run history |
| -0:04 05:30+02:00 | An engineer starts the backfill of 90 days and goes on a morning break; the graph has no concurrency limit, and the orchestrator starts all 90 intervals | Run history |
| +0:00 05:34+02:00 | 90 heavy queries run on the replica; its replication falls behind | Database monitoring |
| +0:14 05:48+02:00 | The primary starts to wait for the replica under load, as configured years earlier; write latency rises from milliseconds to seconds | Database monitoring |
| +0:26 06:00+02:00 | The morning shift starts in the distribution center; hand scanners begin to time out | Warehouse incident channel |
| +0:46 06:20+02:00 | The warehouse team opens an incident | Warehouse incident channel |
| +1:04 06:38+02:00 | The warehouse team traces the load to 90 sessions of one service account on the replica | Warehouse incident channel |
| +1:06 06:40+02:00 | The warehouse team kills the sessions; the orchestrator retries 14 intervals, which are killed again at 06:44 | Database monitoring |
| +1:11 06:45+02:00 | Write latency on the primary is back to normal; scanners had recovered from about 06:40 as the load fell | Warehouse incident channel |
| +1:36 07:10+02:00 | The data team learns of the incident from the warehouse team's channel and pauses the graph | Data platform channel |
| +1:41 07:15+02:00 | The engineer returns from the break and joins the incident | Data platform channel |
| +8:26 14:00+02:00 | About 300 store deliveries have left late; the backfill is cleared with the reason "incident" | Warehouse incident channel |
| +52:26 2028-04-20 10:00+02:00 | Joint review with the warehouse team | Minutes |
| +170:26 2028-04-25 08:00+02:00 | Pools for operational sources, a default backfill concurrency of two and the window rule are active | Release record |
| +280:26 2028-04-29 22:00+02:00 | The backfill runs again in the agreed window, 22:00 to 04:00, two intervals at a time, through the warehouse replica pool; it finishes on the third night, 2 May at 03:40 | Run history |

<a id="sec-supporting_information"></a>

# Supporting Information

- Run history of the stock snapshot graph, 17 April to 2 May 2028.
- Database monitoring of the warehouse replica and primary, 05:00 to 08:00 on 18 April.
- The backfill runbook, version 1.0, due 12 May 2028.
- Version 1.1 of the migration plan, due 8 May 2028, with the rules for operational sources.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.6: Worked Example — Untangling the Night Batch*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
2. DocForge data engineering examples (2026). *Nothing failed, everything was late: illustrative assumptions (cases/night-batch/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 9.3: Dependencies and Backfills*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch09-orchestration-and-workflows.qmd
