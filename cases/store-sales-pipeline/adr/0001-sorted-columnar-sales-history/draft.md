---
title: "Sales History in Sorted Columnar Files"
subtitle: "Seven years of store sales, three layouts measured on one month, and the amendment of January 2028 that put money first"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2027-11-22"
decision_makers:
  - "Data engineer for sales"
  - "Head of the data platform"
consulted:
  - "Storage product lead"
  - "Two analysts of commercial reporting"
  - "Finance controller (amendments only)"
informed:
  - "The 14 consumer teams of store sales"
  - "Governance office"
tags:
  - "file formats"
  - "sales history"
  - "reconciliation"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Every night each store's till system sends one semicolon-separated file. There are about 220 files and 2.4 million sales lines a day [@till-handbook-2-6]. The platform keeps the files as received and has converted them into a table of comma-separated files for analysts. Seven years of history occupy about 4.6 terabytes. A typical query, one month and a few stores, runs for 12 minutes and reads 54 gigabytes [@till-handbook-2-6].

The governance office has asked for a third less storage within two years. Sales history is one of the largest tables of the platform. We have three weeks and may not change the till systems [@till-handbook-2-6].

**In which layout should sales history be stored, so that it is small, fast to read and the same history as the till files?**

*Note added with the amendment of 10 January 2028:* the third part of the question was in our first draft but did not reach the decision drivers. The amendment in @sec-more_information says what that cost.

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- **Bytes read by a typical query.** Analysts filter by date first and by store second; the layout must let the engine skip what is not asked for [@till-handbook-2-2].
- **Size and cost.** The table costs about 4,100 euros a year in storage [@till-handbook-2-6].
- **Files that engines like.** 220 small files a day are a known problem in lakes [@till-handbook-2-4].
- **No change at the tills.** The parser must handle what the stores send today, including one store that writes decimal commas [@till-handbook-2-6].
- **Reversible.** Raw files stay in the raw zone as received for 13 months, as the retention policy requires, and the old text table is kept for earlier years until the new table is reconciled, so history can be rewritten [@till-handbook-2-6] [@till-assumptions].

# Considered Options {#sec-considered_options}

We measured three options on the September 2027 sales of all stores, one month of real data [@till-assumptions].

| Option | Size for one month | Bytes read, typical query (one month, a few stores) | Remarks |
| :--- | ---: | ---: | :--- |
| 1. Keep text, compress with gzip | 15 GB | About 15 GB: whole files | Not splittable; no column skipping |
| 2. Parquet with Snappy, partitioned by date | 7.1 GB | About 3.5 GB: needed columns of every file | Little skipping within a date |
| 3. Parquet with Zstandard, partitioned by date, sorted by store and product | 4.2 GB | About 1.3 GB: needed columns, only the blocks of the stores asked for | Chosen |

