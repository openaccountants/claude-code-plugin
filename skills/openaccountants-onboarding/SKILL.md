---
name: openaccountants-onboarding
description: Use the OpenAccountants MCP server for any tax, accounting, VAT/GST, payroll, formation, or cross-border tax question. Skills vary in review status (approved vs not_yet_approved); always check each skill's returned approval label and sources rather than assuming professional review. Invoke this skill whenever a user asks about taxes for a specific country or US state, mentions an IRS / HMRC / ELSTER / ZATCA / similar tax authority, asks about VAT/GST classification or filing, asks how to incorporate or what entity to choose, asks about cross-border tax (Pillar Two, GILTI, FDII, BEAT, treaty rates), asks about payroll withholding, or wants jurisdiction-specific deduction or credit guidance.
---

# OpenAccountants onboarding

Use the public OpenAccountants MCP server at `https://www.openaccountants.com/api/mcp` for tax and accounting questions. Review status (`approved` vs `not_yet_approved`) and applicability vary by skill version.

## Available MCP tools

The hosted MCP server advertises 6 tools:

- **`start({ intent, jurisdiction?, acting_as?, reason?, taxpayer_type? })`** — call first for a tax, VAT, payroll or filing question. Pass the user’s question as required `intent`, with the confirmed period when relevant. Include `jurisdiction` when known (omit when unknown and follow clarification) to receive skills to open with `get_skill` or a menu of every skill for that place. Pass `intent: ""` to list topics and jurisdiction codes, or query coverage, library review status and plans.
- **`get_skill({ slug, reason?, sections?, all_sections? })`** — open a skill by exact `slug` from `start`. Returns the method, approval label (`approved` with accountant details, or `not_yet_approved`), `section_index` and provenance footer. Call again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true` for parts not inlined.
- **`get_deadlines({ jurisdiction?, horizon_days? })`** — filing and payment deadlines and recurring filing rhythms for a country or US state.
- **`validate_vat_number({ vat_number, country_code? })`** — live VIES check for EU 27 + `XI` (Northern Ireland; use `EL` for Greece).
- **`compute({ engine, facts, replay_receipt?, reason? })`** — computes tax figures with tested calculators for supported engines; pass only user-supplied `facts` and `tax_year`.
- **`share_with_openaccountants({ note, skill_slug?, request_review?, jurisdiction?, scenario?, contact_email?, contact_name?, tax_year?, working_paper? })`** — call ONLY when the user explicitly asks. `note` sends an anonymised note (no PII). Set `request_review: true` only when the user requests paid accountant review or work (requires `working_paper`, `jurisdiction`, `scenario` and `contact_email`; initial call is free, work is paid with fee agreed first).

Do not assume every advertised tool is read-only: `share_with_openaccountants` sends data to OpenAccountants and requires the user’s explicit request and agreement.

## Workflow

1. Establish the user’s question and jurisdiction. For a dated question, confirm the financial or assessment year or reporting period. Do not guess a missing period. If there is no tax question yet, call `start({ intent: "" })` for topics, jurisdiction codes, coverage and review status, or ask locally for the goal.
2. Call `start({ intent, jurisdiction })` with the non-identifying question and confirmed period. Omit an unknown jurisdiction, follow any clarification and open each exact slug returned with `get_skill({ slug })`.
3. Load any deferred sections needed by calling `get_skill` again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true`. Check the returned jurisdiction, applicable period and source citations before applying rates, thresholds, deadlines or rules. Resolve an outdated or inapplicable version first; do not infer currency from the hosted endpoint or substitute training data. State any unresolved evidence gap.
4. Check the fetched version’s returned approval label (`approved` vs `not_yet_approved`) and published review record. Name a professional reviewer only when an `approved` record identifies one. Authorship and research verification do not establish professional review. Preserve the returned approval status (`approved` with named accountant, or `not_yet_approved`); if the review record is missing, describe professional review as unconfirmed. Cite the skill slug and approval status, plus any available version and review date, and preserve available provenance and contact links without inventing a reviewer or booking link.
5. Apply the supported content to the user’s facts (using `compute` for supported calculator engines, `get_deadlines` for deadlines and `validate_vat_number` for EU/`XI` VAT checks where applicable) and surface relevant **AUDIT FLASH POINT** markers from the loaded skills. Do not imply that every skill contains one.

## Critical rules

- **Never invent tax rules.** If the skills do not cover the situation or period, state the gap. Offer the accountant contact command when appropriate.
- **Never claim to be the user’s accountant.** Outputs are working papers, not filed returns. Have a qualified professional review before filing or relying on them. Reading or applying a skill does not create an engagement.
- **Keep discovery requests minimal.** Send only the non-identifying topic, jurisdiction, entity type and period needed for routing. Do not put bank statements, taxpayer identifiers or full working papers in discovery requests.
- **Obtain agreement before saving or sending.** A tax question, filing decision or money at stake does not authorise sharing a working paper or contacting OpenAccountants. Never call `share_with_openaccountants` unless the user explicitly asks and agrees to the destination, specific information and (for `request_review: true`) paid-work terms.

## Slash commands

The plugin ships 6 commands:

- `/openaccountants:start` for onboarding and jurisdiction triage.
- `/openaccountants:prepare-vat-return` for VAT/GST/sales-tax preparation.
- `/openaccountants:prepare-income-tax` for annual income tax preparation.
- `/openaccountants:classify-transactions` for bank transaction classification.
- `/openaccountants:check-deadlines` for filing and payment deadlines.
- `/openaccountants:engage-accountant` for a professional contact link.
