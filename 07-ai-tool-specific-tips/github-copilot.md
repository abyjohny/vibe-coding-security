# GitHub Copilot

GitHub Copilot works directly inside your editor (VS Code, JetBrains, Neovim) and generates inline completions as you type. Its context is primarily the file you're editing and nearby open files.

---

## How Copilot Uses Your Code

- Reads the current file as primary context
- Uses open tabs and nearby files as secondary context
- Sends this to GitHub's servers (powered by OpenAI) to generate completions
- The completion appears inline as a suggestion

---

## Key Security Settings

### Check Telemetry and Training Settings

By default on free and individual plans, Copilot may use your code suggestions for product improvement.

**To check and change:**
1. Go to `github.com/settings/copilot`
2. Review "Allow GitHub to use my code snippets for product improvements"
3. Disable if you don't want your code used for training

**GitHub Copilot Business/Enterprise:** Prompts are not used for training by default and are not retained after the response.

### Content Exclusions (Enterprise)

Enterprise plans allow organizations to exclude specific files from Copilot context entirely (similar to `.cursorignore`). If you're on an enterprise plan, ask your admin to configure exclusions for sensitive files.

---

## Inline Completion Habits

Copilot completes what it thinks you're writing. This creates specific habits to build:

### Stop and Read Before Accepting

Pressing Tab accepts the completion. Before you press Tab:
- Is there a hardcoded value in this completion?
- Does this function have auth where it needs it?
- Is this importing a package you recognize?

This is a 5-second check. Build the habit.

### Completions Can Continue Patterns Around Them

If your file has other hardcoded values (even as examples), Copilot will continue that pattern. If you're writing an `.env.example` file and type `JWT_SECRET=example_value`, Copilot may suggest realistic-looking values for subsequent lines.

Always treat AI-suggested strings in config files as potential secrets and replace with clearly fake values.

### Watch What Copilot Adds on Multi-line Completions

When Copilot generates a full function, it may:
- Skip auth middleware
- Add a `DEBUG=True` line
- Include `allow_origins=["*"]`

These are not mistakes — they're just completions trained on code that works in development. Apply your Section 03 review checklist.

---

## Copilot Chat

Copilot Chat is the conversation interface inside your editor. Apply the same rules as any AI chat tool:

- Don't paste real API keys into the chat to ask about them
- Don't paste real user data to ask about data processing
- Replace sensitive values with placeholders before sharing

---

## The Rule

> Read before Tab. Every time. The 5-second check is faster than rotating a leaked key.
