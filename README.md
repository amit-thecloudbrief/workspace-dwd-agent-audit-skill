# Google Workspace Domain-Wide Delegation & AI Agent Permission Audit (Open-Source Agent Skill)

**Audit Google Workspace Domain-Wide Delegation (DWD) Client IDs, service accounts, OAuth tokens, and AI agent or MCP connector permissions.** This open-source Agent Skill helps IT and security teams eliminate blanket `mail.google.com`, full `drive`, and Super Admin impersonation grants, find unused ghost DWD entries via Admin SDK Reports API logs, and execute zero-downtime least-privilege migrations.

Works with **Antigravity**, **Gemini Enterprise**, **Claude Code**, **Codex**, and **Gemini CLI**.

Web guide and full setup reference: [thecloudbrief.com/skills/dwd-agent-least-privilege-audit](https://thecloudbrief.com/skills/dwd-agent-least-privilege-audit)

---

## Why DWD & AI Agent Permissions Are a Critical Security Blind Spot

Domain-Wide Delegation lets a Google Cloud service account impersonate **any user in your Google Workspace domain** without user consent, including executives and Super Admins. **OAuth scopes limit only the type of data, never which users can be impersonated.** As organizations connect AI agents, MCP servers, and internal automation scripts to Workspace, teams frequently grant blanket scopes (`https://mail.google.com/`, full `drive`, full `admin.directory.user`), keep static JSON keys, and mix DWD service accounts into shared GCP projects where `iam.serviceAccountTokenCreator` or `iam.serviceAccountKeyAdmin` creates domain-wide risk.

This skill turns a messy manual spreadsheet exercise into a structured, repeatable least-privilege audit with a safe zero-downtime cutover plan.

---

## What This Skill Audits and Produces

| Audit Check | Data Source / API | Risk Caught |
| :--- | :--- | :--- |
| Full DWD Client ID & scope inventory | Admin Console DWD table -> `dwd-inventory.csv` | Unowned or undocumented DWD grants |
| 90-day live token & impersonation activity | Admin SDK Reports API (`applicationName=token`) | Unused "ghost" DWD Client IDs safe to delete |
| Over-broad OAuth scope detection | `references/scope-risk-matrix.md` | Blanket `mail.google.com`, full `drive`, write scopes on read-only agents |
| Super Admin impersonation check | Directory API `users.get` (`isAdmin`) + Reports API | Agents impersonating Super Admins instead of Custom Admin Roles |
| DWD configuration change monitoring | Admin SDK Reports API (`applicationName=admin`) | Unauthorized new DWD grants added between audits |
| Stale service account key detection | `gcloud iam service-accounts keys list` | User-managed JSON keys older than 90 days |
| Zero-downtime least-privilege cutover plan | Generated runbook | Step-by-step migration to narrow scopes or non-DWD OAuth |

---

## 10-Minute Quickstart

1. **Export your DWD table:** Open **Google Admin Console > Security > Access and data control > API controls > Manage Domain-Wide Delegation**, copy your Client IDs and scopes into [templates/dwd-inventory.example.csv](templates/dwd-inventory.example.csv) (never include private keys or secrets).
2. **Configure policy thresholds:** Copy [templates/dwd-audit-policy.example.yaml](templates/dwd-audit-policy.example.yaml) to `dwd-audit-policy.yaml`.
3. **Run the audit:**
   > "Use the `dwd-and-agent-least-privilege-audit` skill to score `dwd-inventory.csv`, cross-check 90-day token activity via Admin SDK Reports API, and produce a zero-downtime least-privilege migration plan."
4. **Schedule ongoing monitoring:** Follow [references/auth-and-migration.md](references/auth-and-migration.md) to alert IT Security whenever a new DWD grant is added in Admin Console.

---

## Frequently Asked Questions (FAQ)

### Is there a Google Admin SDK API to list all Domain-Wide Delegation Client IDs?
No. Google Workspace does not currently provide a public Admin SDK endpoint that reads the DWD allowlist table directly. That is why this skill combines a quick copy/export from Admin Console (`Manage Domain-Wide Delegation`) with live Admin SDK Reports API (`token` and `admin`) audit logs to verify real usage.

### Can an AI agent or MCP server administer Google Workspace without Domain-Wide Delegation?
Yes. For most Workspace admin workflows (user lifecycle, groups, Data Transfer, licensing, reports, Shared Drives), an **Internal OAuth 2.0 client** authenticated as a dedicated **Custom Admin Role** eliminates DWD completely. Interactive AI tools should use 3-legged user-delegated OAuth 2.1 + PKCE instead of DWD.

### Do Domain-Wide Delegation OAuth scopes limit which users a service account can impersonate?
No. OAuth scopes restrict only the type of data (for example Gmail vs Drive), never which users can be impersonated. Keep DWD service accounts in isolated GCP projects with strict limits on `iam.serviceAccountTokenCreator` and `iam.serviceAccountKeyAdmin`, and prefer Workload Identity Federation over static JSON keys.

### What is the safest way to narrow scopes on a live DWD integration without downtime?
Never edit a production DWD Client ID in place first. Create a second service account with narrowed scopes, authorize its Client ID in Admin Console, test it on a staging account, cut over the workload, monitor `token` logs for 7 days, and only then remove the old Client ID and delete its GCP key.

---

## Package Contents

- [SKILL.md](SKILL.md): Core audit, scoring, migration, and scheduled governance workflows.
- [references/scope-risk-matrix.md](references/scope-risk-matrix.md): High-risk Workspace scopes and their narrowest replacements.
- [references/auth-and-migration.md](references/auth-and-migration.md): Reports API queries, GCP key age check, and Antigravity / Gemini Enterprise scheduler configs.
- [templates/dwd-inventory.example.csv](templates/dwd-inventory.example.csv): Importable DWD inventory template.
- [templates/dwd-audit-policy.example.yaml](templates/dwd-audit-policy.example.yaml): Policy thresholds and forbidden-scope rules.

## License

MIT License. Built for Google Workspace administrators.
