# Secret Leaked — Response Guide

Stay calm. Act fast. Do it in this exact order.

---

## Minute 0–5: Rotate First

Stop everything and rotate the exposed secret immediately.

| What Leaked | Where to Rotate |
|-------------|----------------|
| OpenAI API key | platform.openai.com → API Keys → Delete + Create new |
| Stripe key | dashboard.stripe.com → Developers → API Keys → Roll key |
| SendGrid key | app.sendgrid.com → Settings → API Keys → Delete + Create |
| GitHub token | github.com/settings/tokens → Delete token |
| Azure credentials | portal.azure.com → App Registrations or Key Vault → Rotate |
| AWS keys | console.aws.amazon.com → IAM → Security credentials → Deactivate + Create |
| Database password | Your DB admin panel → Change user password |
| JWT secret | Rotate the secret + invalidate all active sessions |

**Do not skip this step.** Do not clean Git first. Rotate first.

---

## Minute 5–15: Remove from Git

```bash
# Stop tracking the file
git rm --cached .env
echo ".env" >> .gitignore
git add .gitignore
git commit -m "remove sensitive file from git tracking"
git push
```

---

## Minute 15–30: Assess Exposure

Answer these questions:

**Was the repo public?**
- Yes → Assume the secret was seen. Rotation is mandatory (already done).
- No → Check who has access to the repo.

**How long was it exposed?**
- Check `git log` to see when the secret was first committed.

**Was it a high-value secret?** (cloud credentials, payment keys, prod DB)
- Yes → Check for unauthorized usage immediately (cloud billing spikes, unusual API calls, DB access logs).

---

## If the Repo Was Public: Clean History

```bash
pip install git-filter-repo

# Remove file from all history
git filter-repo --path .env --invert-paths

# Push cleaned history (force push — breaking change for other clones)
git push origin --force --all
git push origin --force --tags
```

Warn your team before force-pushing. Anyone with a local clone needs to re-clone.

---

## Check for Unauthorized Usage

| Secret Type | Where to Check |
|-------------|---------------|
| OpenAI key | platform.openai.com → Usage dashboard |
| Stripe key | dashboard.stripe.com → Logs |
| AWS keys | CloudTrail logs |
| Azure credentials | Azure Monitor → Activity Log |
| Database | Query recent access logs / active sessions |

Look for requests or activity that doesn't match your normal usage patterns.

---

## After the Incident

- [ ] Secret rotated ✓
- [ ] File removed from Git tracking ✓
- [ ] History cleaned (if public repo) ✓
- [ ] Unauthorized usage checked ✓
- [ ] `pre-commit` with `detect-secrets` installed to prevent recurrence ✓
- [ ] `.cursorignore` / `.gitignore` updated ✓

---

## The Priority Order

```
1. Rotate the secret
2. Remove from Git
3. Clean history
4. Check for damage
5. Prevent next time
```

Never reverse this order. Cleaning Git history while the old secret is still active does nothing.
