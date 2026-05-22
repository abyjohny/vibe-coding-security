# AI Data Privacy — Tool by Tool

Every AI coding tool has a different policy on what happens to your prompts, code, and context. This file gives you a clear summary so you can make an informed decision about what to share.

> **Note:** Privacy policies change. Always check the official documentation for the current policy before sharing sensitive information.

---

## GitHub Copilot

**Who sees your code:** GitHub / Microsoft

**Default behavior:**
- Code completions are sent to Microsoft's servers
- Prompts in Copilot Chat are sent to Azure OpenAI

**Enterprise plan:** Offers stronger data privacy — prompts and suggestions are not used for training and are not retained.

**Free/Individual plan:** May use prompts for product improvement. Check current settings at: `github.com/settings/copilot`

**Key setting to check:** "Allow GitHub to use my code snippets for product improvements" — disable this if available on your plan.

---

## Cursor

**Who sees your code:** Cursor / Anysphere

**Default behavior:**
- Sends relevant code context to AI providers (OpenAI, Anthropic) to generate completions
- Has a "Privacy Mode" option

**Privacy Mode:** When enabled, Cursor does not store your code on their servers. Code is sent to the AI provider for the completion and not retained by Cursor.

**Key setting:** Enable Privacy Mode in Cursor settings if you're working on sensitive codebases.

---

## Windsurf (by Codeium)

**Who sees your code:** Codeium

**Default behavior:**
- Code is sent to Codeium servers for completions
- Has enterprise options with stronger guarantees

**Key note:** Codeium has stated they do not train on non-consenting user code. Verify current policy at their documentation site.

---

## ChatGPT (OpenAI)

**Who sees your prompts:** OpenAI

**Default behavior:**
- Conversations may be used to improve models
- Can be opted out

**Key setting:** Go to Settings → Data Controls → "Improve the model for everyone" → Toggle off

**Teams/Enterprise plan:** Prompts are not used for training by default.

---

## Claude (Anthropic)

**Who sees your prompts:** Anthropic

**Default behavior:**
- Conversations may be reviewed for safety and improvement
- Can be opted out

**Key setting:** Settings → Privacy → Disable conversation history / training

**Teams/Enterprise plan:** Stronger data handling guarantees.

---

## General Rules Regardless of Tool

1. **Never paste real secrets** — even with privacy mode on, don't rely on it as a safety net
2. **Use enterprise/team plans** for production work if data privacy matters
3. **Check current policies** — these change, especially as tools evolve rapidly
4. **Assume external** — treat every prompt as if it leaves your machine

---

## The Rule

> Privacy settings reduce risk. They do not eliminate it. Your habits are your first line of defense.
