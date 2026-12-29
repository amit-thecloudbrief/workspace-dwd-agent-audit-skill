---
name: dwd-and-agent-least-privilege-audit
description: Audit Google Workspace Domain-Wide Delegation (DWD) Client IDs, service accounts, OAuth tokens, and AI agent or MCP connector permissions. Flags overly broad scopes (mail.google.com, full drive, Super Admin), detects unused DWD grants via Admin SDK Reports API token logs, and generates a zero-downtime least-privilege migration plan.
---

# Domain-Wide Delegation & AI Agent Least-Privilege Audit

Use this skill when a Google Workspace administrator or security engineer wants to:
- Audit every **Domain-Wide Delegation (DWD)** Client ID configured in Workspace Admin Console (`Security > Access and data control > API controls > Manage Domain-Wide Delegation`).
- Detect unused ("ghost") DWD grants or service accounts that have had zero token activity in the last 90 days.
- Identify AI agents, MCP servers, and internal scripts holding unnecessarily broad scopes (`https://mail.google.com/`, full `drive`, full `admin.directory.user`) or Super Admin impersonation.
- Generate a **zero-downtime least-privilege migration plan** (narrowing scopes or migrating off DWD to a non-DWD Custom Admin Role) and a quarterly audit schedule.

Reference files bundled with this skill:
- `references/scope-risk-matrix.md`: High-risk Google Workspace OAuth scopes, blast-radius explanations, and narrowest safe replacement scopes.
- `references/auth-and-migration.md`: How to export the DWD table from Admin Console, cross-check live usage via Admin SDK Reports API (`token` and `admin` logs), and execute a safe zero-downtime scope cutover.
- `templates/dwd-inventory.example.csv`: Structured CSV template for pasting/importing Admin Console DWD Client IDs and scopes.
- `templates/dwd-audit-policy.example.yaml`: Policy file defining stale-grant thresholds, forbidden broad scopes, and approved exception IDs.

---

## Hard Safety Guardrails (Never Bypass)

1. **Never revoke or edit a live DWD Client ID without verifying production usage first.** Removing a live DWD grant can immediately break SSO sync, helpdesk ticketing, or scheduled automations.
2. **Be transparent about the Admin Console API gap.** Google Workspace does not expose a public Admin SDK endpoint to list the DWD allowlist table directly. Always instruct the admin to export/copy the table from **Admin Console > Security > API controls > Manage Domain-Wide Delegation** into `dwd-inventory.csv`, then cross-reference it with live Admin SDK `reports_v1` (`token` + `admin` logs) and GCP IAM service account key metadata.
3. **Never ask the admin to paste private key JSON files, client secrets, or refresh tokens into chat or git.** Audit only Client IDs, service account email addresses, granted scopes, and key creation dates.
4. **Always recommend dual-run / staged cutover** before tightening scopes on a production integration.

---

## Workflow 1: Inventory Intake & Live Usage Cross-Check

1. Ask the admin to populate `dwd-inventory.csv` (from `templates/dwd-inventory.example.csv`) by copying their DWD entries from **Admin Console > Security > API controls > Manage Domain-Wide Delegation** (columns: `client_id`, `display_name`, `owner_team`, `service_account_email`, `gcp_project`, `granted_scopes`, `purpose`, `key_age_days`).
2. Cross-reference every `client_id` against live **Admin SDK Reports API** logs (`applicationName=token` and `applicationName=admin`, lookback 90 days) via `gws` / Admin SDK MCP:
   - Identify **Active** grants (recent token issuance, impersonated users, and actual scopes exercised).
   - Identify **Ghost / Stale** grants (zero token events in `stale_days`, default 90).
   - Identify **Super Admin impersonation** (any DWD client impersonating an account with `isAdmin: true`).

---

## Workflow 2: Scope Risk Scoring & Least-Privilege Recommendations

Evaluate every DWD entry and AI/MCP connector against `references/scope-risk-matrix.md` and `dwd-audit-policy.yaml`:

- **P0 (Critical):**
  - Unowned or unknown DWD Client ID (`owner_team` empty) with write scopes.
  - Blanket `https://mail.google.com/` or full `https://www.googleapis.com/auth/drive` granted to an AI agent, MCP server, or notification bot.
  - DWD client impersonating a **Super Admin** when a Custom Admin Role would work.
  - Service account user-managed JSON key older than `max_key_age_days` (default 90 days).
- **P1 (High):**
  - Ghost DWD Client ID with zero activity in 90+ days (candidate for removal).
  - Read-write Admin SDK scope (`admin.directory.user`, `admin.directory.group`) granted to a read-only reporting or AI search connector.
- **P2 (Medium):**
  - Legacy broad scope that can be narrowed (`gmail.modify` -> `gmail.send`, `drive` -> `drive.file` or `drive.readonly`), or DWD integration that can move to **Tier A standard OAuth + Custom Admin Role** (no DWD).

Output a prioritized **DWD & Agent Risk Report** with a concrete replacement recommendation for every flagged Client ID.

---

## Workflow 3: Zero-Downtime Scope Narrowing & Key Rotation Plan

For each approved P0/P1 remediation, generate a step-by-step cutover runbook:
1. Create a **new** least-privilege Service Account or Internal OAuth client (with narrowed scopes or Custom Admin Role).
2. Test in a staging OU or against a synthetic test account.
3. Cut over the AI agent / MCP server / script to the new credential and monitor `reports_v1` (`token`) for 7 days.
4. Remove the legacy DWD Client ID from Admin Console and delete the old service account key in GCP IAM.

---

## Workflow 4: Scheduled Quarterly Governance Check

When scheduled quarterly (or monthly) in Antigravity or Gemini Enterprise:
1. Query `reports_v1` (`applicationName=admin`, event `ADD_DOMAIN_WIDE_DELEGATION` / `CHANGE_DOMAIN_WIDE_DELEGATION` / `AUTHORIZE_API_CLIENT_ACCESS`) for any new DWD grants added since the last run.
2. Query `reports_v1` (`applicationName=token`) to flag any Client ID with new high-risk scopes or Super Admin impersonation.
3. Send a concise governance digest to IT Security.
