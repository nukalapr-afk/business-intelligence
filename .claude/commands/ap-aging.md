---
description: Upcoming and overdue payables, prioritized by due date
---

# /ap-aging

Show what the business owes and when, so nothing important is missed.

## Prerequisites
- QuickBooks MCP connected (read AP).

## Steps
1. **Context** — read `reference/business-context.md` (vendor terms, key vendors).
2. **Pull AP aging** (read-only): current / 1–30 / 31–60 / 61–90 / 90+ by vendor, with due dates.
3. **Prioritize** — soonest due and already-overdue first; note any that risk late fees or service loss.
4. **Compute** DPO (per `reference/kpi-definitions.md`).
5. **Render** — a table of upcoming payables (vendor, amount, due date, days until/overdue, priority)
   plus a short summary; archive to `reports/<YYYY-MM>/ap-aging.md`.
6. Offer to upload to Drive or add calendar reminders for key due dates (ask first).

## Guardrails
- **Never pay, schedule, or move money.** This is a read-and-report playbook only.
- Read-only on accounting data.
