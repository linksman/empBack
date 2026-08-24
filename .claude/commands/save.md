---
description: Stage all changes, commit with a generated message, and push
---

Stage all changes, commit, and push to the current branch:

1. Run `git status` to see what's changed (and check for anything unexpected, e.g. secrets).
2. Run `git diff` (and `git diff --staged` if relevant) to understand the changes.
3. Stage everything relevant with `git add` (avoid sweeping in files that look like secrets/credentials without checking them first).
4. Write a concise, descriptive commit message summarizing the *why* of the changes (not just a file list), following this repo's existing commit message style (check `git log` for recent examples).
5. Commit the staged changes.
6. Push to the current branch's upstream with `git push -u origin <current-branch>`. If the branch has no upstream yet, set one.
7. Report back a short summary of what was committed and confirmation the push succeeded.

Do not create a pull request unless explicitly asked. If there is nothing to commit, say so instead of creating an empty commit.
