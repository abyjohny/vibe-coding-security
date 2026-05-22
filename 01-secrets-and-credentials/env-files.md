# .env Files — How to Use Them Correctly

A `.env` file is a plain text file that stores your secrets as key-value pairs. Your application reads from it at runtime. It never gets committed to version control.

---

## Basic Structure

```env
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
JWT_SECRET=your_jwt_secret_here
OPENAI_API_KEY=sk-...
STRIPE_SECRET_KEY=sk_live_...
DEBUG=false
PORT=8000
```

- One variable per line
- No spaces around `=`
- No quotes needed (unless the value contains spaces)
- Lines starting with `#` are comments

---

## The Three Files You Need

### `.env`
Your actual secrets. **Never commit this.**

```env
DATABASE_URL=postgresql://admin:realpassword@prod.db.com/mydb
JWT_SECRET=super_secret_key_here
```

### `.env.example`
A template with all the variable names but no real values. **Commit this.** It tells other developers (and your future self) what variables the project needs.

```env
DATABASE_URL=
JWT_SECRET=
OPENAI_API_KEY=
```

### `.env.test` (optional)
Safe dummy values for running tests. Can be committed if it contains no real secrets.

```env
DATABASE_URL=postgresql://test:test@localhost:5432/testdb
JWT_SECRET=test_secret
```

---

## Loading .env in Your Project

### Python (using `python-dotenv`)

```python
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")
```

Install: `pip install python-dotenv`

### Node.js (using `dotenv`)

```javascript
require('dotenv').config();

const dbUrl = process.env.DATABASE_URL;
```

Install: `npm install dotenv`

### FastAPI / Python — Best Practice

Load `.env` once at startup in your config file:

```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    jwt_secret: str
    openai_api_key: str

    class Config:
        env_file = ".env"

settings = Settings()
```

---

## Rules for .env Files

| Rule | Why |
|------|-----|
| Never commit `.env` | Contains real secrets |
| Always commit `.env.example` | Documents what's needed |
| Never log `.env` values | Logs can be exposed |
| Use different `.env` per environment | Dev, staging, prod should be separate |
| Rotate secrets if `.env` is ever exposed | Don't just delete — rotate |

---

## What Happens in Production

In production (cloud, Docker, CI/CD), you don't use a `.env` file. You inject environment variables directly through:

- **Azure App Service** → Configuration → Application Settings
- **Docker** → `--env-file` flag or `environment:` in compose
- **GitHub Actions** → Secrets in repository settings
- **Railway / Render** → Environment variables panel

The code reads `os.getenv()` the same way — it just comes from the platform instead of a file.

---

## The Golden Rule

> `.env` is for your machine only. `.env.example` is for everyone else.
