---
name: jpdd
description: Find Japanese companies, check a JPDD Credit balance, or look up existing registry document orders and open available PDFs through JPDD.
---

# JPDD

Use the JPDD MCP tools for company lookups and access to the connected JPDD account.
If the account is disconnected, JPDD requests authentication, or this conversation
cannot call the required JPDD tool, stop and direct the user to the host's JPDD
connection flow. Wait until that tool is available. For this request, do not
search the web, browse public JPDD pages, use another service, or infer results.

If the local Codex app has no Connect button, tell the user to run
`codex mcp login jpdd` in Terminal, approve the request in the browser,
and retry in a new conversation. Keep account credentials and tokens out of the
conversation.

## Find a company

- If the user supplies a company name or address without a 13-digit Japanese
  corporate number, use `company_search`. For a complete, nonempty result, show
  the candidates in the returned order as a numbered list. Include the official
  name, registered address when available, and corporate number. Ask the user to
  choose explicitly, even if there is one candidate.
- If results are incomplete or ambiguous, explain what the search returned and
  ask for identifying details. If there are no matches, say so. Use the user's
  explicit corporate number or the exact 13-digit number of the selected
  candidate for `company_overview` or to filter existing registry orders.
- If the overview tool reports that the account's viewing quota is exhausted,
  relay the returned limit status.

## Check the balance or an existing order

- Use `credit_balance` for the connected account's Credit balance and any
  membership information it returns.
- Use `registry_orders` to find the connected account's existing orders. If the
  user has supplied the exact order number, use it directly. Otherwise, show the
  matching orders and ask the user to choose one, then pass its exact number to
  `registry_order_status`.
- Relay the returned order status. When a PDF link is available, give the
  returned link to the user and mention its expiry if provided. For an expired
  link, request the status again to check for a current link. When the status
  reports an unavailable order or PDF, state that result.
- This plugin workflow is limited to existing orders. Decline requests to buy
  or generate a new registry document without calling a purchase tool or
  spending Credit.
