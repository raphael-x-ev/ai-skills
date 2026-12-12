# Work log entry template

The day file is created with this frontmatter:

```markdown
---
date: YYYY-MM-DD
title: <headline for the day>
tags: [tag1, tag2]
public: false
---

# Work log — YYYY-MM-DD
```

Then append each work batch as a new section, newest on top:

```markdown
## HH:MM — <short title>

**Summary:** One or two sentences on what was accomplished.

**Changes:**
- `path/to/file.ts` — what changed and why.
- `path/to/other.ts` — what changed and why.

**Decisions:**
- Choice made and the reason (omit if none).

**Verification:**
- `npm test` — passing.
- `npm run build` — succeeds.
- Manual: open `/route` and confirm `<behavior>`.

**Follow-ups:**
- [ ] Open item or next step (omit if none).
```

A complete day file:

```markdown
---
date: 2026-12-12
title: Stand up the work-log repo and daily skill
tags: [opencode, tooling]
public: false
---

# Work log — 2026-12-12

## 16:05 — Private work-log repo + skill update

**Summary:** Created the private `work-log` repo and taught `skill-log-work`
to write frontmatter, create the day file, and refresh the index.

**Changes:**
- `README.md` — documented layout, frontmatter, and publish flow.
- `index.md` — table of contents, newest first.
- `skills/skill-log-work/SKILL.md` (ai-skills) — new storage + workflow.

**Verification:**
- `gh repo view raphael-x-ev/work-log` — private repo exists.
- Invoke `skill-log-work`; confirm today's file and a new index line.

## 09:12 — Wire up projects page

**Summary:** Added a `/projects` route backed by typed data.

**Changes:**
- `app/projects/page.tsx` — new route rendering `data/projects.ts`.
- `data/projects.ts` — typed `Project[]` and a sample entry.

**Verification:**
- `npm run build` — `/projects` prerendered as static.
```
