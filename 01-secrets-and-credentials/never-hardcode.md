# Never Hardcode

Hardcoding means writing a secret value directly into your source code instead of reading it from a safe location.

AI tools do this constantly. When you ask an AI to generate a database connection or API call, it will often fill in placeholder values — and sometimes realistic-looking ones — inline in the code. If you copy that output and commit it, you have a hardcoded secret.

---

## What Hardcoding Looks Like

### ❌ Hardcoded — Never Do This

```python
# Python
db = connect("postgresql://admin:password123@prod-db.azure.com/mydb")
```

```javascript
// JavaScript
const client = new OpenAI({ apiKey: "sk-abc123xyz..." });
```

```python
# Python
JWT_SECRET = "my_jwt_secret_key_do_not_share"
```

```yaml
# Docker Compose — also wrong
environment:
  - DB_PASSWORD=password123
```

---

## What It Should Look Like

### ✅ Correct — Read from Environment

```python
# Python
import os
DATABASE_URL = os.getenv("DATABASE_URL")
db = connect(DATABASE_URL)
```

```javascript
// JavaScript
const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
```

```python
# Python
import os
JWT_SECRET = os.getenv("JWT_SECRET")
```

```yaml
# Docker Compose — correct
environment:
  - DB_PASSWORD=${DB_PASSWORD}
```

---

## Why AI Does This

AI models are trained to produce working, runnable code. Placeholder values like `"your_api_key_here"` get replaced by the model with what looks like a realistic value to make the output look complete. The model has no concept of what it means to commit that to version control.

**Always treat any string in AI-generated code that looks like a key, token, password, or URL with credentials as a hardcoded secret.**

---

## The Fix Workflow

1. AI generates code with a hardcoded value
2. You identify it (look for strings that look like tokens, passwords, URLs with passwords)
3. You move it to your `.env` file
4. You replace the value in code with `os.getenv("VAR_NAME")` or `process.env.VAR_NAME`
5. You confirm `.env` is in your `.gitignore`
6. Done

---

## Quick Detection Rule

> If a string in your code would be dangerous if someone else read it — it should not be a string in your code.
