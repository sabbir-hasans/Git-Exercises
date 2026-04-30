# Git & GitHub CI/CD Command Reference

A practical senior-level reference of Git and GitHub CLI commands used in real CI/CD pipelines.

---

# 1. Git Core Commands

## Repository Setup

* `git init` → Initialize a new repository
* `git clone <url>` → Clone remote repository locally

## Status & Inspection

* `git status` → Show working directory state
* `git log` → Show commit history
* `git log --oneline --graph --all` → Visual commit tree
* `git diff` → Show unstaged changes
* `git show <commit>` → Show commit details

## Staging & Commit

* `git add <file>` → Stage a file
* `git add .` → Stage all changes
* `git commit -m "message"` → Commit changes
* `git commit --amend` → Modify last commit

## Branching

* `git branch` → List branches
* `git branch <name>` → Create branch
* `git checkout <branch>` → Switch branch
* `git switch <branch>` → Switch branch (modern)
* `git checkout -b <branch>` → Create & switch branch
* `git merge <branch>` → Merge branch
* `git rebase <branch>` → Reapply commits on top of another branch

## Remote Operations

* `git remote -v` → Show remotes
* `git remote add origin <url>` → Add remote repo
* `git fetch` → Fetch updates from remote
* `git pull` → Fetch + merge
* `git push` → Push changes
* `git push -u origin main` → Set upstream branch

## Tags & Releases

* `git tag` → List tags
* `git tag v1.0.0` → Create tag
* `git push origin v1.0.0` → Push tag

## History Control

* `git reset --hard <commit>` → Hard reset (dangerous)
* `git revert <commit>` → Safe rollback
* `git cherry-pick <commit>` → Apply specific commit
* `git reflog` → Recover lost commits

## Stash

* `git stash` → Save changes temporarily
* `git stash pop` → Restore stashed changes
* `git stash list` → List stashes

## Debugging & Advanced

* `git bisect` → Find buggy commit
* `git blame <file>` → Show last modification per line
* `git fsck` → Check repo integrity
* `git gc` → Cleanup repository
* `git worktree` → Multiple working directories
* `git submodule` → Manage external dependencies

---

# 2. GitHub CLI (gh) Commands

## Authentication

* `gh auth login` → Login to GitHub
* `gh auth status` → Check authentication

## Repository Management

* `gh repo create` → Create repository
* `gh repo clone <repo>` → Clone repository
* `gh repo view` → View repo details

## Pull Requests

* `gh pr create` → Create pull request
* `gh pr list` → List pull requests
* `gh pr checkout <id>` → Checkout PR branch
* `gh pr merge` → Merge pull request
* `gh pr status` → Show PR status

## Issues

* `gh issue create` → Create issue
* `gh issue list` → List issues
* `gh issue view <id>` → View issue details

## CI/CD (GitHub Actions)

* `gh run list` → List workflow runs
* `gh run view <id>` → View workflow run
* `gh workflow list` → List workflows
* `gh workflow run <name>` → Trigger workflow

## Releases

* `gh release create v1.0.0` → Create release
* `gh release list` → List releases
* `gh release view` → View release details

---

# 3. Example CI/CD Workflow

```bash
git checkout -b feature-x
git add .
git commit -m "feature added"
git push origin feature-x

gh pr create

gh pr merge

git tag v1.0.0
git push origin v1.0.0
```

---

# 4. Notes

* Git is distributed version control system
* GitHub CLI automates GitHub operations
* CI/CD pipelines use Git as source of truth
* Most automation happens via GitHub Actions

---

# References

* [https://git-scm.com/docs](https://git-scm.com/docs)
* [https://cli.github.com/manual/](https://cli.github.com/manual/)
* [https://docs.github.com/actions](https://docs.github.com/actions)
