# Spur plugin for Hermes Agent

Spur is a multi-channel AI agent for marketing and customer support. This plugin lets Hermes Agent work in your Spur workspace: send WhatsApp broadcasts to the right segment, write and submit WhatsApp templates, read and answer conversations across WhatsApp, Instagram, Messenger, live chat and email, manage contacts and segments (Spur and Shopify), import contacts from a CSV file, build WhatsApp forms for your Spur AI agent, and see how every broadcast did.

## What this folder is

This folder is the Hermes Agent package: `plugin.json`, `mcp.json` and one skill in [`skills/spur/`](./skills/spur). The rest of the repo holds the Antigravity and Gemini CLI versions. It connects to Spur's hosted MCP server at `https://api.spurnow.com/mcp` and signs in with OAuth in your browser. The skill only calls MCP tools. The package ships no code and no scripts.

## Install

You need Hermes Agent 1.0 or newer and a Spur account ([spur.new](https://spur.new)) with your channels connected in the Spur app.

From the Hermes plugin catalog:

```bash
hermes plugins install spur
hermes plugins enable spur
```

Or straight from GitHub:

```bash
hermes plugins install spurnow/spur-mcp/hermes --no-enable
hermes plugins enable spur
```

Then sign in:

```bash
hermes mcp login spur
```

Your browser opens the Spur sign-in page. Sign in, pick the workspace Hermes should work in, and approve. Hermes keeps the token and refreshes it, so you sign in once. You can also sign in or out from the `/mcp` picker. If the tools don't show up after you sign in, run `/reload-mcp`.

One sign-in reaches one Spur workspace. To switch workspaces, sign in again and pick the other one.

### Before you install

- Every tool call goes to `api.spurnow.com` and acts on the Spur workspace you picked, with the same reach as an API key for that workspace. The server decides the tool set at runtime, so the pinned commit doesn't cover it.
- `plugin.json` marks the server `untrusted`, so Hermes asks you to approve each Spur tool before it runs, read-only ones included, and keeps the approval for that session. Because every tool needs an approval, Spur tools don't run in cron jobs or other unattended runs.
- Messages and broadcasts go to real customers from your own WhatsApp number, Instagram account, Facebook page or mailbox, and cannot be recalled. WhatsApp template and conversation charges from Meta apply as they do in the Spur app.
- `mcp.json` declares a Streamable HTTP server, so Hermes' own MCP client connects and signs in. Nothing is downloaded or run, and Hermes stores the OAuth token.
- The package ships no code of its own, reads no other files, environment variables or credentials, and sends no telemetry.

### Without a browser

On a server without a browser, skip the plugin and add the server to `~/.hermes/config.yaml` with a workspace API key from the Spur app (Settings, then API docs):

```yaml
mcp_servers:
  spur:
    url: "https://api.spurnow.com/mcp"
    trust: untrusted
    headers:
      Authorization: "Bearer ${SPUR_API_KEY}"
```

Keep the `trust: untrusted` line. The plugin sets it for you, but this manual setup doesn't use the plugin. It makes Hermes ask you to approve each Spur tool before it runs, read-only ones included. Where nobody can answer, such as a cron job, a tool you haven't already approved is refused. Without it, Hermes trusts the server fully and can send messages to customers and delete contacts without asking.

Put `SPUR_API_KEY=...` in `~/.hermes/.env`. The key works like a password for your workspace, so don't paste it into a chat.

## Example prompts

Name Spur in your first request, so Hermes knows which app you mean. After that, short requests work.

- "In Spur, show me unread WhatsApp conversations from today and draft replies for each."
- "Reply to Priya's last message: her order ships tomorrow. Then close the chat."
- "Leave a note on this conversation that the refund was approved."
- "Make a segment of everyone who ordered in the last 90 days but not in the last 30, and tell me how many people are in it."
- "Write a WhatsApp template for our weekend sale with an image header, and submit it to Meta."
- "Send the weekend sale template to that segment on Saturday at 10am."
- "How did yesterday's broadcast do? Who clicked?"
- "Import contacts.csv and tag them, then send them our welcome template."
- "Build a WhatsApp form to book a table: date, time and party size. Attach it to our AI agent for booking requests."
- "Find the contact with phone +91 98xxxxxx10 and add the VIP tag."

## Tools

63 tools. Hermes asks you before each one, as described above. "Changes things" marks the tools that send messages or create, change or delete something in your workspace.

| Area | Tools | Changes things |
| --- | --- | --- |
| Channels | `channels_list` | No |
| Inbox | `conversation_search`, `conversation_messages`, `conversation_assignee_get` | No |
| Inbox | `conversation_note_create`, `conversation_reassign`, `conversation_close`, `conversation_reopen` | Yes |
| Messages | `message_send`, `direct_send`, `whatsapp_media_upload` | Yes |
| Contacts | `contact_search`, `contact_tag_search`, `custom_field_list` | No |
| Contacts | `contact_create`, `contact_update`, `contact_delete`, `custom_field_create` | Yes |
| CSV import | `customer_import_csv_status` | No |
| CSV import | `customer_import_csv_validate`, `customer_import_csv_start`, `customer_import_csv_clear` | Yes |
| Spur segments | `segment_filters_catalog`, `segment_search`, `segment_validate`, `segment_size` | No |
| Spur segments | `segment_create`, `segment_update`, `segment_delete` | Yes |
| Shopify segments | `shopify_segment_query_reference`, `shopify_segment_validate` | No |
| Shopify segments | `shopify_segment_create`, `shopify_segment_update`, `shopify_segment_delete`, `shopify_segment_sync` | Yes |
| Templates | `template_search`, `template_requirements`, `template_category_guidelines` | No |
| Templates | `template_create_draft`, `template_update_draft`, `whatsapp_template_media_upload`, `template_submit_for_review`, `template_refresh`, `template_delete` | Yes |
| Broadcasts | `broadcast_search`, `broadcast_analytics`, `broadcast_overview_stats`, `broadcast_recipients` | No |
| Broadcasts | `broadcast_create`, `broadcast_update`, `broadcast_launch` | Yes |
| WhatsApp forms | `whatsapp_form_requirements`, `whatsapp_form_search`, `whatsapp_form_preview`, `whatsapp_form_responses` | No |
| WhatsApp forms | `whatsapp_form_create_draft`, `whatsapp_form_update_draft`, `whatsapp_form_send_test`, `whatsapp_form_publish`, `whatsapp_form_copy`, `whatsapp_form_deprecate`, `ai_agent_form_attach`, `ai_agent_form_detach` | Yes |

## Links

- Spur MCP quickstart: [spurnow.com/mcp/quickstart](https://www.spurnow.com/mcp/quickstart)
- Spur: [spurnow.com](https://www.spurnow.com)
- Start a 14-day free trial, no credit card needed: [spur.new](https://spur.new)

