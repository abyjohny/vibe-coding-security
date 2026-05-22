# Before Your First Commit

The first commit on a project is the most dangerous one. If a secret gets into Git history here, it's in every future clone of the repository.

Run this checklist before `git add .` on any new project.

---

## The Checklist

### ✅ 1. `.gitignore` exists and is correct

Before staging anything, verify your `.gitignore` exists and covers:

```
.env
.env.*
*.pem
*.key
__pycache__/
.venv/
node_modules/
```

See Section 01 — `gitignore-discipline.md` for the full list.

### ✅ 2. No `.env` file in the staged files

Run:

```bash
git status
```

If `.env` appears under "Changes to be committed" or "Untracked files" — stop.

Add it to `.gitignore` first:

```bash
echo ".env" >> .gitignore
```

### ✅ 3. No hardcoded secrets in the code

Do a quick search for common secret patterns:

```bash
# Search for common secret patterns in your codebase
grep -rn "sk-" .
grep -rn "password" . --include="*.py" --include="*.js" --include="*.ts"
grep -rn "secret" . --include="*.py" --include="*.js"
grep -rn "api_key" . --include="*.py" --include="*.js"
```

If you find real values — move them to `.env` before committing.

### ✅ 4. `.env.example` exists

Before your first commit, create a `.env.example` with all variable names and empty values:

```bash
# .env.example
DATABASE_URL=
JWT_SECRET=
OPENAI_API_KEY=
```

Commit this. It tells everyone what environment variables the project needs.

### ✅ 5. Check what's actually being staged

```bash
git diff --cached
```

This shows exactly what is going into the commit. Read it. It takes 30 seconds.

---

## When AI Scaffolds a Project

When you use AI to generate a project structure, it may create:

- Config files with example values that look like real ones
- A `.env` file with placeholder secrets already inside
- No `.gitignore` at all, or an incomplete one

Always run through this checklist after any AI-generated scaffolding before committing.

---

## The Rule

> `git status` and `git diff --cached` before every first commit. No exceptions.
