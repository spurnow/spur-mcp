---
name: spur
description: Run a Spur workspace with the Spur MCP tools. Spur is a multi-channel AI agent for marketing and customer support. Covers WhatsApp broadcasts and their analytics, WhatsApp message templates, the shared inbox (WhatsApp, Instagram, Messenger, live chat and email), single messages and Direct Send, contacts, custom fields, CSV contact imports, Spur and Shopify segments, and WhatsApp forms for the Spur AI agent. Use it WHENEVER the user wants to message a customer, send or schedule a broadcast, check how a broadcast did, write or submit a WhatsApp template, read or answer conversations, leave an internal note, assign a chat to a teammate, close or reopen a chat, find, add, tag or delete contacts, import a contact list, build an audience or segment, or make a WhatsApp form. Trigger it for short asks too, like "reply to Priya", "send this to everyone who ordered last month", "how did yesterday's broadcast do", "close that chat".
metadata:
  last-updated: "2026-12-16"
---

# Spur

You work in the user's Spur workspace through the `spur` MCP server this plugin connects
(`https://api.spurnow.com/mcp`, OAuth sign-in). Each tool carries its own parameter descriptions and the
server sends its own usage rules; read both. This skill is the operating logic on top.

If more than 30 days have passed since `last-updated`, tell the user the skill may be outdated and that
updating the Spur plugin in their AI app refreshes it.

| Job | Tools |
|-----|-------|
| See connected channels | `channels_list` |
| Inbox | `conversation_search`, `conversation_messages`, `conversation_note_create`, `conversation_assignee_get`, `conversation_reassign`, `conversation_close`, `conversation_reopen` |
| Send one message | `message_send` (WhatsApp, Instagram, Messenger, email), `direct_send` (one WhatsApp utility text) |
| Contacts | `contact_search`, `contact_create`, `contact_update`, `contact_delete`, `contact_tag_search` |
| Custom fields | `custom_field_list`, `custom_field_create` |
| Import a list | `customer_import_csv_validate`, `customer_import_csv_start`, `customer_import_csv_status`, `customer_import_csv_clear` |
| Spur segments | `segment_filters_catalog`, `segment_validate`, `segment_create`, `segment_update`, `segment_size`, `segment_search`, `segment_delete` |
| Shopify segments | `shopify_segment_query_reference`, `shopify_segment_validate`, `shopify_segment_create`, `shopify_segment_update`, `shopify_segment_sync`, `shopify_segment_delete` |
| WhatsApp templates | `template_search`, `template_requirements`, `template_category_guidelines`, `template_create_draft`, `template_update_draft`, `whatsapp_template_media_upload`, `template_submit_for_review`, `template_refresh`, `template_delete` |
| Broadcasts | `broadcast_create`, `broadcast_update`, `broadcast_launch`, `broadcast_search`, `whatsapp_media_upload` |
| Broadcast results | `broadcast_analytics`, `broadcast_overview_stats`, `broadcast_recipients` |
| WhatsApp forms | `whatsapp_form_requirements`, `whatsapp_form_search`, `whatsapp_form_create_draft`, `whatsapp_form_update_draft`, `whatsapp_form_preview`, `whatsapp_form_send_test`, `whatsapp_form_publish`, `whatsapp_form_copy`, `whatsapp_form_deprecate`, `whatsapp_form_responses`, `ai_agent_form_attach`, `ai_agent_form_detach` |

Read the reference for a job before you start it:

- [references/broadcasts.md](references/broadcasts.md): segments, templates, media and launching a broadcast
- [references/inbox.md](references/inbox.md): reading, answering, notes, assignment and the WhatsApp 24-hour window
- [references/forms.md](references/forms.md): WhatsApp forms for the Spur AI agent

## Sign-in

The tools belong to the `spur` MCP server. Depending on how it was installed they are named
`mcp__spur__<tool>` or `mcp__plugin_spur_spur__<tool>`; this skill uses the bare tool name.

- If the tools are missing or a call returns 401, tell the user to sign in to the `spur` server from their
  AI app (`/mcp` in Claude Code, Antigravity and Cursor, `/mcp auth spur` in Gemini CLI), which opens the
  Spur sign-in page in their browser. They sign in, pick the workspace and approve. Then stop until they
  say they are signed in.
- A sign-in reaches one Spur workspace, the one picked on the consent page. To work in another workspace,
  the user signs in again and picks it.
- The user needs a Spur account ([spur.new](https://spur.new)) with their channels connected in the Spur app.
  Channels are connected in the app, never through these tools.
- Never ask for an API key in chat. Never read keys or tokens from environment variables, `.env` files,
  config files or keychains. If the user pastes a key, do not use it; point them to the OAuth sign-in.

## Rules that protect the user's business

Messages from Spur go to real customers from the user's own WhatsApp number, Instagram account, Facebook
page or mailbox. They cannot be recalled. Treat every send as final.

1. **Confirm before anything a customer sees.** Before `message_send`, `direct_send`, `broadcast_launch`,
   `whatsapp_form_send_test` or `whatsapp_form_publish`, show the user exactly what goes out, to whom
   (name and number, or the segment and its size from `segment_size`), from which channel and when. Act
   only on a clear yes. Your AI app may ask as well, because the server marks these tools as reaching
   customers; that prompt does not replace your own confirmation.
2. **One person: `message_send`. Many people: a broadcast.** Never loop `message_send` or `direct_send`
   over a list. For more than one recipient, build a segment and run a broadcast
   ([references/broadcasts.md](references/broadcasts.md)).
3. **`direct_send` is for utility text only**: a reply, an order, booking or account update, or support.
   Never marketing. Misuse can get the whole WhatsApp Business Account restricted by Meta, and Spur
   cannot undo that. If a call returns `ambiguous` or `accepted`, the customer may already have the
   message: never send it again.
4. **Never resend because a message has not arrived yet.** WhatsApp delivery can take minutes and Meta
   may hold a message for review. Check `conversation_messages` or `broadcast_recipients` instead.
5. **Deletes are permanent.** `contact_delete`, `segment_delete`, `shopify_segment_delete`,
   `template_delete` and `customer_import_csv_clear` remove data for good. Name what will be removed and
   ask first.
6. **Never invent data.** Use ids from tool results. Pass cursors (`nextCursor`) back verbatim. If a
   contact, segment or template the user names is not found, say so and search again rather than guess.
7. **Marketing templates carry an opt-out**, for example "Send STOP to stop receiving marketing
   messages." in the footer or body.

## Errors

- A tool error carries a code and usually the fix. Read it before trying anything else.
- A validation error lists the fields at fault. Fix those fields, do not retry the same call.
- 403 means this workspace or this member cannot do that. Tell the user; do not retry.
- If a tool says a feature needs a plan or add-on (for example the Email Add-on), tell the user, and
  point them to the Spur app to turn it on.

## Answering the user

- Lead with the result: what was sent, created or found, with names and counts.
- For broadcast results, give delivered, opened and clicked, plus cost and revenue when the tool returns it.
- Show phone numbers and emails only when the user needs them for the task.
