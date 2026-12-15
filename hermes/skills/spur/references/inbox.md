# Inbox

Spur's inbox holds conversations from WhatsApp, Instagram, Messenger, live chat and email in one list.

## Reading

- `conversation_search` lists conversations, newest activity first. Filter by `channelType`
  (`whatsapp`, `instagram`, `facebook`, `live_chat`, `email`), unread, `OPEN` or `CLOSED`, and contact
  name or phone.
- `conversation_messages` with a `conversationId` from that search returns the history, paginated.
- Pass ids verbatim: chat ids are numbers, email thread ids are strings like `eml_123`.
- Pass `nextCursor` back as it came. Never build or edit a cursor.
- Email bodies are long. Ask for `includeHtml: true` only when the HTML itself is needed.

## Answering

- Read the conversation first, then draft the reply and show it to the user before sending.
- `message_send` sends one message to one contact on `whatsapp`, `instagram`, `facebook` (Messenger) or
  `email`. Its result says how it went out (`deliveryPath`).
- **WhatsApp 24-hour window.** A plain WhatsApp text only goes through within 24 hours of the customer's
  last message. Outside it, `message_send` refuses unless `options.fallback` is `magic_message`, which
  sends the text as an image inside a utility template. Say this to the user before using the fallback.
  For marketing outside the window, use an approved template.
- **Email.** To reply in a thread, set `options.conversationId` to the `eml_` id and leave out `to`. To
  start a thread, pass `to` and `content.subject`. Content is `{ subject, text, html }`. Up to 20 cc and
  20 bcc. No attachments. With several mailboxes, `options.from` picks one (`channels_list` with
  `channelType: "email"` lists them).
- `direct_send` sends one plain utility WhatsApp text through Meta Direct Send. Utility only (replies,
  orders, bookings, account updates, support), never marketing. If the error carries
  `raw.directSend.unavailable`, nothing was sent and the error says why. If it carries `ambiguous` or
  `accepted`, the customer may have it already: never send again.

## Assignment

- `conversation_assignee_get` shows which teammate a chat, group or email thread is assigned to. `null`
  means nobody.
- `conversation_reassign` assigns it to a teammate by their Spur user id. Spur has no tool that lists
  teammates, so use an id from an earlier result (for example `assignedAgent.id` on another
  conversation). Never guess an id.
- Reassigning a closed chat or group reopens it, and assigning a person pauses the AI agent on that chat.
  Tell the user both before you do it.

## Housekeeping

- `conversation_note_create` adds an internal note. Customers never see notes; teammates do.
- `conversation_close` when a conversation needs no more attention; `conversation_reopen` to open it
  again. Both report `changed: false` when it already had that status.
- Before closing several conversations at once, list them for the user and ask.
