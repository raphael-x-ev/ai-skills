---
name: Ship and Log
description: Run push-pr-sync and skill-log-work together in the right order — push and open the PR first, then draft and write the work log using the branch, commit and PR facts. Use when the user asks to push changes and log the work in one go, or invokes @skill-log-work with @push-pr-sync.
---

# Ship and Log

Combines two skills into one flow:

1. **@push-pr-sync** — stage, commit, push, open a PR (and sync to `ai-skills` if skills changed).
2. **@skill-log-work** — draft the work-log entry in chat, wait for approval, then write, commit and push it.

## Order: push first, log second

`@push-pr-sync` always runs before `@skill-log-work` when there is code to ship.

Why:

- The log entry should cite what actually shipped — branch name, commit SHA, PR
  number/URL. Those only exist after the push, so logging first would mean
  writing a draft against facts that might change or not exist at all.
- If the commit, push or PR fails, there is nothing to log. Don't log a move that
  didn't happen.
- The approval gate in `@skill-log-work` stays last: the user approves the draft
  after seeing the real PR number in it.

### When to skip the push step

| Situation | Order |
| --- | --- |
| Uncommitted or unpushed changes exist | push-pr-sync → log-work |
| Work was already pushed and merged earlier | log-work only |
| User asks to push only | push-pr-sync only |
| User asks to log only (no changes to ship) | log-work only |
| Working tree is clean but a PR is still open | log-work only (cite the open PR #) |

## Steps

1. **Run @push-pr-sync** on the current repo.
   - Verify the working tree first (`git status`); never commit unrelated files.
   - Keep the repo's branch rules (e.g. PR-first: no direct pushes to `main`).
   - Record: branch name, commit SHA, PR number/URL.
   - If skills changed, sync them to `~/projects/ai-skills` per that skill.
   - If the push or PR step fails, stop and report — do not log yet.
2. **Hand the recorded facts to @skill-log-work.**
   - Gather the diff and verification evidence from the same session.
   - Draft the entry in chat, including the PR number and commit SHA from step 1.
   - **Wait for explicit approval before writing or committing to `work-log`.**
3. **Report back** with: PR link, work-log file path, and work-log commit SHA.

## Rules

- Never write to the log before the PR exists when there was work to push.
- Never invent PR numbers, SHAs or verification results — copy them from the
  actual command output.
- Do not bypass the draft-then-approve gate of `@skill-log-work` to save a turn.
- Logs stay `public: false` unless the user explicitly says to publish.
