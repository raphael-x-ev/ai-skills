---
name: Log Work
description: Keep a daily work log. Appends what was done today — changes, decisions, and how to verify them — to a dated markdown file so each day's progress is reviewable and reproducible.
---

# Log Work

Maintain a running, dated record of work completed. The goal is a log that a
teammate (or future you) can read to understand what was done on a given day,
why, and how to verify it — without re-reading the whole diff.

## When to use

- When the user asks to "log work", "log today", "write up what we did today",
  or "note this down".
- At the end of a work session, before a handoff or PR, or when pausing a
  multi-step task.
- Do **not** use it for trivial one-line changes unless asked.

## Model: one file per day, newest entry on top

- One file per day: `work-log/YYYY-MM-DD.md` at the repo root.
- Within a day, **append** a new `## HH:MM — <title>` section as work happens.
  Never overwrite or reorder earlier entries.
- Use ISO dates (`YYYY-MM-DD`) and 24-hour times (`HH:MM`), in local time.

```text
work-log/
├── 2026-12-12.md
└── 2026-12-11.md
```

If the user prefers another location (e.g. `docs/work-log/`), use it and stay
consistent.

## Workflow

1. **Gather facts from the session and repo** — do not invent details.
   - `git status --short` — changed and untracked files.
   - `git diff --stat` and `git diff` — what changed.
   - `git log --oneline -10` — recent commits.
   - Commands run, errors hit, and the fix that worked.
2. **Resolve today's file** — `work-log/$(date +%F).md`. Create it if missing,
   with a `# Work log — YYYY-MM-DD` heading.
3. **Append a new entry** using `references/entry-template.md`. Prepend the
   section so the day's newest work sits at the top.
4. **Verify accuracy** — re-check each claim against the diff; delete
   speculation and anything you did not observe.
5. **Report back** with the file path and a one-line summary.

## Rules

- Date and time every entry; never backdate work you didn't do.
- Group by outcome, not by command. "Added auth middleware" beats "ran 12 edits".
- Include at least one **how to verify** step (test, build, command, or manual
  check) per meaningful change.
- Note unfinished work and next steps under **Follow-ups**.
- Keep secrets, tokens, and personal data out of the log.
- Keep it short: a good entry is 10–30 lines.
