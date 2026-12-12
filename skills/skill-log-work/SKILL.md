---
name: Log Work
description: Keep a daily work log in the work-log repo. Drafts the entry in chat for approval first, then creates or updates today's dated file with frontmatter, refreshes the index, and commits. Entries are private unless tagged public.
---

# Log Work

Maintain a running, dated record of work completed. The goal is a log a
teammate (or future you) can read to understand what was done on a given day,
why, and how to verify it — and that the portfolio blog can render when an
entry is marked public.

## Storage

Logs live in the **separate private repo** `raphael-x-ev/work-log`, checked out at
`~/projects/work-log` (or wherever it is cloned). The skill itself lives in
`raphael-x-ev/ai-skills` — do **not** write logs into the skill repo.

If `~/projects/work-log` does not exist, ask the user for the clone path before
writing. Never create a new log repo without being asked.

## Model: one file per day, newest entry on top

- One file per day: `YYYY-MM-DD.md` at the repo root.
- Within a day, **append** a new `## HH:MM — <title>` section as work happens.
  Never overwrite or reorder earlier entries.
- Use ISO dates (`YYYY-MM-DD`) and 24-hour times (`HH:MM`), in local time.
- Keep `index.md` in sync (newest day first).

```text
work-log/
├── README.md
├── index.md
├── 2026-12-12.md
└── 2026-12-11.md
```

## Workflow

1. **Gather facts from the session and repo** — do not invent details.
   - `git status --short` — changed and untracked files.
   - `git diff --stat` and `git diff` — what changed.
   - `git log --oneline -10` — recent commits.
   - Commands run, errors hit, and the fix that worked.
2. **Draft the entry in the chat first — do not write files yet.** Produce the
   exact markdown you intend to append: the frontmatter (if the day file is
   new), the `## HH:MM — <title>` heading, and the Summary / Changes /
   Decisions / Verification / Follow-ups sections. Also show the proposed
   `index.md` line.
3. **Wait for approval.** Stop and ask the user to confirm or request edits.
   Only continue when they approve. If they ask for changes, revise the draft
   and show it again — still without writing.
4. **After approval, resolve today's file** — `<work-log>/$(date +%F).md`.
   Create it if missing, starting with this frontmatter (`public: false` unless
   the user says to publish):

   ```yaml
   ---
   date: YYYY-MM-DD
   title: <headline for the day>
   tags: [tag1, tag2]
   public: false
   ---

   # Work log — YYYY-MM-DD
   ```

5. **Append the approved entry** using `references/entry-template.md`. Prepend
   the section so the day's newest work sits at the top.
6. **Refresh `index.md`** — add or update the day's line, newest first:

   ```markdown
   - 2026-12-12 — <title> `private`
   ```

   Mark `public` or `private` from the file's `public` field.
7. **Verify accuracy** — re-check each claim against the diff; delete
   speculation and anything you did not observe.
8. **Commit and push** the work-log repo: `git add -A && git commit -m
   "log: YYYY-MM-DD <title>" && git push`. Do this only after the entry is
   approved and verified.
9. **Report back** with the file path and a one-line summary.

## Rules

- **Draft first, write second.** Always show the entry in chat and get explicit
  approval before touching the work-log repo. Never write or commit unprompted.
- Date and time every entry; never backdate work you didn't do.
- Group by outcome, not by command. "Added auth middleware" beats "ran 12 edits".
- Include at least one **how to verify** step (test, build, command, or manual
  check) per meaningful change.
- Note unfinished work and next steps under **Follow-ups**.
- Keep secrets, tokens, private client names, and unfixed security issues out of
  the log — it may become public.
- Default `public: false`. Only set `public: true` when the user asks to publish.
- Keep the log itself short: a good entry is 10–30 lines.
