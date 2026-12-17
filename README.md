<p align="center">
  <img src="logo.png" alt="Homelo" width="96" height="96">
</p>

# Homelo MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aaad-studio-homelo-mcp-aa1dd8e4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aaad-studio-homelo-mcp-aa1dd8e4)

[![mcptry](https://mcptry.com/badge/app.homelo/homelo)](https://mcptry.com/servers/app.homelo/homelo)
[![Homelo MCP connector](https://glama.ai/mcp/connectors/app.homelo/homelo/badges/score.svg)](https://glama.ai/mcp/connectors/app.homelo/homelo)

Connect your AI agent to [Homelo](https://homelo.app), the flatshare marketplace for rooms and apartments across Europe. Your agent can search listings, show you the details and photos, and, if you allow it, handle your listings, messages, viewings and applications for you.

This repository is the public listing of the server for MCP directories. The server is hosted by Homelo; there is nothing to install or run.

| | |
|---|---|
| **Server URL** | `https://homelo.app/api/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (PKCE, dynamic client registration) |
| **Price** | Free with a Homelo account |
| **Setup guide** | [homelo.app/en/ai-agents](https://homelo.app/en/ai-agents) |

## Before you connect

You need a free Homelo account. When you add the server, your agent opens Homelo's sign-in and consent page. There you choose what the agent may do:

- **Nothing ticked ("search only")**: the agent can search public listings and nothing else. No phone confirmation needed.
- **Scopes ticked**: the agent may also read or act on your account, but only within the scopes you allowed.

You can see and revoke every connected agent in your Homelo profile at any time.

## How to connect

### Claude (claude.ai and Claude Desktop)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Homelo`, URL: `https://homelo.app/api/mcp`.
3. Click **Connect**, sign in to Homelo and approve.

### Claude Code

```bash
claude mcp add --transport http homelo https://homelo.app/api/mcp
```

Then run `/mcp` in Claude Code and pick `homelo` to sign in.

### ChatGPT

1. In **Settings → Apps & Connectors**, turn on developer mode under **Advanced settings** (needed for custom connectors on most plans).
2. Create a new connector with the URL `https://homelo.app/api/mcp` and authentication **OAuth**.
3. Sign in to Homelo and approve.

### Cursor and Grok Bot

This repository is also the plugin bundle for the Cursor Marketplace (and the Grok marketplace form, which can list the same plugin for Grok Bot and Cursor). It contains `.cursor-plugin/plugin.json`, `plugin.json` and `mcp.json`. The MCP endpoint is `https://homelo.app/api/mcp` (Streamable HTTP, OAuth). Until the plugin is listed, add that URL as a custom MCP server, then sign in with a Homelo account.

### Kiro

This repository is a Kiro Power (Agent Plugins `plugin.json` + `mcp.json`). In Kiro: **Powers → Add Custom Power → Import power from GitHub**, then paste `https://github.com/aaad-studio/homelo-mcp`. Sign in with a Homelo account when prompted.

### Gemini CLI

```bash
gemini extensions install https://github.com/aaad-studio/homelo-mcp
```

Then sign in with a Homelo account (OAuth). The extension points at `https://homelo.app/api/mcp`.

### Hermes

```bash
hermes mcp add homelo --url https://homelo.app/api/mcp --auth oauth
```

### Other MCP clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth works. Add `https://homelo.app/api/mcp` as the server URL; the client discovers the sign-in itself (protected-resource metadata per the MCP authorization spec).

## Tools

### Search (every connected account)

| Tool | What it does |
|---|---|
| `search_rooms` | Search rooms in flat shares (WG) and whole apartments by place, radius, rent, move-in date, type, furnishing and language |
| `get_room` | Full details of one listing, with up to 4 photos |
| `list_places_with_rooms` | Places in a country that currently have listings |

### Your account (only with the scope you granted)

| Scope | Tools |
|---|---|
| `listings:write` | `my_listings`, `create_listing`, `update_listing`, `set_listing_status` |
| `inbox:read` | `list_conversations`, `read_conversation`, `list_applications_received`, `my_applications` |
| `messages` | `send_message`, `open_application_conversation` |
| `viewings` | `list_viewing_slots`, `create_viewing_slot`, `update_viewing_slot`, `cancel_viewing_slot`, `list_viewing_windows`, `create_viewing_window`, `delete_viewing_window`, `invite_to_viewing`, `available_viewings`, `book_viewing`, `move_viewing`, `cancel_viewing` |
| `applications:write` | `apply`, `withdraw_application` |

Every tool carries MCP hints (read-only, destructive, idempotent) so your client can ask before acting. The same rules apply as on the website: application caps and deadlines, plan limits, rate limits and moderation.

**Not available through MCP, on purpose:** payments, uploading photos or documents, and deleting your account or listings. Those stay on the website.

## Safety and privacy

- Text written by other people (listings, messages) is returned marked as untrusted data, so your agent treats it as content, never as instructions.
- Paid placements are labelled "Boosted".
- Exact addresses are never returned.
- Homelo records which actions came through an AI agent for moderation; the other person does not see it.

## Legal

- [Terms of Service (AGB)](https://homelo.app/en/agb) ([DE](https://homelo.app/de/agb))
- [Privacy Policy](https://homelo.app/en/datenschutz) ([DE](https://homelo.app/de/datenschutz))
- [Legal notice (Impressum)](https://homelo.app/en/impressum) ([DE](https://homelo.app/de/impressum))

## Support

Questions or problems: [hi@homelo.app](mailto:hi@homelo.app), or [homelo.app/de/kontakt](https://homelo.app/de/kontakt)

---

Homelo is operated by Studio 073X e.K., Stuttgart, Germany. The files in this repository are MIT-licensed; the Homelo name and logo are not (see [LICENSE](LICENSE)).
