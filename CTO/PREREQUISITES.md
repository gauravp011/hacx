# Meeting Analyzer POC — Prerequisites

**Scope of this POC:** when a Teams meeting's transcript becomes available, an Azure Function picks it up automatically, works out whether any action items need to be taken, and stores a summary, decisions and an action-item list.
**Out of scope for now:** the Teams left-rail tab, the bot and approval cards, and Jira ticket creation (see section 9).

**Who does what:** **[Admin]** = Microsoft 365 / Entra / Teams admin task · **[Dev]** = developer task

---

## 1. Microsoft 365 / Teams tenant

| # | Item | Who | Notes |
|---|------|-----|-------|
| 1.1 | Work or school Microsoft 365 tenant | Admin | Personal or free Teams accounts won't work; they have no transcription and no Graph app permissions. |
| 1.2 | **2–3 internal test users who will organise meetings** | Admin | Each needs a licence that includes Teams transcription: Microsoft 365 Business Basic / Standard / Premium, or Office/Microsoft 365 E3 / E5. **No Copilot or Teams Premium licence is needed.** |
| 1.3 | 1 external test account (e.g. a Gmail or Outlook.com address) | Dev | Plays the "client". External attendees need **no** licence. |
| 1.4 | Teams meeting policy allows transcription | Admin | Teams admin center → Meetings → Meeting policies → *Transcription = On* for the test users. PowerShell: `Set-CsTeamsMeetingPolicy -Identity Global -AllowTranscription $true` |
| 1.5 | Transcription switched on in every test meeting | Users | Start it manually in the meeting, or use the meeting option to record and transcribe automatically where your tenant has it. **No transcript = nothing to analyse.** |
| 1.6 | Meetings are **organised by a user in your tenant** | — | Transcripts are stored in the organiser's tenant. Meetings that a client organises in their own tenant can't be read. |
| 1.7 | Scheduled (calendar) meetings for testing | — | Start with normal scheduled meetings. Channel meetings and "Meet now" calls behave differently; test them later. |
| 1.8 | **Graph API access to transcripts is not disabled** for the tenant | Admin | A tenant admin can turn off Graph access to meeting transcripts. If it's off, creating or renewing a transcript subscription fails with `403` and inner error `GraphAccessToTranscriptsDisabled`. Ask your Teams admin to confirm it's allowed. |

## 2. Entra ID (Azure AD) app registration

| # | Item | Who | Notes |
|---|------|-----|-------|
| 2.1 | App registration, **single tenant** | Admin/Dev | Name e.g. `meeting-analyzer-poc`. Note the **Tenant ID** and **Client (application) ID**. |
| 2.2 | Client secret (or certificate) | Dev | Store it in Key Vault, never in code. A certificate is preferred for production. |
| 2.3 | Microsoft Graph **Application** permissions | Admin | `OnlineMeetingTranscript.Read.All` — read transcripts · `OnlineMeetings.Read.All` — read meeting subject and participants · `User.Read.All` — resolve organiser email → user ID |
| 2.4 | Optional: `Mail.Send` (Application) | Admin | Only if you want email alerts. It lets the app send as any mailbox, so restrict it to one sender mailbox with an Exchange application access policy / RBAC for Applications. Disabled by default in the code. |
| 2.5 | **Grant admin consent** for the permissions above | Admin | Entra → App registrations → API permissions → *Grant admin consent*. |
| 2.6 | **Teams application access policy** | Admin | Required for app-only access to `/users/{id}/onlineMeetings/...`. Run `scripts/setup-access-policy.ps1` (uses the `MicrosoftTeams` PowerShell module). Grant it to the POC organisers only, or globally. Changes can take a while to apply (allow ~30 min). |

## 3. Azure resources

| # | Item | Notes |
|---|------|-------|
| 3.1 | Azure subscription + resource group | e.g. `rg-meeting-analyzer-poc`, region **Central India** (or wherever your data should live). |
| 3.2 | **Function App** — Python 3.11, Linux, Flex Consumption or Consumption plan | Hosts the webhook, processor, renewer and admin endpoints. It gives you the public HTTPS URL that Graph needs. |
| 3.3 | **Storage account** | Used for: the Functions runtime (`AzureWebJobsStorage`), the **queue** `transcripts-to-process`, the **blob** container `transcripts` (raw VTT + full JSON results) and the **tables** `meetingresults` and `graphsubscriptions`. |
| 3.4 | **Key Vault** | Client secret, `GRAPH_CLIENT_STATE` secret, LLM key. Reference them from Function App settings (`@Microsoft.KeyVault(...)`). |
| 3.5 | **Application Insights** | Logs and failure tracing. It's created with the Function App. |
| 3.6 | Managed identity on the Function App (recommended) | Gives it access to Key Vault. Graph still uses the app registration in section 2. |

