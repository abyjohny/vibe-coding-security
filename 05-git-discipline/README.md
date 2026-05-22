# 05 — Git Discipline

Git is your version control system. It is also one of the most common ways secrets accidentally become public. A single `git push` with a `.env` file in the history can expose your credentials — even if you delete the file in the next commit.

---

## Files in This Section

| File | What It Covers |
|------|----------------|
| [before-first-commit.md](./before-first-commit.md) | The checklist to run before every first commit on a project |
| [accidental-secret-commits.md](./accidental-secret-commits.md) | What to do if you committed a secret |
| [commit-message-hygiene.md](./commit-message-hygiene.md) | What not to put in commit messages |
| [pre-commit-hooks.md](./pre-commit-hooks.md) | Automating secret detection before every commit |
