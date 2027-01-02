# Sales History in Sorted Columnar Files

*Seven years of store sales, three layouts measured on one month, and the amendment of January 2028 that put money first*

2027-11-22
<a id="sec-context"></a>

# Context and Problem Statement

Every night each store's till system sends one semicolon-separated file. There are about 220 files and 2.4 million sales lines a day [1]. The platform keeps the files as received and has converted them into a table of comma-separated files for analysts. Seven years of history occupy about 4.6 terabytes. A typical query, one month and a few stores, runs for 12 minutes and reads 54 gigabytes [1].

The governance office has asked for a third less storage within two years. Sales history is one of the largest tables of the platform. We have three weeks and may not change the till systems [1].

**In which layout should sales history be stored, so that it is small, fast to read and the same history as the till files?**

*Note added with the amendment of 10 January 2028:* the third part of the question was in our first draft but did not reach the decision drivers. The amendment in [More Information](#sec-more_information) says what that cost.

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- **Bytes read by a typical query.** Analysts filter by date first and by store second; the layout must let the engine skip what is not asked for [2].
- **Size and cost.** The table costs about 4,100 euros a year in storage [1].
- **Files that engines like.** 220 small files a day are a known problem in lakes [3].
- **No change at the tills.** The parser must handle what the stores send today, including one store that writes decimal commas [1].
- **Reversible.** Raw files stay in the raw zone as received for 13 months, as the retention policy requires, and the old text table is kept for earlier years until the new table is reconciled, so history can be rewritten [1] [4].

<a id="sec-considered_options"></a>

# Considered Options

We measured three options on the September 2027 sales of all stores, one month of real data [4].

<a id="tbl-options"></a>**Table 1.** Three layouts on one month of sales; sizes from the handbook [1], read shares from our test [4]

| Option | Size for one month | Bytes read, typical query (one month, a few stores) | Remarks |
| :--- | ---: | ---: | :--- |
| 1. Keep text, compress with gzip | 15 GB | About 15 GB: whole files | Not splittable; no column skipping |
| 2. Parquet with Snappy, partitioned by date | 7.1 GB | About 3.5 GB: needed columns of every file | Little skipping within a date |
| 3. Parquet with Zstandard, partitioned by date, sorted by store and product | 4.2 GB | About 1.3 GB: needed columns, only the blocks of the stores asked for | Chosen |

Two other ideas were dropped before measuring. ORC compresses as well as Parquet, but two of our engines read Parquet better [4]. Avro is a row format and belongs to the events, not to history that is scanned by column [5].

<a id="sec-decision_outcome"></a>

# Decision Outcome

**Chosen option: 3, Parquet with Zstandard, partitioned by date, sorted by store and then product.** It reads the least and is the smallest. The sort order gives each row group a narrow range of stores, so the statistics of the files let the engine skip most of a day [2]. Snappy is faster to decompress, but our queries spend their time reading, not decompressing [3].

<a id="fig-layout"></a>

![About 220 till files arrive every night and are kept as received in the raw zone. A parser reads them into typed rows. A writer sorts the rows by store and product and writes Parquet files with Zstandard, partitioned by date. Analysts query the table.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: From till files to sorted columnar history

The table stays as Parquet files in date folders; a nightly job compacts them. A later move to the platform's open table format will turn compaction and sorting into table maintenance [1]. The nightly load, about 2.4 million lines, writes four files instead of 220; the compaction job keeps them at a few hundred megabytes [1] [4].

<a id="sec-consequences"></a>

## Consequences

- Good: history shrinks from about 4.6 TB to about 0.35 TB (4.2 GB a month over 84 months), and a month query should take under a minute.
- Good: the raw zone keeps 13 months of till files and the old text table keeps earlier years, so a later fault in the parser can be repaired by rewriting history.
- Bad: rewriting seven years costs one long cluster run, about 31 hours [1].
- Bad: the parser becomes code that we own, with the dialects of every till system in it.
- Neutral: recent history exists twice, once raw and once columnar, and older years twice until the old text table is retired.

<a id="sec-confirmation"></a>

## Confirmation

Before the switch: row counts per store and day equal between raw files and table; 30 sampled rows compared by eye; the three typical queries of commercial reporting timed [1].

These checks were the ones that passed. [More Information](#sec-more_information) records the check that was missing.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Option 1: Keep text, compress with gzip

- Good: no new code; the reporting tool reads it today.
- Bad: a gzip file cannot be split, so one large file is read by one task [3].
- Bad: every query reads every column.

## Option 2: Parquet with Snappy, partitioned by date

- Good: columnar, so a query reads only the columns it needs.
- Good: Snappy is fast and the default of many engines.
- Bad: rows within a day are in arrival order, so statistics span all stores and skip little [2].

## Option 3: Parquet with Zstandard, partitioned by date, sorted by store and product

- Good: smallest and fastest for our filters.
- Good: sort order and file size can be kept by a compaction job, later by table maintenance.
- Bad: the sort costs time in each load; about four minutes a night in our test [4].

<a id="sec-more_information"></a>

# More Information

**Results after the switch of 6 December 2027.**

<a id="tbl-results"></a>**Table 2.** Results; all values from the handbook [1]

| Measure | Before | After |
| :--- | ---: | ---: |
| History size, analysis table | 4.6 TB | 0.35 TB |
| Typical month query | 12 min | 40 s |
| Bytes read by typical query | 54 GB | 1.3 GB |
| Daily files in the table | 220 | 4 |
| Storage cost of the table per year | about 4,100 EUR | about 310 EUR |

The work took 13 engineer-days and 31 hours of cluster time [1].

**Amendment of 10 January 2028: amounts are decimals from the first parse onward.**

On 20 December 2027 a finance analyst reconciled the year's sales against the general ledger. The new table was 1,184 euros lower over seven years [1]. The difference was tiny in proportion. Finance does not accept unexplained differences of any size.

Discount lines written by the acquired chain's old tills, from 1 November 2024 until their replacement in 2026, carry amounts with three decimals. The parser read them as floating-point numbers and rounded to two decimals afterward. A halfway value such as 0.145 is stored in binary slightly below 0.145, so it became 0.14 instead of 0.15. The tills round half up. About 118,400 halfway values whose binary form fell just below the decimal came out one cent short; the others rounded correctly [1]. Our confirmation had counted rows and looked at samples. Neither can see a cent.

<a id="tbl-amendment"></a>**Table 3.** Checks before and after the amendment [1]

| Check | Before the amendment | After the amendment |
| :--- | :--- | :--- |
| Rows per store and day | Yes | Yes |
| Total amount per store and day, raw against table, to the cent | No | Yes, after every load |
| Parser tests for till dialects | Some | 42, including quoted semicolons and decimal commas |
| Amount type in the parser | Floating point, then rounded | Decimal from the first read, rounded half up to two decimals as the tills do |

History was rewritten over the weekend of 8 and 9 January 2028: from raw files for the last 13 months, and from the amounts kept as strings in the old text table for earlier years. The 1,184 euros came back, and the reconciliation matched to the cent for the first time in seven years. The old text table had been 37 euros off as well, through a different rounding in the reporting tool [1]. Without the raw files and the old table the rewrite would not have been possible; the fifth driver of this record, reversibility, paid for itself in its first month.

The decision itself is unchanged. The amendment adds a decision driver that should have been first: **a load is correct when its money agrees, not when its rows do.** The finance controller now signs every change to the parser [4].

**Amendment of 20 March 2028: the sum check stops a load.** On 14 March 2028 the sum check failed for one store. Its new till firmware wrote every amount with three decimals [1] [4]. The load stopped, as intended. The parser now accepts three decimals only on discount lines from the acquired chain's old tills before October 2026, whose rounding rule is known; any other amount with more than two decimals stops the load, with a message to the point-of-sale team.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.6: Worked Example — Shrinking the Sales Files*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.2: Parquet and ORC*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.4: Compression and Encoding*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
4. DocForge data engineering examples (2026). *The cent that came back: illustrative assumptions (cases/store-sales-pipeline/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 2.3: Avro, Protocol Buffers and JSON*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch02-data-formats-serialization.qmd
