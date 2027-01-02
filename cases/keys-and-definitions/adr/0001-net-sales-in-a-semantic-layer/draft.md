# Net Sales Defined Once, in a Semantic Layer Owned by Finance

2028-07-14
<a id="sec-context"></a>

# Context and Problem Statement

The executive committee sees net sales in three reports: the finance report, the commercial dashboard and the online performance report. For the same period, they differ by up to 2.7% [1]. A review found four definitions. They differ on tax, on returns, on gift card sales and on the date used, sale date or posting date. Each team believes its own definition is the official one, and meetings begin with ten minutes of reconciling numbers [1].

The sales star gives every report the same lines. It does not give them the same arithmetic. **Where does the definition of net sales live, and who may change it?**

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

- One number for one name, in every tool.
- Daily and online detail, which the finance report lacks.
- A definition that cannot drift: an earlier alignment of formulas by hand drifted within a year [1].
- An owner who can say no.
- Reconciliation with the general ledger every month.

<a id="sec-considered_options"></a>

# Considered Options

<a id="tbl-options"></a>**Table 1.** Options [1]

| Option | Advantage | Reason for the decision |
| :--- | :--- | :--- |
| Declare the finance report the only source | Quick, clear authority | Rejected: other teams need daily and online detail that finance lacks |
| Align the formulas in each report by hand | No new tools | Rejected: tried once before; drifted within a year |
| A semantic layer with governed metrics, owned by finance | One definition, many tools | Chosen |

<a id="sec-decision_outcome"></a>

# Decision Outcome

**Chosen option: a semantic layer with governed metrics, owned by finance.** Finance owns the definition: **net sales are after discounts, before returns, excluding tax and gift card sales, by business date.** Returns are a separate metric, and "net sales after returns" a third [1]. The three are defined in code in the semantic layer, with tests and a monthly reconciliation with the ledger. The three reports are rebuilt on the layer [1].

<a id="fig-layer"></a>

![The sales star feeds the semantic layer, where finance owns the definitions of net sales, returns and net sales after returns. The finance report, the commercial dashboard, the online report and an assistant for managers read the metrics from the layer. A monthly reconciliation compares net sales with the general ledger.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: One definition, many tools

Naming three metrics instead of one metric with switches is deliberate. A switch hides a choice in a setting; a name shows it in every chart title.

<a id="sec-consequences"></a>

## Consequences

- Good: one number for one name. The executive committee sees the same net sales in every report.
- Good: an assistant for managers reads the same metrics through the layer's metric interface [1].
- Good: the layer's result cache should reduce warehouse cost for the three reports [1].
- Bad: commercial and online teams can no longer change their own definition; they ask finance.
- Bad: every new dimension that a report needs must be added to the layer first.

<a id="sec-confirmation"></a>

## Confirmation

- Every governed metric has an owner, a test with known transactions and a description in plain words.
- Net sales reconcile with the ledger every month within 0.05% [1].
- The three reports show the same value for the same week; a check compares them every Monday.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Option 1: Declare the finance report the only source

- Good: authority is clear at once.
- Bad: the finance report is monthly and by posting date; stores and the online team need daily figures by business date.

## Option 2: Align the formulas in each report by hand

- Good: no new tool.
- Bad: each tool keeps its own copy, and copies drift. They did, within a year [1].

## Option 3: A semantic layer with governed metrics, owned by finance

- Good: one definition in code, tested, used by every tool.
- Bad: the layer becomes a dependency and a queue.

<a id="sec-more_information"></a>

# More Information

**The hardest part is agreement, not code.** Three workshops settled the definitions before this record. The project is planned for four months with two analytics engineers and a finance analyst, of which six weeks to rebuild the three reports, and the layer for early November 2028 [1] [2].

**Amendment of 1 March 2029: adding to the layer must be faster than working around it.** The layer went live on 6 November 2028 [2].

*A test that the definition needed.* In January 2029, the third monthly reconciliation with the general ledger showed a difference of 0.6% for one country. A new deposit return scheme for bottles recorded deposits as sales lines at the till, but finance did not count them as revenue. The metric owner excluded deposit lines from net sales and added a test with a deposit transaction [3] [2].

*A formula outside the layer.* Also in January, the online team built a dashboard for a marketplace launch. It needed net sales by seller, a dimension not yet in the layer. An analyst wrote a formula in the dashboard instead, copied from an old report, and the formula included tax. For six weeks the marketplace seemed to sell 21% more than reported elsewhere. The difference surfaced when the commercial director compared the two numbers in a meeting [1].

<a id="tbl-amendment"></a>**Table 2.** What the amendment changed [3] [1]

| Change | Why |
| :--- | :--- |
| Deposit lines excluded from net sales, with a test | The definition had not foreseen a new kind of till line |
| Seller dimension added to the layer within a week | The missing dimension was the reason for the formula |
| A check scans new dashboards for formulas named like governed metrics and flags them to their owners | A private "net sales" must be visible |
| Dimension requests are a fast path with a two-day target | The analyst copied the formula only to avoid waiting |

The decision stands. A semantic layer prevents divergence only if adding to it is faster than working around it [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 15.6: Worked Example — Metrics that Agree*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch15-serving-data.qmd
2. DocForge data engineering examples (2026). *Bananas with the targets of a garden hose: illustrative assumptions (cases/keys-and-definitions/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Engineering Handbook, Section 15.4: Semantic Layers and Metrics in Code*. https://github.com/cesarcastrocuba/handbook-data-engineering/blob/main/manuscript/chapters/ch15-serving-data.qmd
