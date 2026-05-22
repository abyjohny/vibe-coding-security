# Safe Prompting Habits

Being safe with AI doesn't mean being slow. These habits let you get the most out of AI tools without exposing anything you shouldn't.

---

## 1. Describe the Problem, Don't Dump the Codebase

Bad prompt:
```
Here is my entire project. Fix the login bug.
[pastes 500 lines including .env values, DB URLs, business logic]
```

Good prompt:
```
I have a FastAPI endpoint that returns a 401 even when the token is valid.
Here is the relevant function: [pastes only the auth function with redacted values]
```

The AI only needs the relevant slice. Less context = less exposure.

---

## 2. Sanitize Before You Paste

Before pasting any file or code snippet:

- Search for anything that looks like a key, token, or password
- Replace with `REDACTED` or `YOUR_VALUE_HERE`
- Replace real emails, phone numbers, names with fake ones
- Replace internal domain names or URLs with `example.com`

This takes 30 seconds and prevents a lot of risk.

---

## 3. Ask for Patterns, Not Implementations With Your Data

Instead of:
```
Write me a function to send an email using my SendGrid key SG.abc123
```

Ask:
```
Write me a function to send an email using SendGrid. Read the API key from an environment variable.
```

You get the same useful output. The AI never sees your real key.

---

## 4. Use Placeholder Variable Names in Examples

When describing your schema or data structure:

```
# Instead of describing your real schema exactly:
"I have a table called nhcx_claims with columns patient_id, aadhaar_number..."

# Use a generic equivalent:
"I have a table with a user_id and an identifier column, how do I index this efficiently?"
```

---

## 5. Be Specific About What You Want Returned

The more specific your prompt, the less unnecessary code the AI generates — and the less you need to review.

Vague prompt → AI generates a large block → more to review for security issues

Specific prompt → targeted output → faster, safer review

---

## 6. Review Before You Run

Never paste AI-generated code directly into your terminal or editor and run it without reading it first.

Specifically look for:
- Hardcoded values (keys, passwords, URLs with credentials)
- Shell commands that delete, overwrite, or expose files
- `eval()`, `exec()`, or dynamic code execution
- External HTTP calls to unknown URLs

---

## 7. One Thing at a Time

Don't ask AI to "build the whole auth system." Ask it to "write the password hashing function." Then ask for the next piece.

Smaller prompts = smaller outputs = easier to review = less risk of something slipping through.

---

## The Rule

> Treat every prompt like it could be read by someone else. Because in many tools, it can be.
