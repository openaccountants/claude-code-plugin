---
description: Classify bank-statement transactions into accounting categories using jurisdiction-specific OpenAccountants skills (check each skill's returned approval status).
---

# Classify bank transactions

The user said: $ARGUMENTS

1. Identify the transaction list, jurisdiction, reporting period and purpose (bookkeeping, VAT/GST return, income tax preparation or a combination). Ask for missing scope. Keep bank statements and identifiers out of MCP discovery requests.

2. Discover the relevant skills via MCP:
   - Call `start({ intent: "Classify transactions for <purpose> for <confirmed period>", jurisdiction: "<code>" })`.
   - Open each exact returned slug with `get_skill({ slug })`. If further discovery is needed (such as bookkeeping or chart-of-accounts skills), call `start` again with a refined `intent` and the same `jurisdiction`, then open the exact returned slugs. Do not infer a VAT/GST slug from the country code.
   - Check the fetched version’s jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it. Load deferred sections needed with `get_skill` passing `sections` (array of integer index numbers from `section_index`) or `all_sections: true`. Resolve an outdated or inapplicable version first; state unresolved gaps rather than substituting training data.

3. For each transaction, show:
   - Date, description and amount
   - Category supported by the applicable chart of accounts
   - VAT/GST code or return box where applicable
   - Supported tax treatment
   - Confidence flag: `classified-with-rules`, `uncertain` or `requires-human-review`

4. Surface relevant **AUDIT FLASH POINT** markers from the loaded skills. Identify transactions that cannot be classified from the available evidence.

5. Summarise the classification in a working paper and recommend qualified professional review before relying on it for filing. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Preserve available provenance and contact links; do not invent a reviewer or booking link.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise send the user’s records or contact OpenAccountants unless the user explicitly asks.
