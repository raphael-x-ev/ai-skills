# AI Skills

A collection of [OpenCode](https://opencode.ai) skills I use across projects.

Work logs written by `skill-log-work` live in a separate private repo,
[`work-log`](https://github.com/raphael-x-ev/work-log), not in this repo.

Each skill lives in its own directory with a `SKILL.md` entry point, following the
OpenCode skill convention:

```text
skills/
└── <skill-id>/
    ├── SKILL.md
    ├── references/
    └── scripts/
```

## Skills

| ID | Description |
| --- | --- |
| [`ship-and-log`](skills/ship-and-log/SKILL.md) | Runs `push-pr-sync` then `skill-log-work` in order — PR first, log second. |
| [`push-pr-sync`](skills/push-pr-sync/SKILL.md) | Stage, commit, push, open a PR, and sync skill updates to this repo. |
| [`skill-log-work`](skills/skill-log-work/SKILL.md) | Daily work log — appends what was done today, why, and how to verify it. |

## Usage

### Project scope

Copy or symlink a skill into your project:

```sh
mkdir -p .opencode/skills
cp -r skills/skill-log-work .opencode/skills/
```

### Global scope

```sh
mkdir -p ~/.config/opencode/skills
cp -r skills/skill-log-work ~/.config/opencode/skills/
```

### Point OpenCode at this repo

Clone the repo and add its `skills/` directory to any `opencode.json(c)`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/projects/ai-skills/skills"]
}
```

Relative paths resolve from the active OpenCode working directory; `~/` paths
resolve from your home directory.

## Adding a skill

1. Create `skills/<skill-id>/SKILL.md` with frontmatter:

   ```markdown
   ---
   name: Human Readable Name
   description: When and why the agent should use this skill.
   ---
   ```

2. Keep the ID lowercase kebab-case and aligned with the directory name.
3. Put supporting files in `references/` (docs) or `scripts/` (runnable helpers).
4. Update the table above.
