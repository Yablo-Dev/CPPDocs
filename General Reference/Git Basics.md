---
tags:
  - cpp/tooling
---

Related: [[Compile and Run from Terminal]] | [[Testing]]

Key Headers: None

## Core Idea

Git records snapshots (commits) of your project, so you can see what changed and go back.

## Syntax & Example

```bash
git init                      # start a repository
git status                    # see what changed
git diff                      # see unstaged edits
git add main.cpp              # stage a file
git commit -m "Add input check"
git log --oneline             # history
git switch -c new-feature     # create and move to a branch
```

## When to Use vs. Alternatives

* Commit small, working steps.
* Use branches to try ideas without disturbing working code.
* Keep assignment repositories private unless your course allows sharing.

> [!warning] ## Common Mistakes
> * Committing executables or passwords. List build output in `.gitignore`.
> * Vague messages such as `stuff`.
