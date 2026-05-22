# New Project Checklist

Run this before your first `git commit` on any project.

---

## Setup

- [ ] Created `.gitignore` with `.env`, `*.pem`, `*.key`, `__pycache__/`, `.venv/`
- [ ] Created `.env` for real secrets (not committed)
- [ ] Created `.env.example` with all variable names, empty values (committed)
- [ ] All secrets are in `.env`, not hardcoded in any file
- [ ] Installed `pre-commit` and `detect-secrets`, ran `pre-commit install`

## Before First Commit

- [ ] Ran `git status` — `.env` is NOT in the file list
- [ ] Ran `grep -rn "password\|secret\|api_key" .` — no real values found
- [ ] Ran `git diff --cached` and read every line
- [ ] Confirmed `.env.example` is staged and `.env` is not

## Project Structure

- [ ] Config loaded centrally in `core/config.py` or equivalent
- [ ] No `os.getenv()` scattered across random files
- [ ] Routes separated from business logic
- [ ] Pydantic/validation schemas defined for inputs

## Dependencies

- [ ] Ran `pip-audit` or `npm audit` — no known vulnerabilities
- [ ] `requirements.txt` or `package-lock.json` committed
- [ ] No dev-only packages in production dependencies
