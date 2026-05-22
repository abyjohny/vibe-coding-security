# Context Window Risk

Modern AI tools let you drop entire files or even entire codebases into the context window. This is powerful — but it creates a risk that most developers don't think about.

---

## What Is the Context Window?

The context window is everything the AI can "see" in a single session — your messages, the files you've attached, the code it has generated so far.

Tools like Cursor and Windsurf can index your entire project and pull relevant files into context automatically. This is useful. It's also how secrets accidentally get sent to an AI provider's servers.

---

## The Risk: Auto-Indexing Picks Up .env

When an AI IDE indexes your project:

- It reads your file tree
- It pulls in files it thinks are relevant to your query
- If `.env` is in your project root and not excluded — it may be included in context

Most tools do exclude `.env` by default. But:
- `.env.local`, `.env.production`, `.env.staging` may not be excluded
- Custom config files with secrets may not be excluded
- If you manually drag a file into the chat — you are explicitly including it

---

## How to Protect Yourself

### 1. Check Your AI Tool's Index/Context Settings

In Cursor, Windsurf, or similar tools — check what is being indexed. Most have a settings page or a `.cursorignore` / `.aiexclude` type file.

Add your secret files there:

```
# .cursorignore or equivalent
.env
.env.*
*.pem
*.key
secrets/
```

### 2. Never Manually Drag Secret Files Into Chat

If you are manually attaching files to an AI chat — always check what you're attaching. Never attach `.env`, config files with credentials, or files containing PII.

### 3. Use `.env.example` for AI Context

If the AI needs to understand your configuration structure, paste your `.env.example` — not your `.env`. It has the variable names without the values.

### 4. Be Careful With Database Migration Files

Migration files often contain table structures with real column names like `aadhaar_number`, `account_number`, `patient_id`. These are not secrets themselves, but they reveal your data model. Share them with AI only when necessary.

---

## What Happens to Context Window Data?

This varies by tool and is covered in [ai-data-privacy.md](./ai-data-privacy.md). The short version: assume anything you type or paste may be logged, reviewed, or used for training — unless the tool's privacy settings explicitly say otherwise.

---

## The Rule

> What goes into the context window goes to an external server. Treat it accordingly.
