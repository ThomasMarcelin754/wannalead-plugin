# Wannalead: LinkedIn MCP server for Claude, ChatGPT, Cursor and any MCP client

Wannalead plugs **LinkedIn, X, Instagram and Facebook** into your AI agent. Your agent finds who to contact, tells you why now (job changes, hiring, posts, people engaging with a competitor), and sends invitations and messages **from your own accounts, after your approval**.

- **Hosted remote MCP server:** `https://wannalead.co/mcp` (Streamable HTTP, OAuth sign-in). Nothing to host.
- **Works in:** Claude (claude.ai, Claude Desktop, Claude Code, Cowork), ChatGPT, Codex, Cursor, Hermes and any MCP client.
- **Website:** [wannalead.co](https://wannalead.co) · [Guide: connect Claude to LinkedIn](https://wannalead.co/guides/connect-claude-to-linkedin) · [LinkedIn MCP server](https://wannalead.co/guides/linkedin-mcp-server)

This repository holds the official Wannalead plugin (MCP connector + workflow skills) and its marketplace metadata.

## What your agent can do

- Search people and companies on LinkedIn, including Sales Navigator with your own seat.
- Find lookalikes of your best customers, with the signals that say who to contact first.
- Pull everyone who reacted to or commented on a post, and keep the ones that match your ICP.
- Read your LinkedIn inbox and network: conversations left without a reply, connections never contacted.
- Send invitations and messages, and run multi-day campaigns with follow-ups, from your own account.
- Do the same research and outreach on X, Instagram and Facebook.

Every write (invitation, message, comment) needs an explicit confirmation. Each LinkedIn account is capped at 50 invitations a day and 200 a week.

## Install

### Claude or ChatGPT (no install)

Settings → Connectors → add a custom connector → URL `https://wannalead.co/mcp` → approve the Wannalead sign-in.

### Claude Code

```bash
claude plugin marketplace add ThomasMarcelin754/wannalead-plugin
claude plugin install wannalead@wannalead
```

or only the MCP server:

```bash
claude mcp add --transport http wannalead https://wannalead.co/mcp
```

### Codex

```bash
codex plugin marketplace add ThomasMarcelin754/wannalead-plugin
codex plugin add wannalead@wannalead
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "wannalead": { "url": "https://wannalead.co/mcp" }
  }
}
```

### Any MCP client

Point it at `https://wannalead.co/mcp` (Streamable HTTP). It signs in with OAuth.

You need a Wannalead workspace with a connected LinkedIn account: create one at [wannalead.co](https://wannalead.co). Pricing: €149/month for the first network, €30/month for each extra one, excl. VAT, no credits, no commitment.

## Repository layout

- `plugins/wannalead/plugin.json` and `mcp.json`: portable Agent Plugins package for ChatGPT and Codex.
- `plugins/wannalead/.codex-plugin/plugin.json`: Codex compatibility metadata.
- `plugins/wannalead/.claude-plugin/plugin.json` and `.mcp.json`: Claude and Claude Code metadata.
- `plugins/wannalead/skills/`: MCP-native Wannalead workflows shared by every host.
- `server.json`: entry for the official MCP Registry (`co.wannalead/wannalead`).

## Local validation

```bash
python3 ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py plugins/wannalead
claude plugin validate plugins/wannalead --strict
```

## Security

See [SECURITY.md](SECURITY.md). Wannalead never asks for your LinkedIn password: actions run through your own logged-in browser session via the Wannalead extension.
