# Cursor & Windsurf

Cursor and Windsurf are AI-native IDEs — they index your entire project and use that context to generate code. This makes them very powerful and creates specific security considerations.

---

## How They Use Your Code

When you ask a question or request a code change, these tools:

1. Look at your open file
2. Index relevant files across your project
3. Send that context to an AI provider (OpenAI, Anthropic, their own models)
4. Return a completion or diff

The key word is **send**. Code context leaves your machine and goes to an external server to generate the response.

---

## Cursor — Key Security Settings

### Enable Privacy Mode

Privacy Mode prevents Cursor from storing your code on their servers after the request.

**How to enable:**
- Open Settings (`Cmd/Ctrl + ,`)
- Search for "Privacy"
- Enable "Privacy Mode"

With Privacy Mode off, your code may be retained and used for product improvement.

### Review What's Being Indexed

Cursor indexes your project files to provide context. Check which files are included.

Create a `.cursorignore` file in your project root to exclude sensitive files from indexing:

```
# .cursorignore
.env
.env.*
*.pem
*.key
secrets/
private/
```

### Be Careful With Agent Mode

Cursor's Agent mode can run terminal commands, create files, and make multiple edits autonomously. Always review what it has done before committing. Agent mode can:
- Create files in unexpected locations
- Install packages you didn't ask for
- Modify configuration files

Review every change in the diff before accepting.

---

## Windsurf — Key Security Settings

Windsurf (by Codeium) operates similarly — it indexes your workspace and sends context for completions.

### Workspace Indexing

Check your workspace settings to understand what Windsurf indexes. Be aware that any file in your workspace may be included in context.

Add sensitive files to your project's ignore configuration or keep secrets files outside the workspace directory.

### Cascade (Agentic Mode)

Windsurf's Cascade feature can autonomously read, create, and edit files. Same principle as Cursor's Agent mode:

- Review every file change in the diff
- Check for new files created by the AI
- Verify no config files were silently modified
- Never let it run `git commit` or `git push` without reviewing

---

## Habits for Both Tools

### 1. Never Store Real Secrets in Project Files

Since these tools index your project, any file with a real secret may be sent to their servers. Keep real secrets in your `.env` file and exclude it from indexing.

### 2. Review Diffs Before Accepting

Both tools can apply multi-file edits. Always:
- Read the full diff before clicking Accept
- Check for new files that were created
- Look for any hardcoded values that appeared

### 3. Don't Let AI Commit for You

Some integrations allow AI to run `git add` and `git commit`. Disable this or always intercept it. Your pre-commit hooks (Section 05) need to run first.

### 4. Treat Generated Code as a Draft

The AI sees your codebase but doesn't fully understand your security model, your data sensitivity, or your business rules. Generated code is a fast first draft — you apply the security review.

---

## The Rule

> Enable Privacy Mode. Exclude `.env` from indexing. Review every diff. Never auto-commit.
