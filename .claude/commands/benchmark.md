---
description: Key financial ratios vs. industry norms
---

# /benchmark

Compare the business's key ratios to industry benchmarks.

## Prerequisites
- QuickBooks MCP connected. Industry code set in `reference/business-context.md`.

## Steps
1. **Context** — read `reference/business-context.md` (industry/NAICS) and `reference/chart-of-accounts.md`
   (any adjustments before comparison).
2. **Compute the business's ratios** (latest completed period) per `reference/kpi-definitions.md`:
   gross/operating/net margin, current & quick ratio, DSO, DPO.
3. **Get industry norms** — via the QuickBooks benchmarking tool if available; otherwise state that
   benchmarks are unavailable and stop rather than inventing figures.
4. **Compare** — for each ratio: business value, industry norm, gap, and a one-line read.
5. **Render** — a comparison table + short narrative (strengths, gaps, where to look); archive to
   `reports/<YYYY-MM>/benchmark.md`.

## Guardrails
- **Never fabricate industry figures.** If no benchmark source is available, say so.
- Read-only. Analysis, not investment or financial advice.
