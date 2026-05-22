# Safe Install Habits

Before you run `pip install` or `npm install` on a package AI recommends, spend 2 minutes checking it. This habit catches a surprisingly high number of issues.

---

## The 2-Minute Package Check

### 1. Is the Name Correct?

**Typosquatting** is a real attack. Malicious actors publish packages with names one character off from popular ones. AI can sometimes suggest subtly wrong package names.

```
# Legitimate
pip install requests

# Typosquatted (malicious)
pip install request
pip install requets
```

Always verify the exact package name on PyPI or npm before installing.

### 2. Check the Download Count

High download numbers (millions/week) suggest a widely-used, community-vetted package. A new package with hundreds of downloads warrants more scrutiny.

- PyPI stats: `pypi.org/project/package-name`
- npm stats: `npmjs.com/package/package-name`

### 3. Check the GitHub Repository

Most legitimate packages link their source repository on their PyPI/npm page.

Look for:
- Recent commits (active maintenance)
- A reasonable number of stars for the package's purpose
- Clear documentation
- An open-source license

Avoid packages with no linked repository or no commit history.

### 4. Check the Author

Is this published by a known organization or individual? A package claiming to be an "official" SDK for a service but published by an unknown account is a red flag.

---

## Principle of Least Dependency

Only install what you actually need.

AI sometimes imports packages for convenience when the standard library handles the task fine:

```python
# AI suggests installing a package for this
import arrow  # pip install arrow

# Standard library works perfectly
from datetime import datetime, timezone
now = datetime.now(timezone.utc)
```

Every dependency is a potential vulnerability surface. Fewer dependencies = smaller attack surface.

---

## Separate Dev and Production Dependencies

Don't ship development tools to production.

```bash
# Python — dev only
pip install pytest black flake8 pip-audit

# requirements.txt — production only
fastapi==0.111.0
sqlalchemy==2.0.29
pydantic==2.7.0

# requirements-dev.txt — development only
pytest==8.2.0
black==24.4.2
pip-audit==2.7.3
```

```bash
# Install production only
pip install -r requirements.txt

# Install everything for dev
pip install -r requirements.txt -r requirements-dev.txt
```

---

# Lockfiles

A lockfile records the exact versions of every package installed — including indirect dependencies (dependencies of your dependencies). It ensures that every developer on the team and every deployment environment installs the exact same thing.

---

## Python — `pip freeze` and `requirements.txt`

```bash
# After installing your packages, lock the versions
pip freeze > requirements.txt
```

This produces a file like:

```
fastapi==0.111.0
pydantic==2.7.1
starlette==0.37.2
anyio==4.3.0
...
```

Every indirect dependency is pinned. Running `pip install -r requirements.txt` in any environment produces the exact same installation.

---

## Node.js — `package-lock.json`

npm automatically creates and updates `package-lock.json`. **Always commit this file.**

```bash
# Install using the lockfile — does not update versions
npm ci

# Install and update lockfile — may change versions
npm install
```

Use `npm ci` in CI/CD and production deployments. It's faster and guarantees reproducibility.

---

## Why Lockfiles Matter for Security

Without a lockfile:
- A deployment tomorrow may install a different (possibly vulnerable) version than what you tested today
- A team member may be running different versions without knowing it
- A compromised package release can automatically reach your production deployment

With a lockfile:
- You control exactly which version is installed everywhere
- Version changes are explicit, reviewed, and committed

---

## The Rule

> Always commit your lockfile. Never ignore it. It is part of your security posture.
