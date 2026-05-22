# Pre-Commit Hooks — Automate Secret Detection

A pre-commit hook runs automatically before every `git commit`. If it detects a secret, it blocks the commit. This is your last automated line of defense before code reaches version control.

---

## Tool: `detect-secrets`

`detect-secrets` by Yelp scans your staged files for patterns that look like secrets — API keys, tokens, passwords, high-entropy strings.

### Install

```bash
pip install detect-secrets
```

### Initialize a Baseline

The baseline file tells `detect-secrets` which findings are known/intentional (like example values in `.env.example`).

```bash
detect-secrets scan > .secrets.baseline
```

Commit this baseline:

```bash
git add .secrets.baseline
git commit -m "add detect-secrets baseline"
```

### Run Manually

```bash
detect-secrets scan
detect-secrets audit .secrets.baseline
```

---

## Tool: `pre-commit` Framework

`pre-commit` is a framework that manages and runs hooks before every commit. It integrates `detect-secrets` and many other checks.

### Install

```bash
pip install pre-commit
```

### Create `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-added-large-files    # blocks files > 500KB
      - id: check-merge-conflict       # blocks unresolved merge conflicts
      - id: end-of-file-fixer          # consistent line endings
      - id: trailing-whitespace
```

### Activate

```bash
pre-commit install
```

Now every `git commit` runs these checks automatically. If `detect-secrets` finds something, the commit is blocked with an explanation.

### First Run on Existing Repo

```bash
pre-commit run --all-files
```

---

## What detect-secrets Catches

- AWS access keys and secret keys
- Azure connection strings and SAS tokens
- GitHub tokens
- Generic high-entropy strings that look like secrets
- Basic auth credentials in URLs
- Private RSA/DSA keys

---

## Updating the Baseline

When you intentionally add an example value (like in `.env.example`), `detect-secrets` will flag it. Update the baseline to mark it as a known, intentional finding:

```bash
detect-secrets scan --update .secrets.baseline
```

Then review and commit the updated baseline.

---

## The Rule

> Install `pre-commit` with `detect-secrets` on every project. Let the tool catch what your eyes miss.
