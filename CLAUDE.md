# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

**Scaffold built; context not yet filled.** The full layout from `PLAN.md` now exists on disk:
`.claude/commands/` (6 playbooks: monthly-close, ar-aging, ap-aging, cash-position, sales-analysis,
benchmark), `.claude/settings.json`, `reference/`, `templates/`, `reports/`, `glue/`. No commits yet.

Before real analysis:
- Fill the `reference/` stubs — `business-context.md`, `kpi-definitions.md`, `chart-of-accounts.md`
  still contain `TODO`s. Report quality is bounded by these.
- Verify the QuickBooks tool names in `.claude/settings.json` against the actual connected MCP tools
  (they're best-guess based on `PLAN.md`).

`PLAN.md` remains the source of truth for design and roadmap.

## What this repo is

A **Claude-driven business analyst**, not a conventional application. The repo holds *knowledge and playbooks* — not data-access code. The MCP integrations connected to the session do all data fetching:

- **Intuit QuickBooks** (`mcp__claude_ai_Intuit_QuickBooks__*`) — P&L, balance sheet, AR/AP aging, cash flow, sales by customer/product, payroll, company info, benchmarking.
- **Gmail** (`mcp__claude_ai_Gmail__*`) — search threads, draft messages (collections, vendor follow-ups).
- **Google Drive** / **Google Calendar** — store/share reports, schedule reviews.

**Core design principle — prompts over plumbing:** MCP tools fetch the data; the repo's job is to make Claude's analysis *repeatable, contextual, and auditable*. Do not re-implement QuickBooks access or build a data pipeline. When tempted to write code, first ask whether a playbook + an MCP call does it.

## How the pieces fit

- **`.claude/commands/*.md`** — slash-command playbooks; the core of the repo. Each is a Markdown file with explicit steps: which MCP tools to call, which KPIs to compute (per `reference/kpi-definitions.md`), and the exact output path. This is what makes runs consistent.
- **`reference/`** — durable business context every playbook reads (`business-context.md`, `kpi-definitions.md`, `chart-of-accounts.md`). Report quality is bounded by these files; keep them accurate.
- **`templates/`** — report skeletons playbooks fill in.
- **`reports/<YYYY-MM>/`** — archived output, one folder per period. Default is git-ignored (privacy); see open question in `PLAN.md` §8.
- **`glue/`** — optional, minimal Python, added only where determinism matters (e.g. Markdown → `.xlsx`/`.pdf`). No web framework or database in v1.

**Playbook data flow** (e.g. `/monthly-close`): read `reference/` context → pull data via QuickBooks MCP → compute KPIs and compare to prior period → fill the matching `templates/` file → archive under `reports/<period>/` → optionally (gated) upload to Drive / draft a summary email.

## Guardrails — enforce these in every playbook

- **Accounting data is read-only by default.** Any write/create QuickBooks tool (`qbo_sales_create_*`, `qbo_*_update_*`, `quickbooks_transaction_import`, etc.) requires explicit user confirmation before calling.
- **Emails are drafted, never auto-sent.** Produce Gmail drafts (`create_draft`) for review; do not send.
- **Every run is archived** under `reports/<period>/` so results are reproducible and diffable.
- **No secrets in the repo** — auth lives in the MCP layer.

## Before doing substantive analysis

The playbooks need real context to be useful. If `reference/business-context.md` or `kpi-definitions.md` is missing or a stub, ask the user for: legal entity & fiscal year, reporting currency, key customers/vendors, the KPIs and thresholds they care about (gross margin %, DSO, current ratio, runway), and the report audience (self / board / lender). See `PLAN.md` §7–8.
