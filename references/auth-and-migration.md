# Live Audit Queries, Key Checks & Schedulers

## 1. Cross-Check Live Token Activity (Admin SDK Reports API)

Requires `https://www.googleapis.com/auth/admin.reports.audit.readonly` (Tier A Admin OAuth, no DWD):

```bash
# Check token authorizations and OAuth client activity
gws admin reports activities list --params '{"userKey":"all","applicationName":"token","startTime":"2026-10-01T00:00:00Z"}'

# Check Admin Console changes to Domain-Wide Delegation
gws admin reports activities list --params '{"userKey":"all","applicationName":"admin","startTime":"2026-10-01T00:00:00Z"}'
```

Filter Admin Audit events for `AUTHORIZE_API_CLIENT_ACCESS`, `ADD_DOMAIN_WIDE_DELEGATION`, or `CHANGE_DOMAIN_WIDE_DELEGATION`.

## 2. Check GCP Service Account Key Age (Read-Only)

For each service account listed in `dwd-inventory.csv`:

```bash
gcloud iam service-accounts keys list \
  --iam-account=SERVICE_ACCOUNT_EMAIL \
  --project=GCP_PROJECT_ID \
  --managed-by=user \
  --format="table(name.basename(),validAfterTime,validBeforeTime)"
```

Flag any user-managed key older than 90 days (prefer Workload Identity Federation or OAuth 2.0 over static JSON keys).

---

## 3. Antigravity Monthly Governance Monitor (`sidecar.json`)

```json
{
  "builtin": "schedule",
  "enabled": false,
  "args": [
    "CRON_TZ=Asia/Kolkata 0 9 1 * *",
    "agentapi",
    "new-conversation",
    "--",
    "Use the dwd-and-agent-least-privilege-audit skill (Workflow 4: Scheduled Quarterly Governance Check). Load dwd-audit-policy.yaml, query Admin SDK Reports API admin and token logs for the last 30 days, flag any new Domain-Wide Delegation changes or forbidden broad scopes, and send a governance digest to IT Security."
  ]
}
```
