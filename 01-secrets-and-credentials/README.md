# 01 — Secrets & Credentials

AI tools are excellent at generating code fast. But they will happily hardcode your database password, API key, or JWT secret directly into your source files — and never warn you.

This section covers everything you need to know about keeping secrets out of your code.

---

## Files in This Section

| File | What It Covers |
|------|----------------|
| [what-is-a-secret.md](./what-is-a-secret.md) | What counts as a secret and why it matters |
| [never-hardcode.md](./never-hardcode.md) | The hardcoding problem and how to fix it |
| [env-files.md](./env-files.md) | How to use .env files correctly |
| [gitignore-discipline.md](./gitignore-discipline.md) | What must be in your .gitignore, always |
| [secret-managers.md](./secret-managers.md) | When to graduate to a proper secret manager |
