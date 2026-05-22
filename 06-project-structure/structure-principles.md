# Structure Principles

A well-structured project makes security easier to apply, audit, and maintain. Poor structure leads to security gaps because logic is scattered and it's hard to know where to add controls.

---

## What AI Often Generates

AI tends to generate flat or minimally structured projects:

```
my_project/
  main.py          # routes, db logic, auth, business logic — all mixed
  models.py
  requirements.txt
```

This is fine for a quick demo. It becomes a problem when the project grows — there's no clear place to apply auth middleware, no separation between what the API exposes and what the database contains, and no standard place to load configuration.

---

## A Secure-by-Structure Python/FastAPI Layout

```
my_project/
  app/
    api/
      v1/
        routes/
          users.py       # only routing — no business logic
          auth.py
          documents.py
    core/
      config.py          # all env vars loaded here, once
      security.py        # auth utilities, password hashing, JWT
      dependencies.py    # shared FastAPI dependencies (get_current_user etc.)
    db/
      session.py         # database connection setup
      models.py          # SQLAlchemy models
    schemas/
      user.py            # Pydantic request/response schemas
      document.py
    services/
      user_service.py    # business logic — no direct route handling
      document_service.py
  tests/
  .env
  .env.example
  .gitignore
  requirements.txt
  requirements-dev.txt
  main.py                # only: create_app(), startup events
```

---

## Why This Structure Helps Security

### Routes Only Route
Route handlers only receive requests, call a service, and return responses. They do not contain business logic or direct database queries. This makes it easy to see where auth dependencies need to be applied.

### Schemas Control What Goes In and Out
Pydantic schemas in `schemas/` define exactly what data is accepted (request) and returned (response). You never accidentally return a password hash because the response schema doesn't include it.

### Config Is Centralized
All environment variables are loaded in one place (`core/config.py`). No other file calls `os.getenv()` directly. This means you always know exactly which secrets your app uses.

### Auth Lives in One Place
All authentication and authorization utilities live in `core/security.py` and `core/dependencies.py`. You apply them consistently — not scattered across route files.

---

## The Flat Structure Risk

```python
# In a flat main.py — everything mixed together
@app.get("/users/{user_id}")
def get_user(user_id: int):
    # Direct DB query in route — no schema filtering
    user = db.query(User).filter(User.id == user_id).first()
    return user  # returns entire model including password_hash
```

In a structured project:

```python
# routes/users.py — only routing
@router.get("/users/{user_id}", response_model=UserResponse)
def get_user(
    user_id: int,
    current_user: User = Depends(get_current_user),
    service: UserService = Depends()
):
    return service.get_user_by_id(user_id, current_user)

# schemas/user.py — controls response shape
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    # no password_hash — it's simply not here
```

The schema enforces that `password_hash` is never returned — not because someone remembered to exclude it, but because it's not in the response model.

---

# Separating Concerns

Separating concerns means keeping different types of logic in different places. It directly improves security by making it harder to accidentally bypass controls.

---

## The Three Layers

| Layer | Responsibility | Security Benefit |
|-------|---------------|-----------------|
| **API layer** (routes) | Receive request, validate input, call service, return response | Central place to apply auth middleware |
| **Service layer** | Business logic, orchestration | Authorization checks live here |
| **Data layer** (models/db) | Database access only | No direct user input reaches here |

---

## What Mixing Layers Looks Like

```python
# Everything in one function — hard to secure consistently
@app.post("/transfer")
def transfer_funds(request: dict):
    # No input validation
    amount = request["amount"]
    to_account = request["to_account"]

    # No auth check
    # No ownership check

    # Direct DB manipulation
    db.execute(f"UPDATE accounts SET balance = balance - {amount} WHERE id = 1")
    db.execute(f"UPDATE accounts SET balance = balance + {amount} WHERE id = {to_account}")
```

Every security control is missing because there's no structure that prompts you to add it.

---

## What Separated Concerns Looks Like

```python
# Route — only routing and auth
@router.post("/transfer", response_model=TransferResponse)
def transfer_funds(
    request: TransferRequest,          # Pydantic validates input
    current_user: User = Depends(get_current_user),  # auth
    service: AccountService = Depends()
):
    return service.transfer(request, current_user)

# Service — business logic and authorization
class AccountService:
    def transfer(self, request: TransferRequest, current_user: User):
        account = self.db.query(Account).filter(
            Account.id == current_user.account_id  # ownership check
        ).first()

        if account.balance < request.amount:
            raise HTTPException(400, "Insufficient funds")

        # business logic...
```

The structure guides you to put auth in the route and ownership checks in the service. The pattern enforces good security behavior.

---

## The Rule

> Structure your project so that security controls have an obvious place to live. If there's no clear place to put auth — reorganize before you build further.
