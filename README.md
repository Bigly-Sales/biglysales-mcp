<p align="center">
  <img src="assets/logo.png" alt="BiglySales" width="96" height="96">
</p>

# BiglySales MCP Server

Connect Claude, ChatGPT or any MCP client to your [BiglySales](https://biglysales.com) workspace and configure and run the AI sales assistant that calls and texts your leads, by chatting instead of clicking through settings.

This is a hosted (remote) MCP server. There is nothing to install or run. This repository holds the public listing, connection details and registry metadata; the server itself runs at BiglySales.

| | |
|---|---|
| **Server URL** | `https://app.biglysales.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (sign in with your BiglySales account), or a workspace access token |
| **Documentation** | [docs.biglysales.com/mcp](https://docs.biglysales.com/mcp) |

## What you can do

- Review and change AI settings such as timezone, guard rails and whether AI is enabled.
- Edit the company variables, intros, opening messages and qualifying questions your assistant uses, with a built-in prompt-writing guide.
- Give your assistant a memory of earlier calls and meetings with the same contact, so it does not ask again what the contact already answered.
- Switch the voice assistant's LLM, voice or speech-to-text model and tune its prompt.
- Manage the SMS agents that answer inbound texts.
- Set up follow-up sequences, first-day follow-ups and working hours.
- Manage outbound webhooks, AI tool settings and Web Calling (embed snippet and allowed domains).
- Set up booking calendars, availability and blocked time for appointments your AI books.
- Import a contact list into your CRM from a CSV or Excel file you provide.
- Review call history, results and transcripts and lead statistics, and export call history to a spreadsheet.
- Run a readiness check before calling, then start, schedule or cancel AI call and voicemail blasts to contacts you choose.
- Buy BiglyTelephony phone numbers, register 10DLC brands and campaigns, and complete business verification.
- Preview the exact context your assistant will use on a call, without placing one.

It does not change your subscription plan, and it does not send one-off texts or emails.

### Safe by design

- Changes are shown to you as a preview first and are only applied after you confirm them. Deleting, cancelling a scheduled blast and other one-step actions have no preview, but still need your explicit confirmation.
- Actions that contact people or cost money (blasts and phone number purchases) show the audience or the order in the preview, with the estimated cost for blasts, and need their own confirmation. Every blast needs at least one audience filter (tags, location, job title, company or chosen contacts), reaches only the primary phone of the matching contacts, and is refused if it would reach more contacts than your workspace's limit.
- Credentials and API keys are entered in the BiglySales app, never in chat. Stored ones always come back masked.
- Credit data is never shown.
- A memory preview for a contact shows what the assistant would be told about that contact's earlier calls and meetings, so it needs permission to view contacts and each use is audited. Card numbers, security codes and credit scores written in digits are masked.
- Each connection is tied to you and to one workspace, and every change is audited.

## Requirements

- A BiglySales workspace with MCP access enabled. If it isn't enabled for your account, contact [support](https://biglysales.com/contact/).
- A role that includes MCP access. Owners and admins have it by default.

## Connect

Full step-by-step instructions are at [docs.biglysales.com/mcp/connect](https://docs.biglysales.com/mcp/connect).

### Claude (web, desktop and mobile)

1. In Claude, open **Customize › Connectors › Add custom connector**.
2. Name: `BiglySales`, Remote MCP server URL: `https://app.biglysales.com/mcp`.
3. Click **Connect**, sign in to BiglySales, pick a workspace and click **Allow**.

Claude Team and Enterprise Owners can add the connector for the whole organization.

### ChatGPT

Install **BiglySales** from the ChatGPT plugin directory, or add a custom MCP server with the URL `https://app.biglysales.com/mcp` and Authentication set to **OAuth** (leave client ID and secret empty), then sign in and allow access.

### Claude Code, Codex, Cursor, VS Code, Windsurf, Gemini CLI and other clients

These clients connect with a workspace access token:

1. In BiglySales, open the MCP setup screen and generate an access token. It is shown only once; treat it like a password.
2. Copy your workspace's MCP URL from the same screen. It ends in `/api/v2/mcp`.
3. Add the server to your client with the header `Authorization: Bearer <token>`.

The setup screen generates the exact snippet for each client. For example, Claude Code:

```bash
claude mcp add biglysales --transport http <your-workspace-mcp-url> --header "Authorization: Bearer <token>"
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "biglysales": {
      "url": "<your-workspace-mcp-url>",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

You can revoke a token, or disconnect an OAuth app, at any time from the BiglySales app.

## Tools

Each area has a read tool and an update tool. Update tools work in two steps: `preview_update` shows the change, and `apply_update` saves it only after you confirm.

| Tool | Title | Type |
|---|---|---|
| `tenant_ai_onboarding_guide` | Get onboarding guide | Read-only |
| `tenant_ai_prompting_guide` | Get prompting guide file | Read-only |
| `tenant_ai_settings` | Read AI settings | Read-only |
| `tenant_ai_settings_update` | Update AI settings | Write |
| `tenant_ai_company_variables` | Read company variables | Read-only |
| `tenant_ai_company_variables_update` | Update company variables | Write |
| `tenant_ai_intros` | Read AI intros | Read-only |
| `tenant_ai_intros_update` | Update AI intros | Write |
| `tenant_ai_memories` | Read memories and preview one for a contact | Read-only |
| `tenant_ai_memories_update` | Create, update or delete memories | Write |
| `tenant_ai_voice_prompt` | Read voice assistant | Read-only |
| `tenant_ai_voice_prompt_update` | Update voice assistant | Write |
| `tenant_ai_sms_agents` | Read SMS agents | Read-only |
| `tenant_ai_sms_agents_update` | Update SMS agents | Write |
| `tenant_ai_followup` | Read followup sequence | Read-only |
| `tenant_ai_followup_update` | Update followup sequence | Write |
| `tenant_ai_first_day_followup` | Read first-day followup | Read-only |
| `tenant_ai_first_day_followup_update` | Update first-day followup | Write |
| `tenant_ai_webhooks` | Read webhooks | Read-only |
| `tenant_ai_webhooks_update` | Update webhooks | Write |
| `tenant_ai_tools_configuration` | Read AI tool settings | Read-only |
| `tenant_ai_tools_configuration_update` | Update AI tool settings | Write |
| `tenant_ai_web_call` | Read web calling settings | Read-only |
| `tenant_ai_web_call_update` | Update web calling settings | Write |
| `tenant_ai_call_context_preview` | Preview AI call context | Read-only |
| `tenant_ai_call_history` | Call history, results and transcripts | Read-only |
| `tenant_ai_call_history_export` | Export call history to a file | Write (queues an export, changes no data) |
| `tenant_ai_leads_statistics` | Leads statistics (Statistics → Leads screen) | Read-only |
| `tenant_ai_readiness_check` | Check AI readiness | Read-only |
| `tenant_availability` | Read availability | Read-only |
| `tenant_availability_update` | Update availability | Write |
| `crm_list_import` | Check a contact list import | Read-only |
| `crm_list_import_update` | Import a contact list | Write |
| `tenant_blasts` | Read call and voicemail blasts | Read-only |
| `tenant_blasts_update` | Start or schedule call and voicemail blasts | Write (contacts people) |
| `tenant_ai_sinch_numbers` | Read BiglyTelephony numbers | Read-only |
| `tenant_ai_sinch_numbers_update` | Buy BiglyTelephony numbers | Write (billed) |
| `tenant_ai_sinch_10dlc` | Read Sinch 10DLC registrations | Read-only |
| `tenant_ai_sinch_10dlc_update` | Register Sinch 10DLC brands and campaigns | Write |
| `tenant_ai_business_verification` | Read business verification | Read-only |
| `tenant_ai_business_verification_update` | Fill in and submit business verification | Write |

The server also provides guided prompts (onboarding, working hours, follow-up sequences, voice and model changes, SMS agents, diagnosing blocked calls, reviewing call history, setting up booking calendars) and reference resources (settings, placeholders, models, prompt-writing guide).

## Memory of earlier calls

A memory tells the assistant what happened on earlier calls with the same contact and which meetings they have. It is added to the end of the prompt on outbound and inbound phone calls. Web calls never get it, because the visitor's phone or email is not verified.

To set it up:

1. Create a memory with `tenant_ai_memories_update`. Only a name is required; the rest starts from the defaults below.
2. Check it on a real contact with `tenant_ai_memories` (`preview_contact`): it returns the exact text the assistant would get and why each call or meeting is used or skipped.
3. Attach it to an intro: set `ai_memory_id` with `tenant_ai_intros_update`. An intro without a memory gets nothing added.

| Setting | What it does | Default |
|---|---|---|
| `calls_count` | How many recent calls to use (1 to 5) | 3 |
| `max_age_days` | Ignore calls older than this (1 to 365 days) | 90 |
| `answered_only` | Use only calls a person answered | on |
| `memory_text` | Written once. Places the lists with `{calls}` and `{meetings}` | see below |
| `call_text` | Written once per call | see below |
| `meeting_text` | Written once per meeting | see below |
| `memory_text_inbound`, `call_text_inbound`, `meeting_text_inbound` | Different wording for inbound calls. Empty means the same as outbound | empty |

Variables:

| Text | Variables |
|---|---|
| `memory_text` | `{calls}`, `{meetings}` |
| `call_text` | `{call_date}`, `{days_ago}`, `{duration}`, `{tag}`, `{summary}`, `{qna}`, `{transcript}` |
| `meeting_text` | `{meeting_title}`, `{meeting_date}`, `{meeting_duration}`, `{meeting_status}`, `{meeting_assigned_to}` |

`{qna}` is one `Q: … A: …` line per answered question. `{transcript}` is filled for the newest call only. `{meetings}` lists up to 3 meetings: the upcoming ones first, then the latest past ones inside `max_age_days`. A list with nothing in it is left out together with its label line, and a contact with nothing to tell gets no memory at all.

The default texts:

```
## Earlier calls and meetings with this contact
Do not ask again what they already answered on an earlier call. Do not read this section aloud.

{calls}

Meetings with this contact:
{meetings}

If the contact corrects something from an earlier call, use the new answer.
```

```
Call on {call_date} ({days_ago} days ago, {duration}). Tag: {tag}.
Summary: {summary}
Questions and answers:
{qna}
```

```
"{meeting_title}" on {meeting_date} ({meeting_duration}) with {meeting_assigned_to}. Status: {meeting_status}.
```

Changing a memory changes it for every intro that uses it, and deleting one puts those intros back to no memory; the preview names them first.

## Example prompts

- "Show me my AI assistant's current settings."
- "Change my follow-up working hours to 9am–5pm Eastern, Monday to Friday."
- "Preview what my AI will say on a web call."
- "Create a memory of the last 3 answered calls and attach it to my outbound intro."
- "Show me what my AI would remember about this contact on an inbound call."
- "Summarize my AI calls from this week."
- "Is my workspace ready to start a call blast?"

## Support, privacy and terms

- Support: [biglysales.com/contact](https://biglysales.com/contact/) or support@biglysales.com
- Privacy policy: [biglysales.com/privacy-policy](https://biglysales.com/privacy-policy/)
- Terms of use: [biglysales.com/terms-of-use](https://biglysales.com/terms-of-use/)
