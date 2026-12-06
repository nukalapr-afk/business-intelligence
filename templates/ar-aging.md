# Accounts Receivable Aging — {{DATE}}

> Entity: {{ENTITY}} · Currency: {{CURRENCY}}

## Summary

| Bucket | Amount | % of AR |
|--------|--------|---------|
| Current (not due) | | |
| 1–30 days | | |
| 31–60 days | | |
| 61–90 days | | |
| 90+ days | | |
| **Total AR** | | 100% |

- DSO: {{...}} days (threshold {{...}})
- AR > 60 days: {{...}}% (threshold {{...}})

## Overdue by customer (worst first)

| Customer | Total overdue | Oldest invoice | Days overdue | Terms | Suggested action |
|----------|---------------|----------------|--------------|-------|------------------|
| | | | | | |

## Collection drafts

For each customer with meaningful overdue balance, a Gmail **draft** was created (never sent) using
`templates/email-collections.md`. Review before sending:

- {{Customer}} — draft: {{subject}} — {{brief note on tone/escalation level}}

---
*Data: QuickBooks (read-only). Emails are drafts only — nothing is sent automatically.*
