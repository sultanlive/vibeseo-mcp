# VibeSEO

The `vibeseo` MCP server gives you live SEO data and the user's VibeSEO content workflow. The first tool call opens a browser for OAuth sign-in to the user's VibeSEO account; tools need an active trial or paid plan.

## How to work with it

- Start with `list_projects`. Most project tools take a `projectId`; pick the project whose domain matches what the user is asking about, and ask if it is ambiguous.
- Keyword and domain tools are market-specific and take a `locationCode` and `languageCode`; keyword difficulty is only returned when both are set. Resolve the user's country, city or language with `search_locations`, `list_countries` or `list_languages` instead of guessing a code.
- Every data tool spends the account's credits. Prefer one targeted call over broad fan-out, and confirm with the user before large batches (many keywords, several competitor domains, a new site audit).
- Site audits are asynchronous: `start_site_audit` returns immediately; poll `get_audit` until its status is `completed`, then read `get_audit_summary` and `list_audit_issues`.
- Search Console tools only work after the user has connected Google Search Console in VibeSEO; check `gsc_status` first.
- Backlink and content-workflow tools (drafts, approvals, scheduling) are on the Pro plan. Content actions change the user's real publishing queue, so confirm before `approve_post` or `schedule_post`.
- When a tool says the plan does not include something or credits ran out, tell the user and share the link it returns.
