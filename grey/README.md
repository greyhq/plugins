# Grey Plugin for Grok Build

Connect [Grok Build](https://grok.com) to [Grey](https://grey.app)'s hosted MCP server for Norwegian B2B company intelligence, NOK financials, operating decision-makers, verified work contact reveals, Grey documentation, and HubSpot or Pipedrive sync.

## Install

Install directly from GitHub:

```bash
grok plugin install greyhq/plugins --trust
```

Or add the marketplace first:

```bash
grok plugin marketplace add greyhq/plugins
grok plugin install grey --trust
```

On first use, Grok Build opens your browser to sign in with your Grey account via OAuth 2.1 + PKCE and approve access for your organization.

## What's Included

- **MCP server (`grey`)** — connects to `https://grey.app/api/mcp` over Streamable HTTP with OAuth 2.1 + PKCE (`clientId: "grey-grok-plugin"`).
- **Skill (`norwegian-company-intelligence`)** — tool routing, NOK financial unit accuracy, AS/ASA coverage limits, and guardrails for billable contact reveals and CRM writes.

## Requirements

- A [Grey](https://grey.app) organization with an active subscription or 7-day free trial.
- CRM sync tools require a Pro or Max plan, a connected HubSpot or Pipedrive integration, and a user mapping in Grey Sync settings.

## Network & Authentication Disclosure

This plugin runs no local code, hooks, or shell scripts. It connects only to Grey's hosted endpoints:

- `https://grey.app/api/mcp` — Streamable HTTP MCP server
- `https://grey.app/.well-known/oauth-protected-resource/api/mcp` — OAuth protected resource metadata
- `https://grey.app/api/auth/*` — OAuth 2.1 authorization and token endpoints

Authentication uses browser-based OAuth 2.1 with PKCE and a local loopback callback (`http://127.0.0.1:<port>/callback`). No API keys or secrets are stored in this plugin.

## Documentation & Support

- Setup guide: [docs.grey.app/guides/mcp-setup](https://docs.grey.app/guides/mcp-setup)
- Support: [support@grey.app](mailto:support@grey.app)
- Terms: [grey.app/terms](https://grey.app/terms)
- Privacy: [grey.app/privacy](https://grey.app/privacy)
