---
description: Prepare an annual income tax return for an individual or entity using OpenAccountants skills (check each skill's returned approval label, approved vs not_yet_approved).
---

# Prepare an annual income tax return

The user said: $ARGUMENTS

1. Identify from the user’s request or ask for the jurisdiction, entity type and tax year. Do not guess a missing year.

2. Use the OpenAccountants MCP tools:
   - `start({ intent: "Prepare the <entity type> income tax return for <confirmed tax year>", jurisdiction: "<code>", taxpayer_type: "<entity type>" })` to obtain the plan. Preserve the user’s specific question in the intent where relevant.
   - For each exact slug returned, call `get_skill({ slug })`.
   - Check the fetched version’s jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it. Load deferred sections needed with `get_skill` passing `sections` (array of integer index numbers from `section_index`) or `all_sections: true`. Resolve an outdated or inapplicable version first; state unresolved gaps rather than substituting training data.
   - Use `compute({ engine, facts })` where a supported calculator engine applies (passing only user-supplied `facts` and `tax_year`), and `get_deadlines({ jurisdiction: "<code>" })` for filing and payment deadlines.

3. Apply the supported skills to the user’s income, deductions and credits. Follow the loaded worksheet structure where available.

4. Produce a working paper showing:
   - Income computation
   - Deductions and credits with skill section citations
   - Tax computation with applicable brackets and rates
   - Estimated tax or safe harbour analysis where supported
   - Filing deadlines and forms supported for that period
   - Relevant **AUDIT FLASH POINT** markers
   - Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Preserve available provenance and contact links; do not invent a reviewer or booking link.

5. Remind the user that the working paper is not a filed return and a qualified professional must review before filing. Offer an available accountant contact link if requested.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise send the user’s records or contact OpenAccountants unless the user explicitly asks.
