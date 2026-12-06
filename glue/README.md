# glue/

Optional, minimal Python helpers — added **only where determinism matters** (e.g. converting a
finished Markdown report to `.xlsx`/`.pdf`, or simple number reconciliation).

Rules:
- No web framework, no database (v1). See `PLAN.md` §2.
- A helper earns its place only when a playbook + MCP call genuinely can't do the job.
- Keep a `.venv/` here (git-ignored); pin deps in a `requirements.txt` if you add any.

Nothing here yet — that's intentional.
