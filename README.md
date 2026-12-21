# Spur MCP

Connect your Spur workspace to AI assistants. Spur is a multi-channel AI agent for marketing and customer support on WhatsApp, Instagram, Facebook Messenger, live chat and email.

With Spur connected you can plan and check WhatsApp broadcasts, build segments, draft templates, look up and update contacts, and read and answer customer conversations without opening the Spur dashboard.

This repo holds only the plugin settings, so there is nothing to run or build. The server runs at `https://api.spurnow.com/mcp`. You sign in with your Spur account and approve one workspace. Spur marks the tools that send messages, launch broadcasts or delete data, so your AI app asks you before it runs them, and the included rules and skill tell the AI to show you exactly what will go out first.

## Install

### Claude Code

```
/plugin marketplace add spurnow/spur-mcp
/plugin install spur@spurnow
```

Then run `/mcp`, pick `spur` and sign in. To add only the server, without the skill:

```bash
claude mcp add --transport http --scope user spur https://api.spurnow.com/mcp
```

### Cursor

Add this to `~/.cursor/mcp.json` (or open Cursor Settings, then MCP, then Add), and sign in when Cursor asks:

```json
{ "mcpServers": { "spur": { "url": "https://api.spurnow.com/mcp" } } }
```

### Codex

```bash
codex mcp add spur --url https://api.spurnow.com/mcp
codex mcp login spur
```

### VS Code

```bash
code --add-mcp '{"name":"spur","type":"http","url":"https://api.spurnow.com/mcp"}'
```

Then start `spur` from the MCP servers list and sign in.

### Antigravity

```bash
agy plugin install https://github.com/spurnow/spur-mcp
```

Then run `/mcp`, pick `spur` (marked Auth Needed) and choose Authenticate.

### Gemini CLI

Needs Gemini CLI 0.21 or newer.

```bash
gemini extensions install https://github.com/spurnow/spur-mcp
```

Then run `/mcp auth spur` and sign in.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=spur&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.spurnow.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Click the button to add Spur to Kiro, then sign in when Kiro asks. To add it by hand, put this in `.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "spur": {
      "url": "https://api.spurnow.com/mcp"
    }
  }
}
```

### Hermes Agent

Needs Hermes Agent 1.0 or newer. See [hermes/](./hermes) for what the package does.

```bash
hermes plugins install spurnow/spur-mcp/hermes --no-enable
hermes plugins enable spur
hermes mcp login spur
```

### Any other MCP client

Add a remote Streamable HTTP server with the URL `https://api.spurnow.com/mcp`. It signs in with OAuth (dynamic client registration and PKCE), so no API key is needed.

## What you can do

- Broadcasts: create, schedule and launch WhatsApp broadcasts, and read delivery, read, click, cost and revenue numbers.
- Segments: build Spur and Shopify customer segments and see how many contacts they reach.
- Templates: draft WhatsApp templates, upload header media and submit them to Meta.
- Contacts: search, create, update, tag and import contacts from CSV.
- Conversations: search WhatsApp, Instagram, Messenger, live chat and email conversations, read the history, leave internal notes, assign them to teammates, and close or reopen them.
- Messages: send one message to one contact.
- WhatsApp forms: build forms for your Spur AI agent and read what customers submitted.

You need a Spur account ([spur.new](https://spur.new)) with at least one channel connected.

## What's in this repo

| Files | Used by |
| --- | --- |
| `.claude-plugin/`, `skills/` | Claude Code |
| `.cursor-plugin/` | Cursor |
| `plugin.json`, `mcp_config.json`, `rules/` and `skills/` | Antigravity |
| `gemini-extension.json`, `gemini/GEMINI.md` | Gemini CLI |
| `hermes/` | Hermes Agent |
| `server.json`, `.github/workflows/publish-mcp.yml` | The official MCP Registry |

To release a change, bump `version` in every manifest and in `server.json`, then push a tag such as `v1.0.1`. The tag publishes `server.json` to the MCP Registry.

## Links

- Docs: https://www.spurnow.com/mcp
- Privacy policy: https://www.spurnow.com/privacy-policy
- Terms: https://www.spurnow.com/terms
- Support: support@spurnow.com
- License: [MIT](./LICENSE)
