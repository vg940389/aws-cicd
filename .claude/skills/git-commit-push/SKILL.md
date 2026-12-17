---
name: git-commit-push
description: Add untracked and modified files in this repository, commit them, and push to origin main on GitHub. Use when the user asks to add untracked files, commit changes, or push code to GitHub.
---

# Add, commit, and push

Stage untracked and modified files in this repo, commit them, and push to `origin/main`. The push triggers the S3 deploy workflow in `.github/workflows/deploy.yml`.

## Steps

1. **Check state.** Run `git status --short`, `git branch --show-current`, and `git log --oneline -3`.
   - If the branch is not `main`, stop and ask the user before continuing.
   - If there is nothing to add or commit and nothing ahead of `origin/main`, say so and stop.

2. **Review untracked files.** List them with `git status --short | grep '^??'`. Before staging any file:
   - Exclude secrets and local settings: `.env*`, `*.pem`, `*.key`, `credentials*`, `*.tfstate*`, `.claude/settings.local.json`, anything under `~/.aws`. If one appears, warn the user and do not stage it.
   - Exclude build output and dependencies: `node_modules/`, `dist/`, `.DS_Store`, and similar. Add them to `.gitignore` only if the user agrees.
   - Show the user the final list and ask for confirmation if anything is unexpected.

3. **Stage explicitly.** Add each approved path with `git add <path>`. Do not use `git add -A` or `git add .`.

4. **Commit.** Write a short imperative message that describes the change. Skip the commit if nothing is staged. End the message with:
   ```
   Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
   ```

5. **Push without prompting.** Run:
   ```bash
   GIT_TERMINAL_PROMPT=0 git push -u origin main
   ```
   If it fails with `could not read Username` or an authentication error, do not retry or guess credentials. Tell the user the commit is ready locally and give them the two options:
   - Run `git push -u origin main` in their own terminal. Git asks for their GitHub username and a personal access token with Contents read/write on this repo.
   - Install and log in to the GitHub CLI (`brew install gh && gh auth login`), then retry.

6. **Verify.** Run `git ls-remote origin refs/heads/main` and confirm the hash matches `git rev-parse HEAD`.

7. **Report.** Give the commit hash, the files included, and the Actions URL `https://github.com/vg940389/aws-cicd/actions`. Mention that the deploy run needs the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets and the `AWS_REGION` secret or variable to be set.

## Rules

- Never force-push to `main` without explicit user approval.
- Never print tokens or secrets, and never commit them.
- Pushing publishes code. Confirm with the user first unless they have clearly asked for the push in this turn.
