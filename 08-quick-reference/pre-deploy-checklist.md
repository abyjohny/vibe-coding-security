# Pre-Deploy Checklist

Run this before every production deployment.

---

## Secrets & Config

- [ ] All secrets are in the platform's environment config (Azure App Settings, Railway, etc.) — not in code
- [ ] No `.env` file in the deployed container or server
- [ ] `DEBUG=false` (or equivalent) in production environment
- [ ] JWT expiry set to a reasonable value (not 9999 days)
- [ ] CORS `allow_origins` is set to your actual frontend domain — NOT `["*"]`

## Authentication & Access

- [ ] Every protected route has an auth dependency applied
- [ ] Admin-only routes have role checks
- [ ] Ownership checks are in place for user-specific resources
- [ ] Password hashing uses bcrypt or argon2 (not MD5, SHA1, or plaintext)

## Input & Output

- [ ] All API inputs validated with Pydantic or equivalent
- [ ] Response schemas exclude sensitive fields (password_hash, internal IDs, etc.)
- [ ] File upload endpoints have type and size limits
- [ ] No raw string SQL queries — using ORM or parameterized queries only

## Dependencies

- [ ] `pip-audit` or `npm audit` run and clear (or known issues acknowledged)
- [ ] Production dependencies pinned to exact versions
- [ ] No dev packages (pytest, black, etc.) in production install

## Logging

- [ ] No secrets or tokens in log output
- [ ] No PII (emails, phone numbers, names) in logs
- [ ] Log level is appropriate for production (not DEBUG)

## Infrastructure

- [ ] Database not publicly accessible — only reachable from app server
- [ ] Storage (S3, Azure Blob) buckets/containers are private — no public access
- [ ] HTTPS enforced — HTTP requests redirect to HTTPS
- [ ] Rate limiting in place on auth endpoints (login, register, password reset)
