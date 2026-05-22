# AI Code Review Checklist

Run this scan every time you accept a non-trivial block of AI-generated code. Takes 60 seconds.

---

## Secrets

- [ ] No hardcoded API keys, tokens, or passwords in the code
- [ ] No database URLs with credentials inline
- [ ] No private keys or certificate contents

## Authentication

- [ ] Every route that accesses data has an auth dependency
- [ ] Token validation logic is correct and includes expiry
- [ ] No auth bypass paths (unauthenticated fallbacks)

## Authorization

- [ ] Ownership checks are in place — users can only access their own data
- [ ] Admin operations have role checks
- [ ] Response does not return data the current user shouldn't see

## Input Handling

- [ ] Inputs are validated (Pydantic model or equivalent)
- [ ] No user input going directly into SQL queries as strings
- [ ] No `eval()`, `exec()`, or `os.system()` with user-controlled data
- [ ] File uploads (if any) have type and size validation

## Configuration

- [ ] `DEBUG` mode is not hardcoded to `True`
- [ ] CORS is not set to `allow_origins=["*"]` (unless intentionally for dev)
- [ ] No internal URLs, IPs, or infrastructure names hardcoded

## Logging & Output

- [ ] No sensitive values being logged
- [ ] Response schema doesn't expose more than needed (e.g., password_hash)

## Dependencies

- [ ] Any new `pip install` / `npm install` suggestion is a package you've verified
- [ ] Package names are spelled correctly (typosquatting check)

---

## The 10-Second Shortcut

If you only have 10 seconds, scan for these three things:

1. Any string that looks like a key or password
2. Any route handler missing `Depends(get_current_user)`
3. Any `allow_origins=["*"]` or `DEBUG=True`

These three catch the majority of AI security oversights.
