---
name: norwegian-company-intelligence
description: Research Norwegian AS and ASA companies, build prospect shortlists, find operating decision-makers, inspect NOK financials and website technology, reveal verified work contacts when explicitly asked, and sync selected records to HubSpot or Pipedrive using Grey.
---

# Grey Norwegian Company Intelligence

Use the `grey` MCP server for Norwegian B2B company research, prospecting, decision-maker discovery, Grey documentation questions, and explicit CRM syncs. Match the user's language (Norwegian Bokmål when asked in Norwegian, plain English when asked in English).

## Tool Routing

1. **Known company lookup or brief**
   - Resolve the company once with `company_search` (by name, domain, or organization number) or directly with `company_lookup` if a Grey `id` or `{ countryCode, registryId }` is already known.
   - Reuse the returned Grey `id` or `registry` identifier on every follow-up call instead of searching again.
   - Fetch only the sections needed: `company_lookup`, `company_description`, `company_financials` (leave `includeStatementLines` omitted unless line-level accounts are asked for), `company_people`, `company_tech_stack`, `company_news`, `company_announcements`, `company_shareholders`, `company_holdings`, and `company_peer_analysis`.

2. **Market discovery and prospect shortlists**
   - Use `company_screener` for multi-criteria discovery (what companies sell, location, headcount, revenue, growth, bankruptcy status).
   - Start broad and narrow if results are sparse.
   - For the top candidates, reuse each company's `id` to verify fit with `company_description`, `company_financials`, or `company_people`.

3. **Finding people and decision-makers**
   - For people at **one known company** (CEO, board, leadership, or operating staff), call `company_people` instead of `person_screener`.
   - For people **across multiple companies**, call `person_screener`.
   - Call `person_lookup` on a returned person `id` when full role history, education, or bio is helpful.

4. **Grey documentation**
   - Call `docs_search` first, then `docs_get_page` on the exact returned `route`.

## Data Accuracy Rules

- **Coverage:** Grey covers active Norwegian AS and ASA limited companies (and does not cover ENK sole proprietorships or associations). Read tools return persisted data and do not trigger live scrapes.
- **Financial units:** Monetary figures from `company_financials` are whole currency units (for example whole NOK, not thousands; always check `currency` / `financialCurrency`). Percentage ratios use `12.5` for `12.5%`, while `debtToEquity` is a multiplier.
- **No fabricated contacts:** Never guess or invent email addresses or phone numbers. If a lookup returns no verified contact, say so plainly and note that failed lookups are not charged.

## Billable and Write Guardrails

- **Contact reveals (`person_reveal_contact`):** This is a billable workspace operation. Never call it proactively or in bulk without explicit confirmation from the user. Call it only when the user explicitly asks for email and/or phone details, and set `includeEmail` and/or `includePhone` strictly to what they requested.
- **CRM writes (`crm_sync_company`, `crm_sync_person`):** Available only on Pro and Max organizations with `mcp:crm_write`. Never sync records automatically. Call `crm_destinations` first if you do not already know which CRM provider (HubSpot or Pipedrive) is ready, and call `crm_sync_company` or `crm_sync_person` only after an explicit request to send, add, or sync specific records.
