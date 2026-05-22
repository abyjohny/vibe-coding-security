# Input Validation

Every piece of data that enters your application from the outside world is untrusted. AI-generated code often skips the step of validating and sanitizing that data before using it.

---

## Why It Matters

Without input validation:
- Malformed data crashes your app
- Crafted input can manipulate your database queries (SQL injection)
- Oversized inputs can exhaust memory or storage
- Unexpected types cause runtime errors in production

---

## What AI Commonly Skips

### No Type or Format Validation

```python
# AI generated — accepts anything
@app.post("/register")
def register(data: dict):
    user = User(email=data["email"], age=data["age"])
    db.add(user)
```

What if `email` is missing? What if `age` is `"not_a_number"`? The app crashes or corrupts data.

### No Length Limits

```python
# AI generated — no length check
@app.post("/comments")
def add_comment(comment: str):
    db.add(Comment(text=comment))
```

A user could submit a 10MB string. Your database column overflows or your memory spikes.

### No Format Checks

```python
# AI generated — no email format check
@app.post("/subscribe")
def subscribe(email: str):
    send_welcome_email(email)
```

---

## The Fix — Pydantic Models (Python/FastAPI)

Pydantic is the right tool for validating inputs in FastAPI. Define what you expect — Pydantic enforces it.

```python
from pydantic import BaseModel, EmailStr, Field

class RegisterRequest(BaseModel):
    email: EmailStr                          # validates email format
    password: str = Field(min_length=8, max_length=128)
    age: int = Field(ge=0, le=120)           # ge = greater or equal, le = less or equal
    name: str = Field(min_length=1, max_length=100)

@app.post("/register")
def register(data: RegisterRequest):
    # data is already validated — safe to use
    user = User(email=data.email, name=data.name)
    db.add(user)
```

If the input doesn't match, FastAPI automatically returns a 422 with a clear error message. You write zero manual validation code.

---

## SQL Injection — The Classic Input Attack

Never build SQL queries by concatenating user input.

```python
# WRONG — SQL injection vulnerability
query = f"SELECT * FROM users WHERE username = '{username}'"
db.execute(query)
```

If `username` is `' OR '1'='1`, the query returns every user in the database.

```python
# RIGHT — parameterized query (SQLAlchemy ORM)
user = db.query(User).filter(User.username == username).first()

# RIGHT — parameterized query (raw SQL)
db.execute("SELECT * FROM users WHERE username = :name", {"name": username})
```

SQLAlchemy's ORM handles parameterization automatically. Always use it over raw string queries.

---

## File Upload Validation

If AI generates a file upload endpoint, it will often accept any file type and any size.

```python
# AI generated — no validation
@app.post("/upload")
def upload(file: UploadFile):
    contents = await file.read()
    save_to_disk(contents)
```

```python
# Safer version
ALLOWED_TYPES = {"image/jpeg", "image/png", "application/pdf"}
MAX_SIZE = 5 * 1024 * 1024  # 5MB

@app.post("/upload")
async def upload(file: UploadFile):
    if file.content_type not in ALLOWED_TYPES:
        raise HTTPException(status_code=400, detail="File type not allowed")

    contents = await file.read()

    if len(contents) > MAX_SIZE:
        raise HTTPException(status_code=400, detail="File too large")

    save_to_disk(contents)
```

---

## The Validation Checklist

For every input your app receives:

- [ ] Is the type correct? (string, int, email, etc.)
- [ ] Is there a length or size limit?
- [ ] Is the format validated where needed? (email, phone, date)
- [ ] Is it going into a query? Use parameterized queries only.
- [ ] Is it a file upload? Check type and size.

---

## The Rule

> Assume every input is hostile until your validation layer says otherwise.
