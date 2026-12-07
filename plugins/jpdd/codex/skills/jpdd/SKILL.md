---
name: jpdd
description: "JPDDは、日本企業の情報を検索・調査するためのプラットフォームです。さまざまな情報源の情報を企業ごとに整理し、関連づけています。繰り返し検索する手間を省き、取引先や提携先、気になる企業について手軽に調べられます。"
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
- Relay the returned order status and the PDF link's expiry when provided.
  When this `registry_order_status` result contains a separate
  `<download_url>…</download_url>` text block, copy the tagged short URL into
  a clickable Markdown link such as `[Download PDF](URL)`. If the block is
  absent, use the same response's `structuredContent.download_url` if it is
  a short URL. A short URL must match
  `^https://jpdd\.ai/api/downloads/[A-Za-z0-9_-]{21}[AQgw]$` in full.
  If the tagged URL and the structured URL are both present, they must match
  exactly. If the tagged or purported short URL is invalid, or the values
  disagree, request the status again for a fresh link.
- With an older server, when `download_delivery` is `card`, direct the user
  to the JPDD card. If
  opening the PDF fails, tell them to use the card's **Copy original link**
  button. The card has the original URL, so omit it from the chat reply.
- When an older `registry_order_status` result returns a raw download URL,
  show the exact string on one line in a plain code block. Preserve every
  character, including percent escapes and the full query string. Do not
  decode, re-encode, shorten, wrap in a Markdown link, or add punctuation.
  If the result contains no URL, do not reconstruct one from earlier messages.
- For an expired link, request the status again to check for a current link.
  When the status reports an unavailable order or PDF, state that result.
- This plugin workflow is limited to existing orders. Decline requests to buy
  or generate a new registry document without calling a purchase tool or
  spending Credit.
