# Linden Renewable Energy — PO & Budget Health Dashboard

A **single, self-contained HTML dashboard** for in-depth analysis of the
subcontractor purchase-order (PO) tracker (`Book3.csv`). It analyses PO health,
budget health, invoiced-to-date by discipline, and RAG status — entirely in the
browser, with **no internet, server, install, or external libraries** required.

## Use it

1. Open **`index.html`** in any modern browser (double-click it — works from disk).
2. It loads with **demo data** (clearly badged `DEMO DATA`) so every chart renders immediately.
3. Click **📂 Load your Book3.csv** (or drag-and-drop the file, or **📋 Paste CSV**) to switch to your real data.
4. **🖨 Export / Print** produces a clean, print-/PDF-ready report for presenting.
5. **⬇ Cleaned CSV** exports the normalised, calculated dataset.

> Because the original file lives on a local Windows machine, the dashboard
> reads your CSV **in the browser** rather than bundling it — your data never leaves your computer.

## What it shows

**KPI cards** — total SOV budget, committed, invoiced, PO headroom, budget variance, packages at risk.

**Visualisations**
- **PO Headroom % by Package** — `(Committed − Invoiced) ÷ Committed`, RAG-coloured *(requested)*
- **Invoiced to Date by Discipline** — Construction / Engineering / Construction Management / Mechanical Equipment (+ Other) *(requested)*
- **Budget Health — New SOV Budget vs Current Committed** — per package, committed bar shaded by RAG *(requested)*
- **Budget & PO Headroom RAG distributions** *(added)*
- **Budget Variance % tornado** *(added)*
- **Budget vs Committed vs Invoiced** overview *(added)*
- **PO Headroom ($) by package** *(added)*
- **Cumulative Billed to Date** line (project + by discipline) *(added)*
- **Monthly Billing Movement** from the Delta columns *(added)*
- **Detailed sortable RAG table** with totals and `CRIT` flags for packages overspent on both budget *and* PO *(added)*

## Calculations & RAG logic

| Metric | Formula |
|---|---|
| Budget Variance | `New SOV Budget − Current Committed` |
| Budget Variance % | `Budget Variance ÷ New SOV Budget` |
| PO Headroom | `Current Committed − Invoiced To Date` |
| PO Headroom % | `PO Headroom ÷ Current Committed` |

- **Budget RAG** — Red if committed > budget; Amber if variance % below the amber threshold; else Green.
- **PO Headroom RAG** — Red if invoiced > committed; Amber if headroom % below the amber threshold; else Green.
- **Critical (`X`)** — both overspent: committed > budget **and** invoiced > committed.
- Amber thresholds are adjustable live in the toolbar (defaults: budget 5%, headroom 15%).

## Data handling (Book3.csv quirks, handled automatically)

- Trailing/double spaces (`Current Committed `, `Total Billed  to Date`) and pandas `.1` / `Unnamed: N` artifacts are cleaned.
- Columns are matched by **fuzzy normalised name**, so minor header drift is tolerated.
- Currency (`$1,234,567`), parenthesised negatives (`(2,500)`), and percentages (`12.5%`) all parse correctly.
- Totals/grand-total rows are skipped; the `Delta` and `Total Billed to Date` series are detected dynamically and their month labels inferred.
- Derived columns are **recomputed** from the base values for consistency (file values are not trusted blindly).

**Discipline mapping** is keyword-based (in order): *Construction Management* → *Engineering* →
*Mechanical Equipment* → *Construction* → *Other*. The rules are in `classifyDiscipline()` in `index.html`
if you want to retune them.

## Implementation

`index.html` is the whole app: vanilla JS with a custom RFC-4180 CSV parser and hand-rolled
SVG charts (zero dependencies). Pure logic is exposed on `window.__M37__` for headless testing.
