# What Not to Share With AI

AI tools are powerful because you give them context. But context can contain things that should never leave your machine or your organization.

---

## Never Paste Into an AI Prompt

### Real API Keys or Tokens

```
# WRONG — never do this
"Here is my code, the API key is sk-abc123xyz, fix the auth bug"
```

If you need to show code that uses an API key, replace the real value first:

```
# RIGHT
"Here is my code, using a placeholder key, fix the auth bug"
apiKey = "REDACTED"
```

---

### Real Database URLs with Credentials

```
# WRONG
DATABASE_URL=postgresql://admin:realpassword@prod.mycompany.com/db

# RIGHT — replace before pasting
DATABASE_URL=postgresql://user:password@localhost:5432/db
```

---

### Production Data or Real User Data

Never paste real user records, emails, phone numbers, health data, financial records, or any personally identifiable information (PII) into an AI prompt.

If you need the AI to help with data processing logic — use dummy/fake data that has the same structure.

```python
# WRONG — real user data
users = [
    {"name": "John Abraham", "email": "john@gmail.com", "phone": "+91 98765 43210"}
]

# RIGHT — fake data with same structure
users = [
    {"name": "Test User", "email": "test@example.com", "phone": "+91 00000 00000"}
]
```

---

### Internal Business Logic That Is Confidential

Proprietary algorithms, pricing logic, internal workflows, or client-specific business rules should not be shared with external AI services.

Use the AI for the technical implementation pattern, not the sensitive logic itself.

---

### SSH Keys, Private Certificates, PEM Files

Never paste the contents of a `.pem`, `.key`, `.p12`, or any private certificate file into an AI prompt.

---

### Passwords — Including Test or Dev Passwords

Even if it's "just a dev password" — don't share it. Dev passwords often get reused in production or shared across systems.

---

## The Pattern to Follow

When you need AI help with code that involves sensitive values:

1. Replace real secrets with obvious placeholders (`REDACTED`, `YOUR_KEY_HERE`, `example.com`)
2. Replace real data with clearly fake data
3. Keep the structure and logic — that's all the AI needs
4. Apply the AI's suggestion back to your real code yourself

---

## The Rule

> Share the shape of the problem. Never share the sensitive values inside it.
