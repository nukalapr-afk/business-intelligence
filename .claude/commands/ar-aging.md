---
description: Overdue receivables report + draft (never send) collection emails
---

# /ar-aging

Report overdue receivables and draft collection follow-ups for review.

## Prerequisites
- QuickBooks MCP connected (read AR). Gmail MCP connected if drafting emails.
- `reference/business-context.md` (payment terms) and `templates/email-collections.md`.

## Steps
1. **Context** — read `reference/business-context.md` (terms, top customers) and
   `reference/kpi-definitions.md` (DSO / AR>60 thresholds).
2. **Pull AR aging** (read-only) from QuickBooks: current / 1–30 / 31–60 / 61–90 / 90+ buckets, by customer.
3. **Compute** DSO and AR>60% ; flag against thresholds.
4. **Rank** customers by overdue amount and age (worst first).
5. **Render** — fill `templates/ar-aging.md`; archive to `reports/<YYYY-MM>/ar-aging.md`.
6. **Draft emails** — for each customer with a meaningful overdue balance, create a Gmail **draft**
   (`create_draft`) using `templates/email-collections.md`, with tone matched to days overdue.
   List each draft in the report. **Do not send.**
7. Offer to upload the report to Drive (ask first).

## Guardrails
- **Emails are drafts only** — never `send_message`/`reply`. The user reviews and sends.
- No late-fee/interest language unless `business-context.md` states the policy.
- Read-only on accounting data.
