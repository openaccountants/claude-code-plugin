# OpenAccountants — Claude Code plugin

Connect Claude Code to OpenAccountants tax skills via MCP, with slash commands for tax and accounting workflows.

Skills include accountant-approved versions (`approved`) and source-cited drafts (`not_yet_approved`). Check each skill's returned approval label or the [current catalogue](https://www.openaccountants.com/skills) and [review method](https://www.openaccountants.com/review-method) for its review status, reviewer, version and review date. Authorship or a jurisdiction lead's name does not establish professional review of every skill version.

## What you get

| Slash command | What it does |
|---|---|
| `/openaccountants:start` | Onboarding — figures out which jurisdiction + workflow applies |
| `/openaccountants:prepare-vat-return` | Guided VAT / GST / sales-tax return preparation |
| `/openaccountants:prepare-income-tax` | Annual income tax return for any jurisdiction |
| `/openaccountants:classify-transactions` | Bank-statement → categorized P&L using local chart of accounts |
| `/openaccountants:check-deadlines` | Upcoming filing & payment deadlines |
| `/openaccountants:engage-accountant` | Offer an accountant directory, booking link or (when requested) paid review request |

Plus an **auto-invoked Agent Skill** at `skills/openaccountants-onboarding/SKILL.md` — Claude will reach for the MCP tools any time the user asks a tax/accounting question, even without an explicit slash command.

## Install

Clone the plugin and load the checkout for the current Claude Code session:

```bash
git clone https://github.com/openaccountants/claude-code-plugin.git openaccountants-claude-code-plugin
claude --plugin-dir ./openaccountants-claude-code-plugin
```

The directory must be the plugin root containing `.claude-plugin/plugin.json`. This repository does not contain a marketplace catalogue, so it cannot itself be added with `/plugin marketplace add`.

## Try it

After loading the plugin, ask Claude:

> Help me prepare an Australian GST/BAS working paper for the quarter ending 30 September 2026.

Claude will use `start` with the question, confirmed period and jurisdiction `AU`, open the exact returned skill slugs with `get_skill` and load any deferred sections with `sections` or `all_sections: true`. Before applying a skill, it checks the jurisdiction, period, sources and returned approval label (`approved` vs `not_yet_approved`). It cites available provenance, states evidence gaps and offers an accountant contact link when requested.

## What's under the hood

All commands and the onboarding skill call the **public OpenAccountants MCP server** at `https://www.openaccountants.com/api/mcp`. The server advertises 6 tools:

| Tool | Purpose |
|---|---|
| `start` | Call first with `intent` (and optional `jurisdiction`, `acting_as`, `reason`, `taxpayer_type`) to get skills to open or a jurisdiction menu; pass `intent: ""` for topics, jurisdiction codes, coverage and library review status |
| `get_skill` | Open a skill by `slug`; returns the method, approval label (`approved` or `not_yet_approved`), `section_index` and provenance footer. Pass `sections` (array of integer index numbers) or `all_sections: true` for parts not inlined |
| `get_deadlines` | Filing and payment deadlines and recurring filing rhythms for a country or US state (`jurisdiction`, `horizon_days`) |
| `validate_vat_number` | Live VIES check for EU 27 + `XI` (Northern Ireland; use `EL` for Greece) |
| `compute` | Compute tax figures with tested calculators for supported `engine` values using user-supplied `facts` and `tax_year` |
| `share_with_openaccountants` | Call only when the user asks: send an anonymised `note` (no PII), or set `request_review: true` to request paid accountant review/work (requires `working_paper`, `jurisdiction`, `scenario`, `contact_email`; initial call is free, work is paid with fee agreed first) |

Do not assume every advertised tool is read-only: `share_with_openaccountants` sends data to OpenAccountants and requires the user’s explicit request and agreement. Discovery requests should contain only non-identifying scope, not bank statements, taxpayer identifiers or full working papers. See the [privacy policy](https://www.openaccountants.com/privacy).

## Jurisdictions

Deep packs for: **Malta · UK · Germany · Italy · France · Spain · Portugal · Ireland · Netherlands · US federal + 24 deep state packs (CA, NY, TX, FL, IL, OH, PA, MA, NJ, NC, MI, OR, WA, NH, DE, VA, GA, AZ, CO, NV, MN, MO, MD…) · Canada federal + provincial · India · Indonesia · China (in 简体中文) · Pakistan · Brazil (in PT-BR) · Saudi Arabia · South Africa · Nigeria · Kenya**

Plus cross-border matrices (PTE elections, sales-tax nexus, bonus depreciation conformity, 1099-K thresholds, FATCA/FBAR, GILTI/FDII/BEAT, P.L. 86-272 income-tax nexus).

Every other UN member state has at least foundational coverage.

## Important

These skills produce **working papers, not filed returns**. Check each fetched version’s applicability, sources, approval label (`approved` vs `not_yet_approved`) and published review record before using it. Preserve available provenance and contact links; do not invent a reviewer or booking link. Reading or applying skills does not create an engagement. Have a qualified professional review before filing or relying on a working paper.

## Licence

MIT for this plugin wrapper. Skill content fetched from the MCP server has separate terms; check the source repository's [licensing document](https://github.com/openaccountants/openaccountants/blob/main/LICENSING.md) for the version-specific terms of any skill you use.

## Links

- Website: [openaccountants.com](https://www.openaccountants.com)
- Skills source: [github.com/openaccountants/openaccountants](https://github.com/openaccountants/openaccountants)
- MCP server: `https://www.openaccountants.com/api/mcp`
- Universal MCP server-card: `https://www.openaccountants.com/.well-known/mcp/server-card.json`
- Verified accountant network: [openaccountants.com/network](https://www.openaccountants.com/network)
- Book a verified accountant: [calendly.com/openaccountants-info/30min](https://calendly.com/openaccountants-info/30min)
- Cursor plugin (same MCP, different IDE): [github.com/openaccountants/cursor-plugin](https://github.com/openaccountants/cursor-plugin)
- LangChain example: [github.com/openaccountants/langchain-example](https://github.com/openaccountants/langchain-example)
