# .gitignore Discipline

Your `.gitignore` file tells Git which files to never track. If a file is not in `.gitignore`, Git will happily stage it, commit it, and push it — including your `.env` with all your secrets.

---

## The Minimum .gitignore for Any Project

Every project, regardless of language, should have at least this:

```gitignore
# Secrets
.env
.env.local
.env.production
.env.staging
*.pem
*.key
*.p12
*.pfx

# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
.idea/
*.swp
```

---

## Python Projects — Add These

```gitignore
# Python
__pycache__/
*.py[cod]
*.egg-info/
dist/
build/
.venv/
venv/
env/
*.log

# Testing
.pytest_cache/
.coverage
htmlcov/
```

---

## Node.js Projects — Add These

```gitignore
# Node
node_modules/
dist/
build/
*.log
.npm
```

---

## What AI Gets Wrong

When AI scaffolds a project, it may or may not generate a `.gitignore`. When it does, it often misses:

- `.env` variants like `.env.local`, `.env.production`
- IDE-specific folders like `.idea/` or `.vscode/`
- Log files that may contain sensitive output
- Private key files (`*.pem`, `*.key`)

**Always review the `.gitignore` before your first commit.**

---

## Checking What Git Is Tracking

Before committing, run this to see every file Git is aware of:

```bash
git status
```

If you see `.env` in the output — stop. Add it to `.gitignore` first.

To check if a specific file is being tracked:

```bash
git ls-files .env
```

If it returns a result, Git is tracking it.

---

## If You Accidentally Committed a Secret

**Step 1 — Rotate the secret immediately.** Change the password, regenerate the API key. Do this first, before anything else.

**Step 2 — Remove from Git history:**

```bash
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "remove .env from tracking"
git push
```

Note: This removes it from future commits but the secret may still be in your Git history. For a public repo, assume it is compromised regardless.

**Step 3 — If the repo is public**, use `git filter-repo` or BFG Repo Cleaner to purge history, then force push.

---

## The Rule

> If the file has a secret in it, it must be in `.gitignore` before the first `git add`.

Not after. Not as a fix. Before.
