# Config Management

Configuration management means having one place in your codebase where all environment variables are loaded, typed, validated, and made available. AI-generated code often scatters `os.getenv()` calls throughout the codebase — which makes secrets hard to track and easy to misuse.

---

## The Problem With Scattered os.getenv()

```python
# routes/auth.py
JWT_SECRET = os.getenv("JWT_SECRET")

# services/email.py
SENDGRID_KEY = os.getenv("SENDGRID_API_KEY")

# db/session.py
DATABASE_URL = os.getenv("DATABASE_URL")

# tasks/celery.py
REDIS_URL = os.getenv("REDIS_URL")
```

Problems with this:
- No central list of what secrets your app needs
- No validation that a required secret is actually set
- Typos in variable names (`"SENDGRID_KEY"` vs `"SENDGRID_API_KEY"`) cause silent failures
- Hard to audit what your app is doing with each secret

---

## The Solution — Centralized Config with Pydantic Settings

### Install

```bash
pip install pydantic-settings
```

### Create `core/config.py`

```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # Database
    database_url: str
    db_pool_size: int = 10
    db_max_overflow: int = 20

    # Auth
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    # External services
    sendgrid_api_key: str
    openai_api_key: str | None = None  # optional

    # App
    debug: bool = False
    app_env: str = "production"

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False  # DATABASE_URL and database_url both work

@lru_cache()
def get_settings() -> Settings:
    return Settings()

settings = get_settings()
```

---

## What This Gives You

### Automatic Validation at Startup

If `JWT_SECRET` is not set in your environment, your app will **fail immediately at startup** with a clear error message — not silently at runtime when a user tries to log in.

```
pydantic_settings.exceptions.SettingsError:
  1 validation error for Settings
  jwt_secret
    Field required [type=missing, ...]
```

This is far better than a cryptic error at runtime in production.

### Type Safety

```python
class Settings(BaseSettings):
    db_pool_size: int = 10  # Pydantic will error if env var is not a valid int
    debug: bool = False     # "true"/"false" strings are automatically converted
```

### One Place to Audit

Looking at `Settings` tells you every external credential and configuration value your app depends on.

---

## Using Settings Across Your App

```python
# In any file — import the singleton
from app.core.config import settings

# Use it
db = create_engine(settings.database_url, pool_size=settings.db_pool_size)
```

No more `os.getenv()` scattered everywhere. One import, one object.

---

## Different Config for Different Environments

```python
class Settings(BaseSettings):
    app_env: str = "production"

    @property
    def is_development(self) -> bool:
        return self.app_env == "development"

    @property
    def is_production(self) -> bool:
        return self.app_env == "production"
```

```python
# Use environment-aware logic
if settings.is_development:
    logger.setLevel(logging.DEBUG)
else:
    logger.setLevel(logging.WARNING)
```

---

## The Rule

> All `os.getenv()` calls live in `config.py`. Nowhere else. The rest of your app imports `settings`.
