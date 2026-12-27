---
title: "Net Sales Defined Once, in a Semantic Layer Owned by Finance"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2028-07-14"
decision_makers:
  - "Chief data officer"
  - "Finance controller"
  - "Analytics engineering lead"
consulted:
  - "Head of commercial reporting"
  - "Head of online performance"
  - "Data protection officer"
informed:
  - "Executive committee"
  - "All report owners"
tags:
  - "metrics"
  - "semantic layer"
  - "ownership"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The executive committee sees net sales in three reports: the finance report, the commercial dashboard and the online performance report. For the same period, they differ by up to 2.7% [@keys-handbook-15-6]. A review found four definitions. They differ on tax, on returns, on gift card sales and on the date used, sale date or posting date. Each team believes its own definition is the official one, and meetings begin with ten minutes of reconciling numbers [@keys-handbook-15-6].

The sales star gives every report the same lines. It does not give them the same arithmetic. **Where does the definition of net sales live, and who may change it?**

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- One number for one name, in every tool.
- Daily and online detail, which the finance report lacks.
- A definition that cannot drift: an earlier alignment of formulas by hand drifted within a year [@keys-handbook-15-6].
- An owner who can say no.
- Reconciliation with the general ledger every month.

# Considered Options {#sec-considered_options}

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Declare the finance report the only source | Quick, clear authority | Rejected: other teams need daily and online detail that finance lacks |
| Align the formulas in each report by hand | No new tools | Rejected: tried once before; drifted within a year |
| A semantic layer with governed metrics, owned by finance | One definition, many tools | Chosen |

: Options [@keys-handbook-15-6] {#tbl-options}

# Decision Outcome {#sec-decision_outcome}

**Chosen option: a semantic layer with governed metrics, owned by finance.** Finance owns the definition: **net sales are after discounts, before returns, excluding tax and gift card sales, by business date.** Returns are a separate metric, and "net sales after returns" a third [@keys-handbook-15-6]. The three are defined in code in the semantic layer, with tests and a monthly reconciliation with the ledger. The three reports are rebuilt on the layer [@keys-handbook-15-6].

```diagram
type: dataflow
id: fig-layer
orientation: portrait
title: "One definition, many tools"
alt: "The sales star feeds the semantic layer, where finance owns the definitions of net sales, returns and net sales after returns. The finance report, the commercial dashboard, the online report and an assistant for managers read the metrics from the layer. A monthly reconciliation compares net sales with the general ledger."
elements:
  - {id: star, kind: store, label: "D1 Sales star", at: [0, 0]}
  - {id: sem, kind: process, label: "1. Semantic layer (finance)", at: [1, 0]}
  - {id: tools, kind: external, label: "Reports and assistant", at: [2, 0]}
  - {id: rec, kind: process, label: "2. Monthly reconciliation", at: [1, 1]}
  - {id: gl, kind: external, label: "General ledger", at: [2, 1]}
relations:
  - {from: star, to: sem, label: "Lines"}
  - {from: sem, to: tools, label: "Metrics"}
  - {from: sem, to: rec, label: "Net sales by month"}
  - {from: rec, to: gl, label: "Difference"}
```

Naming three metrics instead of one metric with switches is deliberate. A switch hides a choice in a setting; a name shows it in every chart title.

## Consequences {#sec-consequences}

- Good: one number for one name. The executive committee sees the same net sales in every report.
- Good: an assistant for managers reads the same metrics through the layer's metric interface [@keys-handbook-15-6].
- Good: the layer's result cache should reduce warehouse cost for the three reports [@keys-handbook-15-6].
- Bad: commercial and online teams can no longer change their own definition; they ask finance.
- Bad: every new dimension that a report needs must be added to the layer first.

## Confirmation {#sec-confirmation}

- Every governed metric has an owner, a test with known transactions and a description in plain words.
- Net sales reconcile with the ledger every month within 0.05% [@keys-handbook-15-6].
- The three reports show the same value for the same week; a check compares them every Monday.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Option 1: Declare the finance report the only source

- Good: authority is clear at once.
- Bad: the finance report is monthly and by posting date; stores and the online team need daily figures by business date.

## Option 2: Align the formulas in each report by hand

- Good: no new tool.
- Bad: each tool keeps its own copy, and copies drift. They did, within a year [@keys-handbook-15-6].

## Option 3: A semantic layer with governed metrics, owned by finance

- Good: one definition in code, tested, used by every tool.
- Bad: the layer becomes a dependency and a queue.

# More Information {#sec-more_information}

**The hardest part is agreement, not code.** Three workshops settled the definitions before this record. The project is planned for four months with two analytics engineers and a finance analyst, of which six weeks to rebuild the three reports, and the layer for early November 2028 [@keys-handbook-15-6] [@keys-assumptions].

**Amendment of 1 March 2029: adding to the layer must be faster than working around it.** The layer went live on 6 November 2028 [@keys-assumptions].

*A test that the definition needed.* In January 2029, the third monthly reconciliation with the general ledger showed a difference of 0.6% for one country. A new deposit return scheme for bottles recorded deposits as sales lines at the till, but finance did not count them as revenue. The metric owner excluded deposit lines from net sales and added a test with a deposit transaction [@keys-handbook-15-4] [@keys-assumptions].

*A formula outside the layer.* Also in January, the online team built a dashboard for a marketplace launch. It needed net sales by seller, a dimension not yet in the layer. An analyst wrote a formula in the dashboard instead, copied from an old report, and the formula included tax. For six weeks the marketplace seemed to sell 21% more than reported elsewhere. The difference surfaced when the commercial director compared the two numbers in a meeting [@keys-handbook-15-6].

| Change | Why |
| :--- | :--- |
| Deposit lines excluded from net sales, with a test | The definition had not foreseen a new kind of till line |
| Seller dimension added to the layer within a week | The missing dimension was the reason for the formula |
| A check scans new dashboards for formulas named like governed metrics and flags them to their owners | A private "net sales" must be visible |
| Dimension requests are a fast path with a two-day target | The analyst copied the formula only to avoid waiting |

: What the amendment changed [@keys-handbook-15-4] [@keys-handbook-15-6] {#tbl-amendment}

The decision stands. A semantic layer prevents divergence only if adding to it is faster than working around it [@keys-handbook-15-6].
