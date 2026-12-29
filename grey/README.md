# Grey Plugin

Search 425,000+ Norwegian companies by what they sell, inspect NOK financials, website tech, and decision-makers, reveal verified work contacts, and sync to your CRM via [Grey](https://grey.app).

## Setup

Install **Grey** from the [Grok Plugin Marketplace](https://grok.com/marketplace/plugins), or connect manually under **Connect apps > Add a custom connector** (Remote HTTPS):

- **Server URL:** `https://grey.app/api/mcp`
- **Auth:** Browser OAuth 2.1 + PKCE (no API key)

## Contents

- `mcp.json`: Connects to `https://grey.app/api/mcp` over Streamable HTTP.
- `skills/norwegian-company-intelligence/SKILL.md`: Tool routing, NOK financial unit rules, AS/ASA coverage limits, and confirmation rules for contact reveals and CRM writes.

## Requirements

- Active [Grey](https://grey.app) subscription or 7-day free trial.
- CRM sync requires a Pro or Max plan, a connected CRM integration, and a user mapping in Grey Sync settings.

## Network and Auth

This plugin contains no local scripts or hooks. It only connects to `https://grey.app/api/mcp` and `https://grey.app/api/auth/*` using OAuth 2.1 + PKCE.

## Links

- [MCP setup docs](https://docs.grey.app/guides/mcp-setup)
- [support@grey.app](mailto:support@grey.app)
- [Terms](https://grey.app/terms) | [Privacy](https://grey.app/privacy)
