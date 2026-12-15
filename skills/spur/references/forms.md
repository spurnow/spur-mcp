# WhatsApp forms

A WhatsApp form lets a customer tap answers inside WhatsApp instead of typing, for example to book a
table, choose a size or leave details. The Spur AI agent sends it when the conversation calls for it.

## The order

1. `whatsapp_form_requirements` first. It returns the rules for screens, fields and limits.
2. `custom_field_list` to see where answers can be saved. Create missing fields with
   `custom_field_create`.
3. `whatsapp_form_create_draft`. Change it with `whatsapp_form_update_draft`.
4. `whatsapp_form_preview` and share the preview link with the user.
5. Optional: `whatsapp_form_send_test` to a number that messaged the business in the last 24 hours.
   This sends a real message: confirm the number first.
6. `whatsapp_form_publish`. Ask first: a published form cannot be edited or unpublished. To change one
   later, `whatsapp_form_copy` and publish the copy; `whatsapp_form_deprecate` retires the old one.
7. `ai_agent_form_attach` with a `whenToSend` line that tells the agent when to send it (for example
   "when the customer wants to book a table"). `ai_agent_form_detach` removes it.

Only static forms are supported.

## Answers

`whatsapp_form_responses` returns what customers submitted.