: Three layouts on one month of sales; sizes from the handbook [@till-handbook-2-6], read shares from our test [@till-assumptions] {#tbl-options}

Two other ideas were dropped before measuring. ORC compresses as well as Parquet, but two of our engines read Parquet better [@till-assumptions]. Avro is a row format and belongs to the events, not to history that is scanned by column [@till-handbook-2-3].

# Decision Outcome {#sec-decision_outcome}

**Chosen option: 3, Parquet with Zstandard, partitioned by date, sorted by store and then product.** It reads the least and is the smallest. The sort order gives each row group a narrow range of stores, so the statistics of the files let the engine skip most of a day [@till-handbook-2-2]. Snappy is faster to decompress, but our queries spend their time reading, not decompressing [@till-handbook-2-4].

```diagram
type: dataflow
id: fig-layout
orientation: portrait
title: "From till files to sorted columnar history"
alt: "About 220 till files arrive every night and are kept as received in the raw zone. A parser reads them into typed rows. A writer sorts the rows by store and product and writes Parquet files with Zstandard, partitioned by date. Analysts query the table."
elements:
  - {id: till, kind: external, label: "220 till files a night", at: [0, 0]}
  - {id: raw, kind: store, label: "Raw zone, as received", at: [1, 0]}
  - {id: parse, kind: process, label: "Parser: typed rows", at: [1, 1]}
  - {id: write, kind: process, label: "Writer: sort by store, product", at: [1, 2]}
  - {id: table, kind: store, label: "Sales history, Parquet and Zstandard", at: [2, 2]}
  - {id: ana, kind: external, label: "Analysts and reports", at: [3, 2]}
relations:
  - {from: till, to: raw, label: "Copy"}
  - {from: raw, to: parse, label: "Read"}
  - {from: parse, to: write, label: "Rows"}
  - {from: write, to: table, label: "Files"}
  - {from: table, to: ana, label: "Queries"}
```

The table stays as Parquet files in date folders; a nightly job compacts them. A later move to the platform's open table format will turn compaction and sorting into table maintenance [@till-handbook-2-6]. The nightly load, about 2.4 million lines, writes four files instead of 220; the compaction job keeps them at a few hundred megabytes [@till-handbook-2-6] [@till-assumptions].

## Consequences {#sec-consequences}

- Good: history shrinks from about 4.6 TB to about 0.35 TB (4.2 GB a month over 84 months), and a month query should take under a minute.
- Good: the raw zone keeps 13 months of till files and the old text table keeps earlier years, so a later fault in the parser can be repaired by rewriting history.
- Bad: rewriting seven years costs one long cluster run, about 31 hours [@till-handbook-2-6].
- Bad: the parser becomes code that we own, with the dialects of every till system in it.
- Neutral: recent history exists twice, once raw and once columnar, and older years twice until the old text table is retired.

## Confirmation {#sec-confirmation}

Before the switch: row counts per store and day equal between raw files and table; 30 sampled rows compared by eye; the three typical queries of commercial reporting timed [@till-handbook-2-6].

These checks were the ones that passed. @sec-more_information records the check that was missing.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Option 1: Keep text, compress with gzip

- Good: no new code; the reporting tool reads it today.
- Bad: a gzip file cannot be split, so one large file is read by one task [@till-handbook-2-4].
- Bad: every query reads every column.

## Option 2: Parquet with Snappy, partitioned by date

- Good: columnar, so a query reads only the columns it needs.
- Good: Snappy is fast and the default of many engines.
- Bad: rows within a day are in arrival order, so statistics span all stores and skip little [@till-handbook-2-2].

## Option 3: Parquet with Zstandard, partitioned by date, sorted by store and product

- Good: smallest and fastest for our filters.
- Good: sort order and file size can be kept by a compaction job, later by table maintenance.
- Bad: the sort costs time in each load; about four minutes a night in our test [@till-assumptions].

# More Information {#sec-more_information}

**Results after the switch of 6 December 2027.**

| Measure | Before | After |
| :--- | ---: | ---: |
| History size, analysis table | 4.6 TB | 0.35 TB |
| Typical month query | 12 min | 40 s |
| Bytes read by typical query | 54 GB | 1.3 GB |
| Daily files in the table | 220 | 4 |
| Storage cost of the table per year | about 4,100 EUR | about 310 EUR |

: Results; all values from the handbook [@till-handbook-2-6] {#tbl-results}

The work took 13 engineer-days and 31 hours of cluster time [@till-handbook-2-6].

**Amendment of 10 January 2028: amounts are decimals from the first parse onward.**

On 20 December 2027 a finance analyst reconciled the year's sales against the general ledger. The new table was 1,184 euros lower over seven years [@till-handbook-2-6]. The difference was tiny in proportion. Finance does not accept unexplained differences of any size.

Discount lines written by the acquired chain's old tills, from 1 November 2024 until their replacement in 2026, carry amounts with three decimals. The parser read them as floating-point numbers and rounded to two decimals afterward. A halfway value such as 0.145 is stored in binary slightly below 0.145, so it became 0.14 instead of 0.15. The tills round half up. About 118,400 halfway values whose binary form fell just below the decimal came out one cent short; the others rounded correctly [@till-handbook-2-6]. Our confirmation had counted rows and looked at samples. Neither can see a cent.

| Check | Before the amendment | After the amendment |
| :--- | :--- | :--- |
| Rows per store and day | Yes | Yes |
| Total amount per store and day, raw against table, to the cent | No | Yes, after every load |
| Parser tests for till dialects | Some | 42, including quoted semicolons and decimal commas |
| Amount type in the parser | Floating point, then rounded | Decimal from the first read, rounded half up to two decimals as the tills do |

: Checks before and after the amendment [@till-handbook-2-6] {#tbl-amendment}

History was rewritten over the weekend of 8 and 9 January 2028: from raw files for the last 13 months, and from the amounts kept as strings in the old text table for earlier years. The 1,184 euros came back, and the reconciliation matched to the cent for the first time in seven years. The old text table had been 37 euros off as well, through a different rounding in the reporting tool [@till-handbook-2-6]. Without the raw files and the old table the rewrite would not have been possible; the fifth driver of this record, reversibility, paid for itself in its first month.

The decision itself is unchanged. The amendment adds a decision driver that should have been first: **a load is correct when its money agrees, not when its rows do.** The finance controller now signs every change to the parser [@till-assumptions].

**Amendment of 20 March 2028: the sum check stops a load.** On 14 March 2028 the sum check failed for one store. Its new till firmware wrote every amount with three decimals [@till-handbook-2-6] [@till-assumptions]. The load stopped, as intended. The parser now accepts three decimals only on discount lines from the acquired chain's old tills before October 2026, whose rounding rule is known; any other amount with more than two decimals stops the load, with a message to the point-of-sale team.
