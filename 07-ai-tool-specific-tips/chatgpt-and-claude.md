# ChatGPT & Claude (Browser)

Browser-based AI chat tools — ChatGPT, Claude, Gemini — are conversation interfaces. You type a prompt, paste code, and get a response. They're great for asking questions, debugging, and understanding concepts.

The security model is different from IDE tools because you are manually deciding what to paste. That's both a risk and an advantage.

---

## The Core Risk

With IDE tools, context is gathered automatically. With chat tools, you choose what to share. This means:

- Accidental exposure is less likely from auto-indexing
- Intentional exposure is entirely in your hands
- The question is always: "Should I paste this?"

---

## What to Never Paste

The rules from Section 02 apply in full. In summary:

| What | Why |
|------|-----|
| Real API keys | Directly usable by anyone |
| Real database URLs with credentials | Gives database access |
| Real user data (emails, phone numbers, names) | Privacy violation, legal risk |
| JWT secrets | Allows forging auth tokens |
| Private keys / PEM files | Cryptographic identity compromise |
| Internal domain names or infrastructure details | Reveals attack surface |

---

## Safe Code Sharing Pattern

When you need help with code that has sensitive context, sanitize first:

```python
# Before pasting — original with real values
DATABASE_URL = os.getenv("DATABASE_URL")  # postgresql://admin:realpassword@prod.db.com/db

# What to actually paste — sanitized
DATABASE_URL = os.getenv("DATABASE_URL")  # postgresql://user:password@localhost:5432/db
```

The AI needs the structure and the bug. It doesn't need the real connection string.

---

## ChatGPT — Key Settings

### Disable Memory (if not using it intentionally)

ChatGPT can remember information across conversations. If you don't want it retaining details about your codebase, infrastructure, or project:

- Settings → Personalization → Memory → Manage Memory
- Review what's stored
- Clear items that reference your project details

### Disable Training on Your Conversations

- Settings → Data Controls → "Improve the model for everyone" → Toggle off

### Temporary Chat

Use Temporary Chat for sensitive debugging sessions. These conversations are not saved and not used for training.

---

## Claude — Key Settings

### Disable Conversation History

- Settings → Privacy → Disable saving conversations

When history is off, Claude does not retain the conversation for future training.

### Projects (Claude.ai)

Claude's Projects feature persists context across sessions within a project. Be mindful of what you add to a Project's context — don't add files with real secrets.

---

## How to Phrase Secure Prompts

### Instead of pasting full files, describe the problem:

```
# Less safe — large context, may include sensitive details
"Here is my entire auth module: [pastes 200 lines]"

# Better — targeted, minimal context
"My FastAPI JWT validation function returns 401 even for valid tokens.
The token is created with HS256 and validated with the same secret.
Here is just the validation function: [pastes 20 lines with redacted secret]"
```

### Ask for patterns, not implementations tied to your data:

```
# Less safe
"Write a query to fetch all patients from my nhcx_claims table for hospital ID 12"

# Better
"Write a SQLAlchemy query to fetch all records from a table filtered by a foreign key, with pagination"
```

---

## Using AI Chat for Security Questions

Chat tools are actually excellent for security learning:

- "What are common vulnerabilities in JWT implementations?"
- "How should I handle password reset securely?"
- "What is the correct way to store files in Azure Blob Storage with access control?"
- "Review this auth logic for security issues: [redacted code]"

You get expert-level answers without exposing anything real.

---

## The Rule

> You control every paste. Sanitize before you share. Use the AI's knowledge without feeding it your secrets.
