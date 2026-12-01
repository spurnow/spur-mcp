# Spur MCP

Connect your Spur workspace to AI assistants. Spur is a multi-channel AI agent for marketing and customer support on WhatsApp, Instagram, Facebook Messenger, live chat and email.

With Spur connected you can plan and check WhatsApp broadcasts, build segments, draft templates, look up and update contacts, and read customer conversations without opening the Spur dashboard.

This repo holds only the plugin settings. The server runs at `https://api.spurnow.com/mcp`. You sign in with your Spur account and approve one workspace. Spur asks before it sends a message, launches a broadcast or deletes anything.

## Install

Antigravity:

```bash
agy plugin install https://github.com/spurnow/spur-mcp
```

Gemini CLI:

```bash
gemini extensions install https://github.com/spurnow/spur-mcp
```

Then run `/mcp auth spur` and sign in.

Any other MCP client: add a remote HTTP server with the URL `https://api.spurnow.com/mcp`.

## What you can do

- Broadcasts: create, schedule and launch WhatsApp broadcasts, and read delivery, read, click, cost and revenue numbers.
- Segments: build Spur and Shopify customer segments and see how many contacts they reach.
- Templates: draft WhatsApp templates, upload header media and submit them to Meta.
- Contacts: search, create, update, tag and import contacts from CSV.
- Conversations: search WhatsApp, Instagram, Messenger, live chat and email conversations, read the history and leave internal notes.
- Messages: send one message to one contact.

You need a Spur account with at least one channel connected.

## Links

- Docs: https://www.spurnow.com/mcp
- Privacy policy: https://www.spurnow.com/privacy-policy
- Terms: https://www.spurnow.com/terms
- Support: support@spurnow.com
