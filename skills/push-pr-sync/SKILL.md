---
name: push-pr-sync
description: Push changes, create a GitHub Pull Request (PR), and sync/commit skill updates to the ai-skills repository.
---

# Skill: Push, Create PR, and Sync to AI-Skills

Use this skill when the user wants to:
1. Stage, commit, and push current repository changes.
2. Create a GitHub Pull Request (PR) using the GitHub CLI (`gh pr create`).
3. Commit and push updated skills or work to an `ai-skills` repository.

## Workflow

### 1. Push Changes & Create PR in Current Repo
- Check git status (`git status`).
- Stage and commit changes with a descriptive message:
  ```sh
  git add .
  git commit -m "feat: <commit message>"
  ```
- Push to remote:
  ```sh
  git push -u origin <branch-name>
  ```
- Create a Pull Request via GitHub CLI:
  ```sh
  gh pr create --title "<Title>" --body "<Description>"
  ```

### 2. Sync to `ai-skills` Repository
- Locate the `ai-skills` repository directory (e.g. `~/projects/ai-skills` or user-defined path).
- Copy or save the new skill definitions / documentation into the `ai-skills` repo.
- In the `ai-skills` repo directory:
  ```sh
  git add .
  git commit -m "feat: add/update skill for portfolio project"
  git push
  ```
