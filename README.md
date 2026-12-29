# Grey Plugins

Official plugin marketplace for [Grey](https://grey.app) — Norwegian B2B company intelligence, NOK financials, operating decision-makers, verified work contacts, and CRM sync.

## Plugins

| Plugin | Path | Description |
| --- | --- | --- |
| [`grey`](./grey) | `./grey` | Hosted Grey MCP server (`https://grey.app/api/mcp`) and the `norwegian-company-intelligence` skill for Grok Build. |

## Install in Grok Build

Install directly:

```bash
grok plugin install greyhq/plugins --trust
```

Or add the marketplace and install by name:

```bash
grok plugin marketplace add greyhq/plugins
grok plugin install grey --trust
```

On first use, Grok Build opens your browser for Grey OAuth 2.1 + PKCE sign-in.

## Security & Network Access

The `grey` plugin contains only declarative metadata, MCP configuration, and a Markdown skill—no hooks, binaries, or executable scripts. It communicates solely with `https://grey.app` (`https://grey.app/api/mcp` and `https://grey.app/api/auth/*`) using browser-based OAuth 2.1 + PKCE.

## Documentation & Support

- [MCP setup guide](https://docs.grey.app/guides/mcp-setup)
- [support@grey.app](mailto:support@grey.app)

## License

MIT — see [LICENSE](./LICENSE).
