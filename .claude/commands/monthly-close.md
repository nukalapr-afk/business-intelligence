---
description: Full monthly close report — P&L, balance sheet, cash flow, KPIs vs. prior period
argument-hint: "[YYYY-MM]  (defaults to last completed month)"
---

# /monthly-close

Produce the monthly close report for the period in `$ARGUMENTS` (default: last completed month).

## Prerequisites
- QuickBooks MCP connected. If not, stop and tell the user which integration is missing.
- `reference/business-context.md` and `reference/kpi-definitions.md` filled (no leftover `TODO`s on the
  entity, currency, or thresholds). If stubbed, warn the user the report will be generic.

## Steps
1. **Context** — read `reference/business-context.md` and `reference/kpi-definitions.md`.
2. **Resolve period** — parse `$ARGUMENTS` as `YYYY-MM`; else use the last completed month. Compute the
   prior period for comparison.
3. **Pull data** (read-only) for the period and prior period:
   - `profit_loss_generator` — revenue, COGS, opex, net income
   - `qbo_accounting_get_balance_sheet` — current assets/liabilities, cash, AR, AP
   - `cash_flow_generator` — cash movement
   - AR/AP aging summaries
4. **Compute KPIs** exactly per `reference/kpi-definitions.md`. Compare each to the prior period; flag
   variance beyond the threshold.
5. **Render** — fill `templates/monthly-close.md`. Every flagged variance gets a one-line explanation.
6. **Archive** — write to `reports/<YYYY-MM>/monthly-close.md`. Create the folder if needed.
7. **Distribute (optional, ask first)** — offer to (a) upload to Google Drive, (b) draft (not send) a
   summary email. Do neither without a yes.

## Guardrails
- Read-only: do not call any QuickBooks write/create tool.
- If a figure can't be computed, state it — never estimate silently.
- The report is analysis, not financial advice.
