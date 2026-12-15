# Task 4 — Version-Controlled DevOps Project with Git

## Objective
Demonstrate Git best practices using meaningful commits, `main`, `dev`, and feature branches, GitHub pull requests, an annotated version tag, `.gitignore`, and Markdown documentation.

## Branching strategy
- `main`: stable version of the project.
- `dev`: integration branch for ongoing development.
- `feature/add-health-check`: isolated feature branch for health-monitoring documentation.

## Project files
- `README.md` — project overview and workflow documentation.
- `health-check.md` — example application health-check endpoint documentation.
- `CHANGELOG.md` — version history.
- `.gitignore` — excludes editor files, logs, build outputs, and environment secrets.
- `screenshots/` — evidence of the completed Git workflow.

## Workflow completed
1. Initialized the repository and pushed `main` to GitHub.
2. Created and pushed the `dev` branch.
3. Created and pushed `feature/add-health-check`.
4. Added health-monitoring documentation on the feature branch.
5. Created and merged a pull request from `feature/add-health-check` into `dev`.
6. Created and merged a pull request from `dev` into `main`.
7. Created and pushed the annotated Git tag `v1.0.0`.

## Git commands used

```powershell
git init
git add .
git commit -m "chore: initialize DevOps Git workflow project"
git branch -M main
git remote add origin https://github.com/kavyansh-23/devops-git-workflow.git
git push -u origin main

git switch -c dev
git push -u origin dev

git switch -c feature/add-health-check
git add health-check.md
git commit -m "feat: add health monitoring documentation"
git push -u origin feature/add-health-check
```

The branches were integrated through GitHub pull requests:
- `feature/add-health-check` → `dev` (PR #1)
- `dev` → `main` (PR #2)

The annotated release tag was created and pushed:

```powershell
git switch main
git pull origin main
git tag -a v1.0.0 -m "Task 4 version 1.0.0"
git push origin v1.0.0
```

## Verification commands

```powershell
git branch -a
git tag
git log --oneline --graph --decorate --all
```

The final terminal evidence shows the local and remote branches, the `v1.0.0` tag, and the commit graph containing both pull-request merges.

## Execution evidence

### 1. Branch creation and remote tracking
The screenshot shows the local `main`, `dev`, and `feature/add-health-check` branches, along with their corresponding remote branches.

![Git branches and remote tracking](screenshots/git-branches-before-pr.webp)

### 2. Pull Request #1 — feature branch into dev
The screenshot shows PR #1 merged into `dev` from `feature/add-health-check`.

![PR 1 merged: feature to dev](screenshots/pr1-feature-to-dev-merged.webp)

### 3. Pull Request #2 — dev into main
The screenshot shows PR #2 merged into `main` from `dev`.

![PR 2 merged: dev to main](screenshots/pr2-dev-to-main-merged.webp)

### 4. Final branches, annotated tag, and commit history
The screenshot shows the successful push of tag `v1.0.0`, all three local and remote branches, and the Git commit graph with both merge commits.

![Final Git branches, tag, and commit history](screenshots/git-final-branches-tags-history.webp)

## Key Git concepts
- **Commit:** a recorded snapshot of project changes.
- **Branch:** an independent line of development.
- **Pull request:** a proposal to review and merge changes.
- **Merge:** combines changes from one branch into another.
- **Rebase:** reapplies commits onto a different base commit.
- **Tag:** a named reference to a specific commit, often used for a release.
- **`.gitignore`:** lists untracked files and folders Git should ignore.
- **`git stash`:** temporarily shelves uncommitted changes.

## Notes
Keep `main` stable, develop changes in feature branches, integrate them into `dev` through pull requests, and promote completed work from `dev` to `main`. The screenshots above document the completed workflow.
