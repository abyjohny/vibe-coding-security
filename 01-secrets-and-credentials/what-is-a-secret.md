# What Is a Secret?

A **secret** is any value that grants access, proves identity, or unlocks a resource — and would cause harm if someone else obtained it.

---

## Common Secrets in Code

### API Keys
Tokens that let your app talk to external services.

```
OPENAI_API_KEY=sk-...
STRIPE_SECRET_KEY=sk_live_...
SENDGRID_API_KEY=SG....
```

### Database Credentials
Username and password to connect to your database.

```
DATABASE_URL=postgresql://admin:mypassword@localhost:5432/mydb
```

### JWT / Auth Secrets
Used to sign and verify tokens in your app.

```
JWT_SECRET=my_super_secret_key
```

### OAuth Credentials
Client IDs and secrets for Google, GitHub, Facebook login etc.

```
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

### Webhook Secrets
Used to verify that incoming requests are from a trusted source.

```
WEBHOOK_SECRET=whsec_...
```

### Cloud Provider Credentials
Keys for AWS, Azure, GCP — these can cost you thousands in minutes if leaked.

```
AZURE_CLIENT_SECRET=...
AWS_SECRET_ACCESS_KEY=...
```

### Private Keys & Certificates
SSH keys, TLS certificates, PEM files.

---

## Why It Matters

Once a secret is pushed to a public GitHub repo, it is **compromised** — even if you delete it in the next commit. Bots scan GitHub in real time. Within minutes of exposure:

- Your API quota can be drained
- Your cloud bill can spike to thousands
- Your database can be accessed or wiped
- Your users' data can be stolen

Deleting the commit is not enough. The secret must be rotated immediately.

---

## The Rule

> **A secret belongs in an environment variable. Never in your source code.**

If you see a raw value sitting in your code that looks like a key, token, password, or URL with credentials — treat it as a secret and move it out immediately.
