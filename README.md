# Grey Plugins

Official plugins for [Grey](https://grey.app) — Norwegian B2B company intelligence, NOK financials, operating decision-makers, verified work contacts, and HubSpot or Pipedrive sync.

## Plugins

| Plugin | Path | Description |
| --- | --- | --- |
| [`grey`](./grey) | `./grey` | Hosted Grey MCP server (`https://grey.app/api/mcp`) and the `norwegian-company-intelligence` skill for Grok Bot and compatible Agent Plugins clients. |

## Connect in Grok Bot

Install **Grey** from the [Grok Plugin Marketplace](https://grok.com/marketplace/plugins), or add `https://grey.app/api/mcp` directly under **Connect apps → Add a custom connector** (Remote HTTPS) and complete browser OAuth sign-in with your Grey account.

## Security & Network Access

The `grey` plugin contains only declarative metadata, MCP configuration, logos, and a Markdown skill—no hooks, binaries, or executable scripts. It communicates solely with `https://grey.app` (`https://grey.app/api/mcp` and `https://grey.app/api/auth/*`) using browser-based OAuth 2.1 + PKCE.

## Documentation & Support

- [MCP setup guide](https://docs.grey.app/guides/mcp-setup)
- [support@grey.app](mailto:support@grey.app)

## License

MIT — see [LICENSE](./LICENSE).
