# KPI Definitions

> The single source of truth for how each metric is computed, so numbers are consistent run to run.
> Formulas are standard; **confirm the `TODO` thresholds** against what this business cares about.

## Profitability

| KPI | Formula | Threshold (fill in) |
|-----|---------|---------------------|
| Gross margin % | (Revenue − COGS) / Revenue × 100 | warn < `TODO`% |
| Operating margin % | Operating income / Revenue × 100 | warn < `TODO`% |
| Net margin % | Net income / Revenue × 100 | warn < `TODO`% |

## Liquidity

| KPI | Formula | Threshold |
|-----|---------|-----------|
| Current ratio | Current assets / Current liabilities | healthy ≥ `TODO` (often ≥ 1.5) |
| Quick ratio | (Current assets − Inventory) / Current liabilities | healthy ≥ `TODO` (often ≥ 1.0) |
| Cash runway (months) | Cash on hand / avg monthly net cash burn | warn < `TODO` months |

## Receivables / Payables

| KPI | Formula | Threshold |
|-----|---------|-----------|
| DSO (days sales outstanding) | (Accounts receivable / Revenue) × days in period | warn > `TODO` days |
| DPO (days payable outstanding) | (Accounts payable / COGS) × days in period | — |
| AR > 60 days (% of AR) | AR aged > 60d / total AR × 100 | warn > `TODO`% |

## Growth / trend

| KPI | Formula |
|-----|---------|
| MoM revenue growth % | (This period revenue − prior) / prior × 100 |
| YoY revenue growth % | (This period − same period last year) / same period last year × 100 |

## Conventions

- **Period** = the calendar month unless a playbook says otherwise.
- **Days in period** = actual days in the month (28–31).
- Compare every headline number to the **prior period** and flag variance > `TODO`% (default 10%).
- Round currency to whole units; percentages to 1 decimal.
- If a figure can't be computed (missing data), say so explicitly — never estimate silently.
