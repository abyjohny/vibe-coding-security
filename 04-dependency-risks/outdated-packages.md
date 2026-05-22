# Outdated Packages

AI models have a training cutoff. The packages and versions they recommend reflect what was popular and well-documented at the time of training — not necessarily what is current, maintained, or secure today.

---

## Why This Happens

AI is trained on code from GitHub, Stack Overflow, tutorials, and documentation. Older versions of packages have more code written about them simply because they've existed longer. The AI gravitates toward what it has seen most.

This means:
- Suggested versions may be months or years behind
- Packages the AI recommends may be deprecated or unmaintained
- Security patches released after the training cutoff are unknown to the AI

---

## What to Do When AI Suggests a Package

### 1. Check the Current Version

Before installing what AI suggests, check what version is actually current:

```bash
# Python
pip index versions package-name

# Node.js
npm view package-name version
```

Or check on PyPI (`pypi.org`) or npm (`npmjs.com`) directly.

### 2. Check When It Was Last Updated

On PyPI or npm, look at the "Last released" date. If a package hasn't been updated in 2+ years, consider whether it's actively maintained.

### 3. Check the GitHub Repository

- When was the last commit?
- Are there open issues mentioning security vulnerabilities?
- Is the project archived or marked as unmaintained?

---

## Common Patterns to Watch

### AI Suggests `requests` for Python HTTP — Fine
`requests` is actively maintained. But `pip install requests` without a version pin means you get whatever the latest is — which may have breaking changes from what AI's code expects.

### AI Suggests Old JWT Libraries
Libraries like `python-jose` have had significant vulnerabilities. AI may suggest them because they were common. Check current recommendations for your framework.

### AI Suggests Specific Versions That Are Old

```bash
# AI suggests
pip install flask==1.1.2

# Current is 3.x
# 1.1.2 is years old and has known CVEs
```

**Always check if the version AI suggested is the latest stable version.**

---

## The Version Pin Decision

| Approach | When to Use |
|----------|-------------|
| `pip install package` (no version) | Local dev, getting started |
| `pip install package==1.2.3` (exact pin) | Production — after verifying it's current and secure |
| `pip install package>=1.2,<2.0` (range) | Libraries where minor updates are safe |

Always pin versions in production. Unpinned installs mean your deployment can break silently when a package releases a major update.

---

## Keeping Dependencies Updated

```bash
# Python — check for outdated packages
pip list --outdated

# Node.js — check for outdated packages
npm outdated
```

Run these periodically. Do not ignore the output.

---

## The Rule

> Trust AI for which package to use. Verify what version is current and whether it's still maintained.
