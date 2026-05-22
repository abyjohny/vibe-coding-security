# Commit Message Hygiene

Commit messages are public on public repos. They are also searchable. Do not put sensitive information in them.

---

## What Not to Put in Commit Messages

### ❌ Passwords or Keys

```
# WRONG
git commit -m "fix db connection, password is Abc@1234"
git commit -m "add prod API key sk-abc123 to config"
```

### ❌ Internal Infrastructure Details

```
# WRONG
git commit -m "point to internal server prod-db-01.internal.company.com"
git commit -m "use admin account for azure subscription ID abc-123-xyz"
```

### ❌ User Data

```
# WRONG
git commit -m "fix bug for user john@example.com with account 98765"
```

---

## What Good Commit Messages Look Like

```
# Clear, descriptive, no sensitive data
git commit -m "fix database connection pool exhaustion on idle timeout"
git commit -m "add JWT expiry validation to auth middleware"
git commit -m "update CORS origin list for production domain"
git commit -m "resolve 401 error in token refresh flow"
```

The message describes the change — not the credentials or infrastructure involved.

---

## The Rule

> Commit messages live in your repo history forever. Write them as if they will be public.