**Trigger mode** (setting `TRIGGER_MODE`):
- `polling` (**easiest first run**) — a timer checks each registered organiser for new transcripts every 10 minutes. No public webhook, so you can run it locally without a tunnel.
- `webhook` — Graph change notifications call the Function. This needs a public HTTPS URL (the Function App, or a dev tunnel locally). Subscriptions last at most **3 days** and need a lifecycle URL; the code handles both and renews every 12 hours.
- `both` — webhook for speed, with polling as a safety net for missed notifications. **Recommended once the webhook works.**

## 4. LLM (pick one)

| Option | What you need |
|--------|---------------|
| **Azure OpenAI** | An Azure OpenAI resource, a **chat model deployment** (a current GPT model with JSON output), the endpoint URL, the API key and the deployment name. Keeps data inside your Azure tenant and region. |
| **Anthropic Claude API** | An API key from console.anthropic.com and a model name (e.g. `claude-sonnet-5-5`). |

**Rough sizing:** a 1-hour meeting is about 15–20k input tokens plus 1–3k output tokens per analysis, so a few cents to some tens of cents per meeting depending on the model.

## 5. Developer machine

- Python **3.11**
- **Azure Functions Core Tools v4** (`func`)
- **Azure CLI** (`az login`)
- **Azurite** (local storage emulator), from npm or the VS Code extension
- **VS Code** + Azure Functions extension + Python extension
- **PowerShell 7** + `MicrosoftTeams` module (`Install-Module MicrosoftTeams`)
- **Dev Tunnels CLI** (`devtunnel`) or **ngrok**, so Graph can reach your local webhook over HTTPS
- Git

## 6. Test data and scenarios

- [ ] Record 3–5 short test meetings (10–20 min) with transcription on, organised by the POC users, with the external "client" account joining.
- [ ] Script some realistic lines, e.g.:
  - *"Can you raise a Jira ticket for the login timeout and assign it to Rahul?"* → should become a `jira_ticket` item
  - *"Priya will send the revised estimate by Friday."* → should become a `task` with owner and due date
  - *"Let's catch up next week on pricing."* → should become a `follow_up`
  - A meeting with **no** actions → `has_actions = false`
- [ ] Download each `.vtt` (Meeting → Recap → Transcript → Download). You can test analysis through the manual `/api/analyze` endpoint before Graph is wired up.

## 7. Security and compliance checklist

- [ ] Participants know the meeting is transcribed and analysed (Teams shows a transcription banner; mention the AI processing in your client communication too).
- [ ] Secrets live only in Key Vault or local `local.settings.json` (git-ignored).
- [ ] Webhook endpoints check `clientState`; admin endpoints use **function keys**.
- [ ] A retention period is agreed for raw transcripts in Blob (e.g. 30–90 days, via a lifecycle rule).
- [ ] LLM data processing terms and region are acceptable for client data (consider India's DPDP Act).
- [ ] Permissions are scoped: the access policy is granted to POC organisers only, not globally.

## 8. Values to collect before you start

| Setting | Example / where to get it |
|---------|---------------------------|
| `TENANT_ID` | Entra → Overview |
| `CLIENT_ID` | App registration → Overview |
| `CLIENT_SECRET` | App registration → Certificates & secrets |
| `GRAPH_CLIENT_STATE` | Any random string of 32+ characters you generate |
| `PUBLIC_BASE_URL` | `https://<functionapp>.azurewebsites.net` (or your dev tunnel URL) |
| POC organiser emails | e.g. `stanley@yourtenant.com` |
| `TRIGGER_MODE` | `polling`, `webhook` or `both` |
| `LLM_PROVIDER` | `azure_openai` or `anthropic` |
| `AZURE_OPENAI_ENDPOINT` / `AZURE_OPENAI_API_KEY` / `AZURE_OPENAI_DEPLOYMENT` | Azure OpenAI resource |
| `ANTHROPIC_API_KEY` / `ANTHROPIC_MODEL` | Anthropic console |
| `AzureWebJobsStorage` | Storage account connection string (`UseDevelopmentStorage=true` locally) |

## 9. Later phases (not needed for this POC)

| Phase | Extra prerequisites |
|-------|---------------------|
| Teams left-rail tab | Custom app upload enabled in Teams admin center; app package (manifest + 2 icons); HTTPS host for the tab page; Entra SSO for the tab |
| Bot + approval cards | Azure Bot resource (single tenant); bot added to the app manifest |
| Jira ticket creation | Jira Cloud site (Free plan is fine), project key, and either an API token for a service account or OAuth 2.0 (3LO) / the Atlassian Rovo MCP server for per-user tokens |
| Tenant-wide rollout | Tenant-level transcript subscription, access policy applied globally, security review |

---

### Quick readiness checklist

- [ ] 1.2 Organisers licensed · [ ] 1.4 Transcription policy on
- [ ] 2.1–2.5 App registered, permissions consented · [ ] 2.6 Access policy granted
- [ ] 3.2–3.5 Function App, Storage, Key Vault, App Insights created
- [ ] 4 LLM endpoint and key ready
- [ ] 5 Dev tools installed
- [ ] 6 At least 3 test transcripts recorded
