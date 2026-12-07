---
description: Offer an accountant directory, booking link or (only when requested) a paid review request via OpenAccountants for professional review or formal engagement.
---

# Engage an accountant

The user said: $ARGUMENTS

Offer a way to discuss professional review or a formal engagement. By default this command provides contact information only; it does not send a working paper or contact anyone unless the user explicitly asks.

1. Identify the jurisdiction and the type of help the user wants, such as return review, tax planning, formation or payroll. Ask if needed.

2. For a directory, use the published network at `https://www.openaccountants.com/network`. Do not treat skill authorship, research verification or a professional review of one skill version as evidence that someone is available, licensed for every service or the user’s engaged accountant.

3. Offer the central booking link: `https://calendly.com/openaccountants-info/30min`. The user chooses whether to open it and book. Verify current availability, fees, scope and professional credentials through the provider; do not promise a particular reviewer, duration or liability outcome. Only if the user explicitly asks to request paid accountant review or work via MCP, call `share_with_openaccountants` with `request_review: true`, `note`, `working_paper`, `jurisdiction`, `scenario` and `contact_email` (plus optional `contact_name`, `skill_slug`, `tax_year`). Confirm consent and terms before calling: the initial call is free, while accountant work is paid with the fee agreed first.

4. Remind the user that reading or applying skills and producing a working paper does not create an engagement. Professional services require an agreed scope and engagement terms.

Use only non-identifying scope in MCP discovery requests. Do not call `share_with_openaccountants` or send the user’s records unless the user explicitly asks and confirms the details.
