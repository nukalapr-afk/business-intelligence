---
description: Cash on hand plus a short forward forecast
argument-hint: "[weeks]  (forecast horizon, default 8)"
---

# /cash-position

Give a clear picture of cash now and over the next few weeks.

## Prerequisites
- QuickBooks MCP connected.

## Steps
1. **Context** — read `reference/chart-of-accounts.md` (which accounts count as cash) and
   `reference/kpi-definitions.md` (runway).
2. **Cash now** (read-only) — sum balances of the cash/bank accounts.
3. **Inflows** — expected AR collections over the horizon (from AR aging + terms).
4. **Outflows** — upcoming AP due + known recurring expenses (from `business-context.md`).
5. **Forecast** — a week-by-week running cash balance for `$ARGUMENTS` weeks (default 8). Flag any week
   the balance drops below a floor the user set (or 0 if none).
6. **Runway** — cash on hand / avg monthly net burn.
7. **Render** — summary + weekly table; archive to `reports/<YYYY-MM>/cash-position.md`.

## Guardrails
- Forecast is an estimate from available data — label assumptions explicitly.
- Read-only; never move money.
