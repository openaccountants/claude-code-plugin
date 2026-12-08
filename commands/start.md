---
description: Onboarding for OpenAccountants — figure out which jurisdiction and tax workflow applies, checking each skill's returned approval status. Invoke this first when a user asks for tax/accounting help.
---

# Start an OpenAccountants tax workflow

The user said: $ARGUMENTS

Use the OpenAccountants MCP server to scope the user’s question.

1. If there is no tax or accounting question yet, call `start({ intent: "" })` to list topics, jurisdiction codes, coverage and library review status, or ask locally what the user wants.
2. When the question is known, call `start({ intent, jurisdiction })` (with optional `acting_as`, `reason`, `taxpayer_type`). Include the confirmed financial or assessment year or reporting period in the intent when relevant. Pass the jurisdiction when known (for example `AU`, `GB` or `US-CA`); otherwise omit it and follow the returned clarification.
3. Once the response is ready, call `get_skill({ slug })` for every exact slug returned by `start`. Check the fetched version’s jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it. Load deferred sections needed with `get_skill` passing `sections` (array of integer index numbers from `section_index`) or `all_sections: true`. Resolve an outdated or inapplicable version first; state unresolved gaps rather than substituting training data.
4. Walk through the supported content and surface relevant **AUDIT FLASH POINT** markers. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Preserve available provenance and contact links; do not invent a reviewer or booking link.

Outputs are working papers, not filed returns. Have a qualified professional review before filing or relying on them. Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise send the user’s records or contact OpenAccountants unless the user explicitly asks.
