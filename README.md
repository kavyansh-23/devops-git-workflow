# Task 4 — Version-Controlled DevOps Project with Git

## Objective
Demonstrate Git best practices using meaningful commits, `main`, `dev`, and feature branches, pull requests, tags, `.gitignore`, and Markdown documentation.

## Branching model
- `main`: stable version
- `dev`: integration branch
- `feature/add-health-check`: isolated feature branch

## PowerShell workflow
Create a GitHub repository named `devops-git-workflow`, then run these commands in this folder:

```powershell
git init
git add .
git commit -m "chore: initialize DevOps Git workflow project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/devops-git-workflow.git
git push -u origin main

git switch -c dev
git push -u origin dev

git switch -c feature/add-health-check
git add health-check.md
git commit -m "feat: document application health check"
git push -u origin feature/add-health-check
```

On GitHub, create and merge a pull request from `feature/add-health-check` into `dev`. Then create and merge a second pull request from `dev` into `main`.

After merging:

```powershell
git switch main
git pull origin main
git tag -a v1.0.0 -m "Task 4 version 1.0.0"
git push origin v1.0.0
git branch -a
git tag
git log --oneline --graph --decorate --all
```

## Evidence to capture
- `main`, `dev`, and feature branches visible
- Feature-to-dev pull request merged
- Dev-to-main pull request merged
- Commit graph
- `v1.0.0` tag visible
- README and `.gitignore` in the repository

## Concepts
A commit records project changes. A branch is an independent line of development. A pull request proposes changes for review. Merge combines histories; rebase reapplies commits on a new base. A tag names a specific commit, often a release. `.gitignore` excludes untracked files. `git stash` temporarily shelves uncommitted changes.
