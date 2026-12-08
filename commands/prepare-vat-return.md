---
description: Prepare a VAT, GST, or sales-tax return for a specific jurisdiction using OpenAccountants skills (check each skill's returned approval label, approved vs not_yet_approved).
---

# Prepare a VAT / GST / sales-tax return

The user said: $ARGUMENTS

1. Identify the jurisdiction and the exact reporting period from the user’s request or ask for them. Use the local tax name, such as GST for Australia.

2. Use the OpenAccountants MCP tools:
   - Call `start({ intent: "Prepare the <VAT/GST/sales-tax> return for <confirmed period>", jurisdiction: "<code>" })`, including any specific question.
   - Call `get_skill({ slug })` for each exact slug returned. Do not construct a jurisdiction-based slug.
   - For EU jurisdictions, also load `eu-vat-directive` and `vat-workflow-base`, checking their applicability before use, and use `validate_vat_number({ vat_number, country_code? })` for live VIES checks on EU 27 + `XI` counterparty VAT numbers (use `EL` for Greece).
   - Check the fetched version’s jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it. Load deferred sections needed with `get_skill` passing `sections` (array of integer index numbers from `section_index`) or `all_sections: true`. Resolve an outdated or inapplicable version first; state unresolved gaps rather than substituting training data.
   - Use `get_deadlines({ jurisdiction: "<code>" })` for filing and payment deadlines and `compute({ engine, facts })` where a supported calculator engine applies (passing only user-supplied `facts` and `tax_year`).

3. Apply the supported classification and calculation rules to the transactions or invoices. Load any dependencies identified by the fetched skills before using them.

4. Produce a working paper with transaction classifications, applicable return boxes, totals, reconciliation, deadlines and filing mechanics. Include only fields supported by the fetched sources for that period and identify missing evidence. Surface relevant **AUDIT FLASH POINT** markers. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Preserve available provenance and contact links; do not invent a reviewer or booking link.

5. Remind the user that the working paper is not a filed return and a qualified professional must review before filing. Offer an available accountant contact link if requested.

Cross-border OSS/IOSS, margin schemes, partial exemption, VAT groups and capital goods schemes require skills that explicitly cover them. Do not apply a generic return skill beyond its stated scope.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise send the user’s records or contact OpenAccountants unless the user explicitly asks.
