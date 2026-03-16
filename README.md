# Project Documentation

This is a simple project with documentation files.

## Files

- notes.txt - Project notes
- todo.txt - Task list
- config.txt - Project configuration
- auth-notes.txt - Authentication planning notes
- helpers.txt - Helper function documentation
- changelog.txt - Version changelog
- secrets.txt - Configuration (secrets removed)

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed

---

# Git Debugging Assessment — Approach & Explanations

## Task 1: Inspect the History

Used `git log --oneline --all --graph` and `git log --stat` to review commit history. Examined individual commits with `git show <hash>`.

**Findings:**
- **`2ee27fa` "quick fix"** — mixed 3 unrelated changes (README.md, config.txt, notes.txt)
- **`4a0530f` "refactor: Update todo list with progress"** — introduced an erroneous line in todo.txt
- **`f6cd227` "feat: Add configuration file"** — leaked an API key in secrets.txt

Full details in `TASK1_FINDINGS.md`.

## Task 2: Clean Up Commit History

Used `git rebase -i 12516f6` to mark the "quick fix" commit for editing. Then `git reset HEAD~` to unstage its changes, and re-committed them as three separate, logically grouped commits:
1. `feat: Add project configuration file` (config.txt)
2. `docs: Update project status in notes` (notes.txt)
3. `docs: Add features section to README` (README.md)

Preserved original authorship with `--author`.

## Task 3: Fix the Mistake Safely

Used `git revert <hash>` to undo the commit that introduced incorrect content in todo.txt.

**Why revert over reset?** Revert creates a new commit that undoes the change, preserving the full history. This is safe for shared/public branches because it does not rewrite history. `git reset` would rewrite history and could cause issues for collaborators who have already pulled the commits.

## Task 4: Resolve a Merge Conflict

After rebasing `feature/login` onto `main`, a conflict arose in `notes.txt` where both branches had added content at the same location. Resolved by keeping both sets of changes (performance notes from main + authentication notes from feature/login). Then merged `feature/login` into `main` with `--no-ff` to preserve branch history.

## Task 5: Remove Leaked Secrets

Removed the hardcoded API key from `secrets.txt` and replaced it with a placeholder.

**Production scenario steps:**
1. Immediately rotate/revoke the exposed key
2. Use `git filter-repo` or BFG Repo Cleaner to purge the key from all history
3. Force push the cleaned history (coordinate with team)
4. Move secrets to environment variables or a secrets manager (AWS Secrets Manager, HashiCorp Vault)
5. Add secrets files to `.gitignore`
6. Audit access logs for unauthorized usage
7. Set up pre-commit hooks (git-secrets, detect-secrets) to prevent future leaks

## Task 6: Rebase and Sync

Used `git rebase main` on the `feature/login` branch to replay its commits on top of the latest `main`.

**Why rebase over merge?** Rebase produces a linear, clean history without merge commits, making it easier to read and review in a pull request. It's ideal for feature branches before merging into main. Merge is preferred when you want to preserve the exact branching history or when working on shared branches where rewriting history would be disruptive.

## Task 7: Recover Lost Commit (Bonus)

Used `git reflog` to find the lost commit `104d95f` ("feat: Add helper documentation"), which had been removed via `git reset HEAD~1` on the `feature/login` branch. Recovered it using `git cherry-pick 104d95f` to apply it onto `main`.

The commit contained `helpers.txt` with helper function documentation (formatting guidelines and style guide references).

## How to Avoid These Issues on a Team

1. **Atomic commits** — Each commit should contain one logical change. Use `git add -p` for partial staging.
2. **Pre-commit hooks** — Use tools like `git-secrets` or `detect-secrets` to catch leaked credentials before they're committed.
3. **Code review** — Require pull request reviews to catch mixed commits, incorrect content, and security issues.
4. **Branch protection** — Protect main branch from force pushes and require status checks.
5. **`.gitignore`** — Keep secrets files, environment configs, and sensitive data out of version control.
6. **Conventional commits** — Adopt a commit message convention (feat:, fix:, docs:) to maintain clarity.
7. **Regular rebasing** — Keep feature branches up to date with main to minimize conflict scope.
