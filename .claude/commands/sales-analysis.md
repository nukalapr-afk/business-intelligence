---
description: Sales by customer and product, with trends
argument-hint: "[period]  (e.g. 2026-Q3 or YYYY-MM; default last 3 months)"
---

# /sales-analysis

Break down sales by customer and product and surface trends.

## Prerequisites
- QuickBooks MCP connected.

## Steps
1. **Context** — read `reference/business-context.md` (top customers/products, seasonality).
2. **Resolve period** from `$ARGUMENTS` (default: last 3 completed months).
3. **Pull sales** (read-only): by customer and by product/service for the period and the comparable
   prior period.
4. **Analyze**:
   - Top customers and top products by revenue, with share of total.
   - Growth vs. prior period (MoM / YoY per `kpi-definitions.md`).
   - Concentration risk (is too much revenue in one customer?).
   - Notable movers (up/down) and likely drivers.
5. **Render** — ranked tables + a short narrative of what changed and why; archive to
   `reports/<period>/sales-analysis.md`.
6. Offer a chart export via `glue/` or Drive upload (ask first).

## Guardrails
- Read-only on accounting data.
- Call out data gaps instead of filling them with guesses.
