# Authentication & Access Control

Authentication and authorization are the most common places AI-generated code has security gaps. AI writes the happy path well. It often skips the guards.

---

## The Difference

| Term | Question It Answers | Example |
|------|---------------------|---------|
| **Authentication** | Who are you? | Is this a valid JWT token? |
| **Authorization** | Are you allowed to do this? | Does this user own this resource? |

Both are required. AI often implements one and skips the other.

---

## Authentication — What AI Gets Right and Wrong

### What AI usually does correctly
- Generates JWT creation and validation logic
- Hashes passwords with a library
- Creates a login endpoint

### What AI commonly misses
- Applying the auth check to every protected route
- Token expiry handling
- Refresh token rotation
- Checking token is not revoked/blacklisted

---

## The Missing Middleware Pattern

AI will write an `authenticate_user()` function. It will not always apply it to every route that needs it.

```python
# AI generates the auth function
def get_current_user(token: str = Depends(oauth2_scheme)):
    # validates token, returns user
    ...

# AI generates the route — but forgets the Depends
@app.get("/profile")
def get_profile():  # ← Missing: current_user: User = Depends(get_current_user)
    return {"data": "sensitive user data"}
```

**Review rule:** Every route that accesses user data or performs an action must have an auth dependency. Scan all routes after AI generates them.

---

## Authorization — The Ownership Check

Even if a user is authenticated, they should only access their own data.

```python
# WRONG — any logged-in user can access any appointment
@app.get("/appointments/{appointment_id}")
def get_appointment(
    appointment_id: int,
    current_user: User = Depends(get_current_user)
):
    return db.query(Appointment).filter(Appointment.id == appointment_id).first()
```

```python
# RIGHT — user can only access their own appointments
@app.get("/appointments/{appointment_id}")
def get_appointment(
    appointment_id: int,
    current_user: User = Depends(get_current_user)
):
    appointment = db.query(Appointment).filter(
        Appointment.id == appointment_id,
        Appointment.user_id == current_user.id  # ← ownership check
    ).first()

    if not appointment:
        raise HTTPException(status_code=404, detail="Not found")

    return appointment
```

---

## Role-Based Access

If your app has different user roles (admin, staff, patient, etc.), AI will often generate routes without role checks.

```python
# Missing role check
@app.delete("/users/{user_id}")
def delete_user(user_id: int, current_user: User = Depends(get_current_user)):
    # Any authenticated user can delete any user
    ...

# With role check
@app.delete("/users/{user_id}")
def delete_user(
    user_id: int,
    current_user: User = Depends(get_current_admin_user)  # ← admin-only dependency
):
    ...
```

---

## The Review Checklist for Auth

After AI generates any route or endpoint:

- [ ] Is there an auth dependency on every protected route?
- [ ] Is there an ownership/resource check where needed?
- [ ] Are admin-only routes protected with a role check?
- [ ] Does the response only return data the current user is allowed to see?

---

## The Rule

> AI gives you authentication. You add authorization. Never skip the ownership check.
