# Grey Plugin for Grok Bot

Connect [Grok Bot](https://grok.com/marketplace) to [Grey](https://grey.app)'s hosted MCP server for Norwegian B2B company intelligence, NOK financials, operating decision-makers, verified work contact reveals, Grey documentation, and HubSpot or Pipedrive sync.

## Connect in Grok Bot

Add Grey from the [Grok Plugin Marketplace](https://grok.com/marketplace/plugins), or connect manually in Grok Bot under **Connect apps → Add a custom connector**:

- **Type:** Remote HTTPS (Streamable HTTP)
- **Server URL:** `https://grey.app/api/mcp`
- **Authentication:** Browser OAuth 2.1 + PKCE (no API key needed)

Sign in with your Grey account and approve access for your organization.

## What's Included

- **MCP server (`grey`)** — connects to `https://grey.app/api/mcp` over Streamable HTTP with OAuth 2.1 + PKCE and Client ID Metadata Documents (CIMD).
- **Skill (`norwegian-company-intelligence`)** — tool routing, NOK financial unit accuracy, AS/ASA coverage limits, and guardrails for billable contact reveals and CRM writes.

## Requirements

- A [Grey](https://grey.app) organization with an active subscription or 7-day free trial.
- CRM sync tools require a Pro or Max plan, a connected HubSpot or Pipedrive integration, and a user mapping in Grey Sync settings.

## Network & Authentication Disclosure

This plugin runs no local code, hooks, or shell scripts. It connects only to Grey's hosted endpoints:

- `https://grey.app/api/mcp` — Streamable HTTP MCP server
- `https://grey.app/.well-known/oauth-protected-resource/api/mcp` — OAuth protected resource metadata
- `https://grey.app/api/auth/*` — OAuth 2.1 authorization and token endpoints

Authentication uses browser-based OAuth 2.1 with PKCE. No API keys or secrets are stored in this plugin.

## Documentation & Support

- Setup guide: [docs.grey.app/guides/mcp-setup](https://docs.grey.app/guides/mcp-setup)
- Support: [support@grey.app](mailto:support@grey.app)
- Terms: [grey.app/terms](https://grey.app/terms)
- Privacy: [grey.app/privacy](https://grey.app/privacy)
