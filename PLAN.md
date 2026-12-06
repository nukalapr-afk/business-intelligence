# business-intelligence — Project Plan

> Status: **greenfield** (empty git repo, no commits). This document is the plan only — no code has been generated yet.

## 1. Concept

A **Claude-driven business analyst** repo. The repo itself holds almost no application logic. Instead it holds the *knowledge and playbooks* that let Claude Code act as a finance/operations analyst on demand, using the MCP integrations already connected to this session:

- **Intuit QuickBooks** — P&L, balance sheet, AR/AP aging, cash flow, sales by customer/product, payroll, company info, industry benchmarking.
- **Gmail** — search threads, draft messages (e.g. collections / vendor follow-ups).
- **Google Drive** — store and share reports.
- **Google Calendar** — schedule reviews, tie reporting to close dates.

The value isn't a custom data pipeline — it's a curated set of repeatable analyses ("playbooks"), report templates, accumulated business context, and an output archive, so that asking *"run the monthly close"* or *"who's overdue and draft the follow-ups"* produces consistent, high-quality results every time.

### Design principle: prompts over plumbing
The MCP tools do the data fetching. The repo's job is to make Claude's analysis **repeatable, contextual, and auditable** — not to re-implement QuickBooks access.

## 2. Stack decision

- **Primary "language" = Claude Code config**: skills (`.claude/skills/`), slash commands (`.claude/commands/`), `CLAUDE.md`, and `.claude/settings.json` permissions.
- **Thin glue = Python** (only where determinism matters — e.g. converting a finished Markdown report to `.xlsx`/`.pdf`, or simple number reconciliation). Kept optional and minimal. Python chosen because any future data work (pandas, openpyxl, DuckDB) is far smoother there than in Node.
- **No web framework, no database** in v1. If an interactive dashboard is ever wanted, that becomes a separate, explicit phase.

## 3. Proposed repository layout

```
business-intelligence/
├── CLAUDE.md                     # repo guidance for Claude (conventions, where things live)
├── README.md                     # human-facing overview + how to use the playbooks
├── PLAN.md                       # this document
├── .gitignore                    # ignore reports/ contents, secrets, Python venv
│
├── .claude/
│   ├── settings.json             # permissions: allow read-only QBO/Gmail; emails draft-only
│   └── commands/                 # slash-command playbooks (the core of the repo)
│       ├── monthly-close.md      # /monthly-close  — full period report
│       ├── ar-aging.md           # /ar-aging       — overdue receivables + draft collection emails
│       ├── ap-aging.md           # /ap-aging       — upcoming payables
│       ├── cash-position.md      # /cash-position  — cash on hand + short forecast
│       ├── sales-analysis.md     # /sales-analysis — by customer & product, trends
│       └── benchmark.md          # /benchmark      — vs. industry
│
├── reference/                    # durable business context (read by playbooks)
│   ├── business-context.md       # entity, fiscal year, who's who, what "normal" looks like
│   ├── kpi-definitions.md        # exact formulas/thresholds so numbers are consistent
│   └── chart-of-accounts.md      # account-grouping notes / mappings analyst should know
│
├── templates/                    # report skeletons playbooks fill in
│   ├── monthly-close.md
│   ├── ar-aging.md
│   └── email-collections.md      # tone/structure for AR follow-up drafts
│
├── reports/                      # generated output, archived by period (git-ignored by default)
│   └── 2026-05/
│       └── monthly-close.md
│
└── glue/                         # optional Python helpers (added only when needed)
    └── (e.g. md_to_xlsx.py)
```

## 4. How a playbook works (data flow)

Example: `/monthly-close`

1. **Gather context** — read `reference/business-context.md` + `kpi-definitions.md`.
2. **Pull data** — call QuickBooks MCP: `profit_loss_generator`, `qbo_accounting_get_balance_sheet`, `cash_flow_generator`, AR/AP aging summaries for the target period.
3. **Analyze** — compute KPIs per `kpi-definitions.md`, compare to prior period, flag variances.
4. **Render** — fill `templates/monthly-close.md`.
5. **Archive** — write to `reports/<YYYY-MM>/monthly-close.md`.
6. **Distribute (optional, gated)** — offer to upload to Drive and/or draft (not send) a summary email.

Each playbook is a Markdown file with explicit steps, the exact MCP tools to call, the KPIs to compute, and the output path — so results are consistent run to run and reviewable in git.

## 5. Guardrails (built into settings + playbooks)

- **Read-only by default** for accounting data; any write/create QuickBooks tool requires explicit confirmation.
- **Emails are drafted, never auto-sent.** `/ar-aging` produces Gmail drafts for review.
- **Reports are archived** under `reports/<period>/` so every run is reproducible and diffable.
- **No secrets in the repo** — auth lives in the MCP layer, not in files.

## 6. Roadmap

**Phase 1 — Foundation** (scaffold, ~first commit)
- `CLAUDE.md`, `README.md`, `.gitignore`, `.claude/settings.json` with sensible permissions.
- `reference/` stubs (you fill in business context & KPI definitions — these drive quality).
- One end-to-end playbook: `/monthly-close` + its template.

**Phase 2 — Core analyst playbooks**
- `/ar-aging` (+ collection email drafts), `/ap-aging`, `/cash-position`, `/sales-analysis`, `/benchmark`.
- Report templates for each.

**Phase 3 — Distribution & glue**
- Drive upload + calendar reminders for close dates.
- Optional Python glue: Markdown → Excel/PDF export for stakeholder-ready files.

**Phase 4 — (Optional) interactivity**
- Only if wanted: a lightweight Streamlit/Dash dashboard reading from archived reports or a small DuckDB cache. Treated as a separate decision, not assumed.

## 7. What I need from you to make this excellent
The playbooks are only as good as the context they read. To move past scaffolding I'll need:
- **Business context**: legal entity, fiscal year start, reporting currency, key customers/vendors, what a "normal" month looks like.
- **KPI definitions**: the exact metrics and thresholds you care about (e.g. gross margin %, DSO, current ratio, runway).
- **Audience**: who reads these reports (you, a board, a lender?) — sets tone and depth.

## 8. Open questions
1. Single company or multiple QuickBooks entities?
2. Reporting cadence — monthly close only, or also weekly cash snapshots?
3. Should reports be committed to git (auditable history) or kept local/git-ignored (privacy)? Default in this plan: git-ignored.
