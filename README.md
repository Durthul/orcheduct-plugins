# Orcheduct plugins

Public plugin marketplace for [Orcheduct](https://orcheduct.com). It contains one plugin,
**Orcheduct Connect**, which connects AI clients to Orcheduct's remote MCP server at
`https://orcheduct.com/api/mcp`. No local server is bundled.

Signing in uses OAuth with your Orcheduct account. Installing the plugin grants nothing by
itself: OAuth scopes, team policy and approval gates are enforced by Orcheduct.

## Install

**Claude Code**

```text
/plugin marketplace add Durthul/orcheduct-plugins
/plugin install orcheduct-connect@orcheduct
```

Or add the server directly: `claude mcp add --transport http orcheduct https://orcheduct.com/api/mcp`.

**Claude (web, Desktop, mobile)**: Settings → Connectors → Add custom connector, URL
`https://orcheduct.com/api/mcp`.

**Codex and other Agent Plugins clients**: add this repository as a marketplace. The
manifest is [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json).

**Any MCP client**: Streamable HTTP at `https://orcheduct.com/api/mcp`. Clients identify
themselves with an OAuth Client ID Metadata Document; dynamic client registration is not
offered.

## Contents

| Path | Purpose |
|---|---|
| `.claude-plugin/marketplace.json` | Claude Code marketplace |
| `.agents/plugins/marketplace.json` | Agent Plugins marketplace |
| `plugins/orcheduct-connect/.claude-plugin/plugin.json`, `.mcp.json` | Claude Code plugin |
| `plugins/orcheduct-connect/plugin.json`, `mcp.json` | Agent Plugins / OpenAI manifest |
| `plugins/orcheduct-connect/server.json` | MCP Registry listing (`com.orcheduct/connect`) |

The source of truth is `plugins/orcheduct-connect/` in the private Orcheduct repository;
this repository mirrors it for public installation.
