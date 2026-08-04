# Resource Watcher — MCP resources, subscriptions, and live configuration

<p>
  <a href="https://github.com/mcp-use/mcp-use">Built with <b>mcp-use</b></a>
  &nbsp;
  <a href="https://github.com/mcp-use/mcp-use">
    <img src="https://img.shields.io/github/stars/mcp-use/mcp-use?style=social" alt="mcp-use stars">
  </a>
</p>

Showcase of MCP resources, subscriptions, change notifications, and live configuration. Includes a config panel MCP App view with live updates when resources change.

![Resource Watcher Demo](./repo-assets/demo.gif)

## Try it now

Connect to the hosted instance:

```
https://fragrant-term-zmdks.run.mcp-use.com/mcp
```

Or open the [Inspector](https://inspector.manufact.com/inspector?autoConnect=https%3A%2F%2Ffragrant-term-zmdks.run.mcp-use.com%2Fmcp) to test it interactively.

### Setup on ChatGPT

1. Open **Settings** > **Apps and Connectors** > **Advanced Settings** and enable **Developer Mode**
2. Go to **Connectors** > **Create**, name it "Resource Watcher", paste the URL above
3. In a new chat, click **+** > **More** and select the Resource Watcher connector

### Setup on Claude

1. Open **Settings** > **Connectors** > **Add custom connector**
2. Paste the URL above and save

## Features

- **MCP resources** — static resources with URIs
- **Subscriptions** — `resources/subscribe` with change notifications
- **Config panel view** — live config editing with resource sync
- **Root limitation** — v2 does not expose the legacy request-scoped roots API

## Tools

| Tool | Description |
|------|-------------|
| `show-config` | Show the current configuration in a live panel |
| `update-config` | Update a configuration key/value pair |
| `toggle-feature` | Toggle a feature flag on or off |
| `list-roots` | Explain the v2 roots API limitation |

## MCP App view

| View | Preview |
|--------|---------|
| `config-panel` | <img src="./repo-assets/widget-resource-dashboard.png" width="500" /> |

## Local development

```bash
git clone https://github.com/mcp-use/mcp-resource-watcher.git
cd mcp-resource-watcher
npm install
npm run dev
```

## Deploy

```bash
npx mcp-use deploy
```

## Built with

- [mcp-use](https://github.com/mcp-use/mcp-use) — MCP server framework

## License

MIT
