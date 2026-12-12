# Work log entry template

Append this section to today's file (`work-log/YYYY-MM-DD.md`), newest on top.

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

A complete day file looks like:

```markdown
# Work log — 2026-12-12

## 15:40 — Wire up projects page

**Summary:** Added a `/projects` route backed by typed data.

**Changes:**
- `app/projects/page.tsx` — new route rendering `data/projects.ts`.
- `data/projects.ts` — typed `Project[]` and a sample entry.

**Verification:**
- `npm run build` — `/projects` prerendered as static.

## 09:12 — Fix header spacing

**Summary:** Header links no longer wrap on narrow screens.

**Changes:**
- `components/layout/header.tsx` — tightened gap and padding.

**Verification:**
- Manual: resize to 320px wide; nav stays on one line.
```
