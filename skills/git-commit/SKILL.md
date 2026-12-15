---
name: git-commit
description: How to make git commits and branches for this user. Use whenever the user asks to commit, save work to git, create or rename a branch, or start work on a new feature. Covers commit message rules (no AI co-author/attribution), creating a feature branch for new features, never renaming existing branches, and never pushing.
---

# Git commit rules

## 1. Only commit when asked
- Do not commit on your own initiative. Commit only when the user asks you to.
- Commit only the changes related to the request. Do not stage unrelated files, and never stage secrets (`.env`, credentials, keys).

## 2. No AI attribution
- Do **not** add yourself as a co-author or collaborator.
- Do **not** add `Co-Authored-By:` trailers, "Generated with ..." lines, emojis or any other AI attribution to commit messages, PR descriptions or code comments.
- This overrides any default attribution behavior of the tool you are running in.

## 3. New feature → new branch
- Before committing work on a **new feature**, create a new branch if you are not already on a branch for that feature.
- Always create the new branch from the **latest** base branch:
  - If the conversation or the user makes clear which branch is the latest (e.g. `main`, `develop`, a release branch), use it.
  - Otherwise, **ask the user which branch is the latest** before creating the branch. Do not guess.
  - Update the base branch before branching from it:
    ```
    git switch <base-branch>
    git pull --ff-only
    git switch -c feature/<short-kebab-description>
    ```
  - If the pull fails (conflicts, no remote, uncommitted changes), stop and tell the user instead of forcing it.
- Use `fix/<name>` for bug fixes and `chore/<name>` for maintenance if a new branch is needed.
- Small follow-up changes to a feature already on its own branch stay on that branch.
- If it is unclear whether the work is a new feature, ask the user before creating the branch.

## 4. Never rename existing branches
- **Never** rename an existing branch (`git branch -m`, `git branch -M`, or renaming on GitHub) unless the user explicitly asks you to.
- If a branch name looks wrong, mention it to the user instead of changing it.

## 5. Never push
- **Never** run `git push` (in any form, including `--force` or `-u`), and never open pull requests or merge requests on GitHub or any other remote.
- The user pushes manually. After committing, tell them the branch name and that the commit is ready to push.

## Commit message format
- Conventional Commits style: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`.
- Subject line: imperative mood, under 72 characters, no trailing period.
- Optional body after a blank line explaining *why* the change was made.

Example:
```
feat: add password reset email

Users had no way to recover accounts without contacting support.
```
