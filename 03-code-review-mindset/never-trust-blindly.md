# Never Trust AI Code Blindly

AI coding tools are confident. They produce clean, readable, well-formatted code. They don't add warnings like "this might be insecure" or "I skipped validation here." They just produce output that looks correct.

That's the risk.

---

## What AI Optimizes For

AI models are trained to produce code that:
- Compiles and runs
- Solves the described problem
- Looks clean and professional

They are **not** trained to:
- Know your specific security requirements
- Understand what data is sensitive in your system
- Add defenses for attack vectors you didn't mention
- Refuse to write insecure code

---

## Common Patterns AI Gets Wrong

### It skips authentication checks

AI writes a route handler that works. It often forgets to add the auth middleware.

```python
# AI generated — missing auth
@app.get("/admin/users")
def get_all_users():
    return db.query(User).all()

# What it should be
@app.get("/admin/users")
def get_all_users(current_user: User = Depends(get_current_admin_user)):
    return db.query(User).all()
```

---

### It skips input validation

AI generates a working endpoint. It often doesn't validate or sanitize inputs.

---

### It uses outdated or insecure patterns

AI is trained on historical code. It may suggest:
- MD5 or SHA1 for password hashing (use bcrypt or argon2)
- Outdated JWT libraries
- Deprecated auth flows

---

### It hardcodes values (covered in Section 01)

---

### It generates overly permissive CORS

```python
# AI commonly generates this
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Allows ALL origins — dangerous in production
    allow_methods=["*"],
    allow_headers=["*"],
)
```

This is fine for local development. It must be restricted before production.

---

## The Review Habit

Before accepting any AI-generated code block — spend 60 seconds asking:

1. Does this have any hardcoded values?
2. Is there authentication where there should be?
3. Is there input validation?
4. Does this touch the database directly without sanitization?
5. Are there any shell commands or `eval()`/`exec()` calls?
6. Does this expose more data than it should?

You don't need to catch everything. You need to catch the obvious things AI consistently misses.

---

## The Rule

> AI is a fast first draft. You are the final reviewer. Act like it.
