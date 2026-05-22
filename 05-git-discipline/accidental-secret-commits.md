# Accidental Secret Commits

You committed a secret. It happens. Here is exactly what to do — in order.

---

## Step 1 — Rotate the Secret Immediately

This is the most important step and it must happen first, before you do anything with Git.

- **API key leaked** → Go to the provider (OpenAI, Stripe, SendGrid, etc.) and regenerate the key. Revoke the old one.
- **Database password leaked** → Change the database user password immediately.
- **JWT secret leaked** → Rotate the secret and invalidate all existing tokens.
- **Cloud credentials leaked** → Revoke and regenerate in your cloud console (Azure, AWS, GCP).

Assume the secret is compromised the moment it was pushed. Bots scan GitHub in real time. Do not delay this step.

---

## Step 2 — Remove the File from Git Tracking

If the file is still in your working directory and you want to keep it locally:

```bash
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "remove .env from git tracking"
git push
```

This stops tracking the file going forward. The secret is still in your Git history (prior commits), which is addressed in Step 3.

---

## Step 3 — Assess the Exposure

**Is the repository private?**

If yes, and you are certain no one else has cloned or accessed the repo:
- Rotating the secret (Step 1) may be sufficient
- Still remove the file from tracking (Step 2)
- Consider cleaning history as a precaution

**Is the repository public?**

Assume the secret has been seen. Rotating is mandatory. You should also clean history.

---

## Step 4 — Clean Git History (if needed)

### Option A — `git filter-repo` (recommended)

```bash
pip install git-filter-repo

# Remove the file from entire history
git filter-repo --path .env --invert-paths

# Force push cleaned history
git push origin --force --all
```

### Option B — BFG Repo Cleaner

```bash
# Download BFG from: https://rtyley.github.io/bfg-repo-cleaner/

java -jar bfg.jar --delete-files .env

git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push origin --force --all
```

> **Warning:** Both options rewrite Git history. This is a breaking change for anyone who has cloned the repo. Coordinate with your team before doing this.

---

## Step 5 — Check for Forks or Caches

If the repo was public, GitHub caches content and others may have forked it. GitHub Support can help remove cached views after you clean history, but the safest assumption is:

> Once a secret is public, it is compromised. Rotation is not optional.

---

## What Not to Do

- Do not just delete the file and commit. The secret remains in history.
- Do not assume a private repo is safe without verifying who has access.
- Do not skip rotation because you cleaned the history. Do both.

---

## Prevention

See `pre-commit-hooks.md` in this section — tools like `detect-secrets` catch secrets before they ever reach a commit.

---

## The Rule

> Rotate first. Clean second. Prevent next time.
