# business-intelligence

A **Claude-driven business analyst**. This repo holds *knowledge and playbooks*, not a data
pipeline. The connected MCP integrations (QuickBooks, Gmail, Google Drive/Calendar) fetch the
data; the repo makes Claude's analysis **repeatable, contextual, and auditable**.

> Design principle: **prompts over plumbing.** When tempted to write code, first ask whether a
> playbook + an MCP call does it. See `PLAN.md` for the full design and `CLAUDE.md` for conventions.

## Layout

| Path | What it is |
|------|------------|
| `.claude/commands/` | Slash-command playbooks — the core of the repo (`/monthly-close`, `/ar-aging`, …) |
| `.claude/settings.json` | Permissions: read-only accounting, emails draft-only |
| `reference/` | Durable business context every playbook reads (quality depends on these) |
| `templates/` | Report skeletons playbooks fill in |
| `reports/<YYYY-MM>/` | Archived output, one folder per period (git-ignored by default) |
| `glue/` | Optional, minimal Python (added only where determinism matters) |

## How to use

1. **Fill the context first.** Open `reference/business-context.md` and `reference/kpi-definitions.md`
   and replace the `TODO`s. Report quality is bounded by these files.
2. **Connect the integrations** this session needs (see "Prerequisites" below).
3. **Run a playbook** by its slash command in a chat in this repo, e.g. `/monthly-close 2026-11`.
4. Claude pulls data, computes KPIs, fills the matching template, and archives under `reports/`.
   Distribution (Drive upload, email drafts) is always offered, never automatic.

## Available playbooks

| Command | Does |
|---------|------|
| `/monthly-close [YYYY-MM]` | Full period report: P&L, balance sheet, cash flow, KPIs vs. prior period |
| `/ar-aging` | Overdue receivables + **draft** (never send) collection emails |
| `/ap-aging` | Upcoming payables, prioritized by due date |
| `/cash-position` | Cash on hand + short forecast |
| `/sales-analysis [period]` | Sales by customer & product, with trends |
| `/benchmark` | Key ratios vs. industry |

## Guardrails (enforced by `.claude/settings.json` + every playbook)

- **Accounting data is read-only by default.** Any write/create QuickBooks tool needs explicit confirmation.
- **Emails are drafted, never auto-sent.**
- **Every run is archived** under `reports/<period>/` so results are reproducible and diffable.
- **No secrets in the repo** — auth lives in the MCP layer.

## Prerequisites (MCP integrations)

- **Intuit QuickBooks** — financial data (read-only use here).
- **Gmail** — draft collection / vendor follow-ups.
- **Google Drive / Calendar** — optional: store reports, schedule reviews.

> Not all of these may be connected in a given session. A playbook will say what it needs and stop
> if a required integration is missing, rather than guessing.
