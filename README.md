# Trade Reconciliation & Risk Reporting Pipeline
**Data Analyst Portfolio Project | JPMorgan Chase-Aligned | SQL • Python • Tableau**

## Overview
Reconciles trade lifecycle and position data across two upstream systems, detects and classifies breaks, and feeds daily P&L / risk reporting — mirroring trade reconciliation and regulatory reporting work at JPMorgan Chase.

## Business Problem
Daily reporting cannot be signed off until trade/position breaks are explained. Breaks come from mapping discrepancies, timing differences, and transformation errors — each needs a different owner and fix. Manual spreadsheet reconciliation is slow and hides repeat causes.

## Tools
SQL (Snowflake / AWS Redshift dialect, CTEs, full outer joins), Python (pandas) for reconciliation automation, Alteryx-style workflow documented in Python, Tableau dashboard (spec), Excel validation extracts.

## How It Works
1. Load `data/trades_system_a.csv` & `data/positions_system_b.csv` (synthetic)
2. SQL/Python full-join on trade_id → classify: MATCH / MAPPING_BREAK / TIMING_BREAK / AMOUNT_BREAK / MISSING_IN_B
3. Age breaks, assign severity, export exception report for stakeholder review before reporting deadline
4. Tableau scorecard: break rate, P&L movement, exposure by desk

## KPI Definitions
| KPI | Definition |
|---|---|
| Break Rate % | breaks / total trades |
| Unresolved Breaks > T+1 | breaks open past 1 business day |
| Net P&L Movement | sum(pnl) daily, vs prior day |
| Exposure at Risk | sum(abs(amount)) for unresolved breaks |

See `docs/kpi_definitions.md` for full definitions and regulatory extract checks.

## SQL & Python Highlights
- `sql/01_reconcile_trades.sql` — full outer join + break classification CASE logic
- `sql/02_break_aging.sql` — aging buckets & escalation flags
- `sql/03_pnl_risk_summary.sql` — daily P&L / exposure roll-up
- `python/reconcile.py` — pandas equivalent, writes `outputs/break_report.csv`
- `python/break_analysis.py` — Pareto of break causes, trend by desk

## Tableau Dashboard Spec
`tableau/dashboard_spec.md`: Page 1 Daily Sign-Off (KPI cards, break trend), Page 2 Break Explorer (filter desk/cause/severity, drill to trade), Page 3 P&L & Risk (waterfall, exposure heatmap).

## Results / Insights (synthetic, illustrative)
Mapping breaks cluster in one instrument mapping table — a single fix removes the largest break category. Timing breaks spike on month-end volume days, suggesting a cut-off process issue, not a data error. Separating the two prevents wasted investigation.

## How to Run
```bash
pip install -r requirements.txt
python python/reconcile.py
python python/break_analysis.py
# SQL: load CSVs as trades_a / positions_b, run sql/ in order
```

## Skills Demonstrated
SQL • Python • Alteryx-style workflows • Trade reconciliation • Regulatory reporting validation • Tableau • Snowflake & AWS Redshift • Root cause / exception analysis • Financial reporting & risk data • Stakeholder documentation

---
*Author: Sreya Peddu — Senior Data Analyst | linkedin.com/in/sreyapeddu. All trades/positions are synthetic.*
