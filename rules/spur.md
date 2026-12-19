---
trigger: always_on
---

# Spur

Spur is a multi-channel AI agent for marketing and customer support on WhatsApp, Instagram, Facebook Messenger, live chat and email. These tools read and change data in the Spur workspace the user approved at sign-in.

- Sending a message, launching a broadcast or deleting data reaches real customers or cannot be undone. Show the user exactly what will happen and wait for a clear yes first.
- Bulk messages always go through broadcasts, never a loop of single sends.
- Before using a segment in a broadcast, check it with segment_validate or segment_size and make sure it reaches at least one contact.
- Approved and rejected WhatsApp templates cannot be edited. Make a new draft instead.
- Marketing templates need opt-out text, for example "Send STOP to stop receiving marketing messages."
- If sign-in has expired, ask the user to sign in to Spur again.
