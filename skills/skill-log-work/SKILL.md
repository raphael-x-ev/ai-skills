---
name: Log Work
description: Log the work done in this session — what changed, why, and how to verify it — to a dated markdown file so progress is reviewable and reproducible.
---

# Log Work

Capture a concise, structured record of the work completed in the current
session. The goal is a log a teammate (or future you) can read to understand
what changed, why it changed, and how to verify it — without re-reading the
whole diff.

## When to use

- At the end of a task or session, or when the user asks to "log work",
  "write up what we did", or "note this down".
- Before handing off, opening a PR, or pausing a multi-step task.
- Do **not** use it for trivial one-line changes unless asked.

## Workflow

1. **Gather facts.** Use the session and the repo — do not invent details.
   - `git status --short` — changed and untracked files.
   - `git diff --stat` and `git diff` — what changed.
   - Recent commits since the log's start point (`git log --oneline -10`).
   - Any commands run, errors hit, and the fix that worked.
2. **Confirm the destination** if the user did not specify one. Default to
   `work-log/<YYYY-MM-DD>.md` at the repo root, appending to today's file if it
   already exists. Never overwrite existing log entries — prepend a new section.
3. **Write the entry** using the template in `references/entry-template.md`.
4. **Verify the log is accurate.** Re-check every claim against the diff.
   Remove speculation and anything you did not actually observe.
5. **Report back** with the file path and a one-line summary.

## Rules

- Attribute work to the session date; use ISO `YYYY-MM-DD`.
- Group by outcome, not by command. "Added auth middleware" beats "ran 12 edits".
- Always include at least one **how to verify** step (test, build, command, or
  manual check) per meaningful change.
- Note unfinished work and next steps explicitly under **Follow-ups**.
- Keep secrets, tokens, and personal data out of the log.
- Keep it short: a good entry is 10–30 lines, not a novel.

## Output format

See `references/entry-template.md`. Each entry has:

- **Date / session** header
- **Summary** — one or two sentences
- **Changes** — bullet list, file-scoped when useful
- **Decisions** — notable tradeoffs or choices (omit if none)
- **Verification** — exact commands or steps
- **Follow-ups** — open items (omit if none)
