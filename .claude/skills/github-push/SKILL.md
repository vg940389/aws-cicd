---
name: github-push
description: Commit and push changes in this repository to GitHub (origin, default branch main). Use when the user asks to push code, publish changes, or sync the repo to GitHub.
---

# GitHub push

Commit the pending changes in this repo and push them to `origin` on the default branch `main`. This triggers the S3 deploy workflow in `.github/workflows/deploy.yml`.

## Steps

1. **Check state.** Run `git status --short` and `git log --oneline -3`. If the working tree is clean and nothing is ahead of `origin/main`, say so and stop.

2. **Review what will be pushed.** Show the list of changed files. Do not stage secrets or local settings (`.env`, `*.pem`, `credentials*`, `.claude/settings.local.json`, `~/.aws` contents). Warn the user and stop if any of these appear.

3. **Stage explicitly.** Add the named files with `git add <path>`. Avoid `git add -A` unless every change has been reviewed.

4. **Commit.** Use a short, descriptive message in the imperative mood. End the message with:
   ```
   Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
   ```
   Skip the commit if there is nothing staged.

5. **Check the branch.** The push goes to `main`. If the current branch is not `main`, ask the user before pushing.

6. **Push without prompting.** Run:
   ```bash
   GIT_TERMINAL_PROMPT=0 git push -u origin main
   ```
   If it fails with `could not read Username` or an authentication error, do not retry or guess credentials. Tell the user to authenticate and offer the two options:
   - Run `git push -u origin main` in their own terminal (git prompts for username and a personal access token with Contents read/write on this repo).
   - Install and log in to the GitHub CLI (`brew install gh && gh auth login`), then retry.

7. **Verify.** Run `git ls-remote origin refs/heads/main` and confirm the hash matches `git rev-parse HEAD`.

8. **Report.** Give the commit hash, the branch, and the Actions URL, `https://github.com/vg940389/aws-cicd/actions`. Say that the deploy run will fail until the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets and the `AWS_REGION` variable (`us-east-1`) are set in the repo.

## Rules

- Never force-push (`--force`, `--force-with-lease`) to `main` without explicit user approval.
- Never print or store tokens or secrets in the output, the commit, or any file.
- Pushing publishes code, so confirm with the user first unless they have clearly asked for the push in this turn.
