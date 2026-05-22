# Secret Managers — When to Graduate from .env

`.env` files are fine for local development and small projects. But as your project grows — more team members, multiple environments, production traffic — you need a proper secret manager.

---

## Signs You Need a Secret Manager

- More than one developer on the project
- You have staging and production environments
- Secrets need to be rotated regularly
- You're on a cloud platform (Azure, AWS, GCP)
- You need an audit trail of who accessed what

---

## What a Secret Manager Does

- Stores secrets encrypted at rest
- Controls who can access which secrets
- Logs every access
- Lets you rotate secrets without redeploying code
- Integrates directly with your cloud infrastructure

---

## Options by Platform

### Azure — Azure Key Vault

Best choice if you're already on Azure (App Service, AKS, Functions).

```python
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential

client = SecretClient(
    vault_url="https://your-vault.vault.azure.net/",
    credential=DefaultAzureCredential()
)

secret = client.get_secret("DATABASE-URL")
db_url = secret.value
```

Key feature: Use **Managed Identity** so your app doesn't need credentials to access the vault. The platform handles authentication automatically.

---

### AWS — AWS Secrets Manager

```python
import boto3
import json

client = boto3.client("secretsmanager", region_name="us-east-1")
response = client.get_secret_value(SecretId="prod/myapp/db")
secret = json.loads(response["SecretString"])
db_url = secret["DATABASE_URL"]
```

---

### Any Platform — HashiCorp Vault

Open-source, self-hosted, works anywhere. Good for teams that want full control.

---

### Lightweight Option — Doppler

A SaaS secret manager that syncs with your local `.env`, CI/CD, and cloud. Very beginner-friendly.

```bash
doppler run -- python main.py
```

Doppler injects secrets at runtime. No `.env` file needed locally either.

---

## The Progression

```
Solo project, local dev
        ↓
    .env file

Small team, multiple envs
        ↓
    .env + CI/CD secrets (GitHub Actions / Azure config)

Production app, cloud hosted
        ↓
    Azure Key Vault / AWS Secrets Manager / Doppler
```

---

## The Rule

> Start with `.env`. Move to a secret manager the moment your app has real users or a real team.

The migration is straightforward — you swap `os.getenv("KEY")` for a vault client call. The code structure barely changes. The security improvement is significant.
