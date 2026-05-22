# What to Look For in AI-Generated Code

A focused checklist of security issues AI commonly introduces or skips. Use this every time you accept a non-trivial code block from an AI tool.

---

## 1. Hardcoded Secrets

**Look for:** String literals that look like keys, tokens, passwords, or URLs with credentials.

```python
# Red flag
api_key = "sk-abc123..."
db_url = "postgresql://admin:password@prod.db.com/mydb"
```

**Fix:** Move to environment variables. See Section 01.

---

## 2. Missing Authentication

**Look for:** Endpoint handlers, routes, or functions that access sensitive data or perform actions — without checking who the caller is.

```python
# Red flag — no auth check
@app.delete("/users/{user_id}")
def delete_user(user_id: int):
    db.query(User).filter(User.id == user_id).delete()
```

**Fix:** Add your auth dependency/middleware before accepting.

---

## 3. Missing Authorization (Access Control)

Authentication = "who are you?"
Authorization = "are you allowed to do this?"

AI often adds authentication but skips authorization.

```python
# Red flag — authenticated but no ownership check
@app.get("/documents/{doc_id}")
def get_document(doc_id: int, current_user: User = Depends(get_current_user)):
    return db.query(Document).filter(Document.id == doc_id).first()
    # Any logged-in user can fetch any document
```

**Fix:** Always check that the current user owns or has permission to access the specific resource.

---

## 4. No Input Validation

**Look for:** Data from request bodies, query params, or path params being used directly without validation.

```python
# Red flag
@app.get("/search")
def search(query: str):
    results = db.execute(f"SELECT * FROM products WHERE name LIKE '%{query}%'")
```

**Fix:** Use parameterized queries, Pydantic models, or validation decorators.

---

## 5. Overly Permissive CORS

```python
# Red flag for production
allow_origins=["*"]
```

**Fix:** Restrict to your actual frontend domain before deploying.

---

## 6. Debug Mode Left On

```python
# Red flag
app.run(debug=True)
uvicorn.run(app, debug=True)
```

Debug mode exposes stack traces, internal state, and sometimes an interactive console to anyone who triggers an error.

**Fix:** Use environment variable to control this: `debug=os.getenv("DEBUG", "false") == "true"`

---

## 7. Dangerous Functions

**Look for:** `eval()`, `exec()`, `subprocess` with user input, `os.system()` with dynamic values.

```python
# Red flag
user_input = request.json["formula"]
result = eval(user_input)  # Remote code execution vulnerability
```

**Fix:** Never pass user-controlled data into these functions.

---

## 8. Logging Sensitive Data

```python
# Red flag
logger.info(f"User logged in: {user.email}, token: {token}")
logger.debug(f"DB connection: {DATABASE_URL}")
```

**Fix:** Log events and IDs, never credentials, tokens, or PII.

---

## 9. Exposing Too Much in API Responses

```python
# Red flag — returns entire user object including password hash
return db.query(User).filter(User.id == user_id).first()
```

**Fix:** Use response schemas (Pydantic) that explicitly define what fields to return.

---

## 10. Insecure Password Handling

```python
# Red flag
user.password = request.password  # plaintext
user.password = hashlib.md5(request.password).hexdigest()  # MD5 is broken
```

**Fix:** Use `bcrypt` or `argon2` for password hashing.

---

## Quick Scan Order

When reviewing AI code, scan in this order — it catches the most critical issues first:

1. Hardcoded secrets
2. Missing auth/authz
3. Input going directly into queries or shell commands
4. Debug mode
5. Sensitive data in logs or responses
