---
description: List upcoming tax filing and payment deadlines for a specific jurisdiction and taxpayer profile using OpenAccountants MCP tools and skills (check each skill's returned approval status).
---

# Check upcoming tax deadlines

The user said: $ARGUMENTS

1. Identify the jurisdiction, taxpayer profile and exact date window from the user’s request or ask for them. Resolve relative terms such as ‘this quarter’ to dates.

2. Load deadlines and deadline-bearing skills via MCP:
   - Call `get_deadlines({ jurisdiction: "<code>", horizon_days: <days> })` for filing and payment deadlines and recurring filing rhythms.
   - Call `start({ intent: "Check filing and payment deadlines for <taxpayer profile> during <confirmed date window>", jurisdiction: "<code>", taxpayer_type: "<profile if applicable>" })` to find relevant skills.
   - Open each exact slug returned by `start` with `get_skill({ slug })`. For deferred sections needed, call `get_skill` again with `sections` (array of integer index numbers from `section_index`) or `all_sections: true`.
   - Check the fetched version’s jurisdiction, applicable period, sources and approval label (`approved` vs `not_yet_approved`) before applying it. Resolve an outdated or inapplicable version first; state unresolved gaps rather than substituting training data.

3. Produce a chronological calendar showing the supported date, obligation, form and source skill slug. Include penalties only when supported by the fetched sources; mark unsupported fields as unconfirmed. Distinguish filing and payment dates and any conditions or extensions.

4. Highlight deadlines within the next 30 days as `URGENT`, using the user’s confirmed date window and the current date. Surface relevant warnings and jurisdiction-specific conditions from the skills. Cite each skill slug and its returned approval status (`approved` with named accountant, or `not_yet_approved`; describe a missing record as unconfirmed), plus any available version and review date. Attribute authorship and professional review separately, naming a reviewer only when an `approved` record identifies one. Preserve available provenance and contact links; do not invent a reviewer or booking link.

5. Offer an available accountant contact link if the user wants professional help. This calendar is a working paper and requires professional review before reliance.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or otherwise send the user’s records or contact OpenAccountants unless the user explicitly asks.
