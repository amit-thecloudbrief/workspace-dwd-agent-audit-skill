# Google Workspace OAuth Scope Risk Matrix

Use this matrix to score every Domain-Wide Delegation (DWD) Client ID and AI agent / MCP connector.

| High-Risk Scope Granted | Why It Is Dangerous | Narrowest Safe Replacement |
| :--- | :--- | :--- |
| `https://mail.google.com/` | Full read, write, send, and permanent delete across every employee mailbox. | `gmail.send` (notifications), `gmail.settings.basic` (OOO), `gmail.readonly` (read-only search), or `gmail.metadata` (headers only). |
| `https://www.googleapis.com/auth/drive` | Full read, write, share, and delete across every file in My Drive and Shared Drives. | `drive.file` (only app-created/opened files), `drive.readonly` (audit/search), or `drive.metadata.readonly` (metadata-only audits). |
| `https://www.googleapis.com/auth/admin.directory.user` | Can reset passwords, suspend, or delete any non-Super-Admin user. | `admin.directory.user.readonly` (sync/lookup), or move off DWD to a Custom Admin Role with OAuth 2.0. |
| `https://www.googleapis.com/auth/admin.directory.group` | Can add external members to internal security groups. | `admin.directory.group.readonly` for reporting; Custom Admin Role OAuth for writes. |
| `https://www.googleapis.com/auth/calendar` | Full read/write across every executive and board calendar. | `calendar.events.readonly` or `calendar.freebusy` (scheduling assistants). |
| `https://www.googleapis.com/auth/ediscovery` | Full Google Vault read/export/hold management across the entire domain. | `ediscovery.readonly` (hold verification only); never grant write Vault scopes to general AI agents. |
| `https://www.googleapis.com/auth/spreadsheets` | Read/write every Google Sheet the impersonated user can access. | `drive.file` (restricts access only to Sheets explicitly created or shared with the app) or a dedicated bot account without DWD. |

---

## Non-DWD Alternatives for AI Agents & MCP Servers

Before approving DWD for any new AI agent or MCP server, verify whether one of these safer patterns works:
1. **Dedicated Bot User + Standard OAuth:** Share only the specific Google Sheet or Shared Drive with `agent-bot@example.com`. Zero DWD needed.
2. **Custom Admin Role + Internal OAuth (Tier A):** For IT admin automations (Directory, Data Transfer, Licensing, Reports), grant a scoped Custom Admin Role to an IT service identity instead of DWD.
3. **User-Delegated OAuth (OAuth 2.1 + PKCE):** For interactive AI assistants, authenticate as the signed-in human user so Workspace enforces their exact permissions automatically.
