# Linden Renewable Energy — PO & Budget Health Dashboard

A **single, self-contained HTML dashboard** for in-depth analysis of the subcontractor
purchase-order (PO) tracker. It analyses PO health, budget health, invoiced-to-date by
discipline, and RAG status — entirely in the browser, with **no internet, server, install,
or external libraries** required.

The **actual project data is baked in** (extracted from `Book4.xlsx` → `Sheet3`), so the
dashboard shows real numbers the moment you open it.

## Use it

1. Open **`index.html`** in any modern browser (double-click — works straight from disk).
2. It loads the **actual Linden RE data** (badged `LINDEN RE · ACTUAL · 20 packages`).
3. **🖨 Export / Print** produces a clean, print-/PDF-ready report for presenting.
4. To analyse an updated extract, use **📂 Load CSV** / drag-drop / **📋 Paste CSV**
   (use the cleaned CSV layout in `data/linden_book4_clean.csv`).

## Headline numbers (current data)

| Metric | Value |
|---|---|
| Total New SOV Budget | **$507.9M** |
| Total Committed | **$408.7M** (80.5% of budget) |
| Invoiced to Date | **$322.7M** (79.0% of committed) |
| PO Headroom | **$86.0M** (21.0% remaining) |
| Budget Variance | **$96.6M** (19.0% vs budget) |

## What it shows

**KPI cards** — budget, committed, invoiced, PO headroom, budget variance, packages at risk.

**Visualisations**
- **PO Headroom % by Package** — `(Committed − Invoiced) ÷ Committed`, RAG-coloured *(requested)*
- **Invoiced to Date by Discipline** — Construction / Engineering / Construction Management / Mechanical Equipment (+ Other) *(requested)*
- **Budget Health — New SOV Budget vs Current Committed** — per package, committed bar shaded by RAG *(requested)*
- Budget & PO Headroom RAG distributions, Budget-Variance % tornado, Budget·Committed·Invoiced overview,
  PO Headroom ($), Cumulative Billed-to-Date line (project + by discipline), Monthly Billing Movement, and a
  **sortable RAG table** (with Adjusted Approved Budget) flagging `CRIT` where a package is overspent on both budget *and* PO.

## Calculations & RAG logic

| Metric | Formula |
|---|---|
| Budget Variance | `New SOV Budget − Current Committed` |
| Budget Variance % | `Budget Variance ÷ New SOV Budget` |
| PO Headroom | `Current Committed − Invoiced To Date` |
| PO Headroom % | `PO Headroom ÷ Current Committed` |

RAG bands match the **traffic-light legend embedded in the workbook**:

- **PO Headroom** — 🟢 Green > 10% remaining · 🟡 Amber 5–10% · 🔴 Red < 5% (incl. over-invoiced).
- **Budget** — 🔴 Red if committed > budget; 🟡 Amber if variance % below the amber threshold; 🟢 else Green.
- **Critical** — both overspent (committed > budget **and** invoiced > committed).

All thresholds are adjustable live in the toolbar (defaults: budget 5%, PO red 5%, PO amber 10%).

## The SOV hierarchy (important)

The source is a **hierarchical Schedule of Values with roll-up rows**:

- `PROJECT COST` ($505.4M) is the **grand total** and equals
  **Construction Management + Engineering + Construction + Mechanical Equipment** — the four disciplines.
- `CONSTRUCTION` ($378.2M) and `MECHANICALEQUIPMENT` ($85.8M) are **parent roll-ups** of their sub-packages.

These parents and the grand total are **excluded from package-level charts to prevent double-counting**.
The 20 leaf packages reconcile to their parents **to the dollar** (verified), and each leaf's **discipline is
taken from its position in this hierarchy** — not keyword guessing. Leaf SOV total ($507.9M) = PROJECT COST +
ALLOWANCES ($2.5M, tracked outside the rollup).

## Data handling

- Header row, snapshot dates (read from row 2), and columns are auto-detected; the snapshot series is ordered
  chronologically (Dec-25 → Apr-26).
- Trailing/double spaces, blank/duplicate headers, and pandas `.1` / `Unnamed:` artifacts are cleaned.
- Currency (`$1,234,567`), parenthesised negatives (`(2,500)`), and percentages (`12.5%`) all parse correctly.
- Total / `PROJECT COST` / parent roll-up rows are skipped automatically on import.
- Derived columns are **recomputed** from the base values for consistency.

## Files

- **`index.html`** — the entire app (vanilla JS, custom CSV parser, hand-rolled SVG charts, zero dependencies).
  The actual data is baked into `LINDEN_ACTUAL_RAW`; pure logic is exposed on `window.__M37__` for headless testing.
- **`Linden_PO_Budget_Health_Analysis.ipynb`** — a **Python + Plotly** notebook that re-implements the same
  analysis, ready to run on **Google Colab**. The data is embedded so *Run all* works with no upload; an optional
  `load_from_book4()` cell re-parses a fresh `Book4.xlsx` (header on row 3, snapshot dates on row 2, roll-up
  exclusion, hierarchy-based disciplines). It renders all charts inline and exports a standalone
  `linden_dashboard.html` + cleaned CSV. (Highcharter is R-only; Plotly is its Python equivalent.)
- **`data/linden_book4_clean.csv`** — the cleaned, leaf-level dataset with explicit Discipline column and dated snapshots.

### Run the notebook on Colab
Upload `Linden_PO_Budget_Health_Analysis.ipynb` to [colab.research.google.com](https://colab.research.google.com)
(File → Upload notebook), then **Runtime → Run all**.
