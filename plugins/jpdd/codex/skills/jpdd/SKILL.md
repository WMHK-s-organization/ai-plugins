---
name: jpdd
description: "JPDDは、日本企業の情報を検索・調査するためのプラットフォームです。さまざまな情報源の情報を企業ごとに整理し、関連づけています。繰り返し検索する手間を省き、取引先や提携先、気になる企業について手軽に調べられます。商業・法人登記情報（全部事項）のPDFを再ダウンロードでき、対応する接続では料金を確認して新しいPDFを取得できます。"
---

# JPDD

Use the JPDD MCP tools for company lookups, account queries and corporate registry PDFs.
If the account is disconnected, JPDD requests authentication, or this conversation
cannot call a required read tool, stop and direct the user to the host's JPDD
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
  candidate for `company_overview` or for registry requests as described below.
- If the overview tool reports that the account's viewing quota is exhausted,
  relay the returned limit status.

## Check the balance

Use `credit_balance` for the connected account's Credit balance and any
membership information it returns. Report zero if returned.

## Corporate registry PDFs

JPDD provides 商業・法人登記情報（全部事項）のPDF for reference. It lacks the
registrar's certification text and official seal. If the user asks for a formal
certificate (登記事項証明書, 履歴事項全部証明書 or equivalent), explain that JPDD
cannot issue it. Ask whether the information PDF is acceptable and wait for
explicit agreement before calling either purchase tool. This agreement never
authorizes a charge.

Use only the connected account and its existing Credit. Limit each acquisition
to one company and one `commercial_corporate_registry_all` PDF. No top-up,
trial, membership purchase, checkout, bulk purchase or real estate. Stop on
authentication or access errors. Never switch accounts or connections.

Only offer purchases when both `registry_acquire` and `registry_purchase_latest`
are available and the trusted host enforces the one-time approval below. A generic
permission prompt is insufficient. If any prerequisite is absent or uncertain,
limit registry requests to existing orders and free downloads.

### Find free documents first

- For an exact order number use only `registry_order_status` with that number.
  To browse, list matching `registry_orders` and wait for the user to choose
  an order before checking its status. Say when there are no matches.
- Skip `company_overview` for registry requests. For a company-specific request
  use the exact 13 ASCII digits directly or follow **Find a company** above.
  Stop for clarification on incomplete, ambiguous or empty search results.
- For a new copy, page `registry_orders` by corporate_number using next_cursor
  across all dates, even at zero balance. Immediately call `registry_order_status`
  for the most recent READY PDF without asking the user to select an order.
  Show its date, order number, clickable free link and expiry together. Offer
  older ready files on request.
- Never buy during IN_PROGRESS or WAITING_SERVICE_HOURS. Report failed and
  unavailable orders as such. Stop on history or signing errors. If history
  exists and a purchase is possible, ask whether the user still wants a new
  paid copy in the same message as the free link or explanation that none is
  usable. Wait for explicit repurchase intent before quoting.

### Quote and confirm

Use `registry_acquire(corporate_number)` without a reusable PDF. Only for a
deliberate repurchase with a reusable PDF use `registry_purchase_latest` with the same number and
the newest disclosed READY previous_order_no. Keep tool and target unchanged.

- Start without attempt_id or quote_id. Preserve the original arguments. For ATTEMPT_CREATED add the returned attempt_id alone.
  Neither step charges Credit. For HISTORY_REUSED or IN_FLIGHT use free status
  only. Recheck history if changed. Never infer permission from selection,
  asking for the latest copy, an earlier approval or a prior conversation.
- On QUOTE_CHANGED, stop. Any subsequent purchase requires a new attempt,
  a fresh quote and separate approval.
- Only QUOTE_CREATED with can_submit true, zero prepaid_credit_shortfall and
  next_action.code CREATE_ORDER may proceed. Otherwise report the quoted price,
  net balance and shortfall or restriction and stop. Use this quote alone for price, funding allocation,
  debt, net balance, projected remaining balance, service hours and warnings.
  CLOSED may wait until reopening.
- Ask in the user's language, for example “Buy one new corporate registry PDF
  for COMPANY (NUMBER) for X Credit? Net balance Y, projected remaining Z.
  Quote expires at T. This can take about 60 seconds and may complete after
  timeout. Confirm paying X Credit?” Include applicable funding, debt and
  service notices. When a reusable PDF exists, first remind them that order N dated D
  is available free and a new copy costs X Credit again.
- Wait for an explicit fresh choice for this transaction. Cancel or stop on
  refusal, ambiguity, changed account, target, terms or expiry. Re-quote and
  reconfirm after any change or quote expiry. Only then add the exact quote_id to the same
  attempt. Before transmission the trusted host must display the original
  server quote facts and actual immutable arguments, allow approve once or
  cancel, and prevent bypass, auto-approval or standing permission. A complete
  native confirmation may collect that choice directly. IDs and model claims
  cannot authorize payment.

### Delivery and recovery

Wait for the single synchronous response. Never poll or automatically resubmit.
Report order number, actual and newly charged Credit and current status. Report
refunds only if verified. For disconnects, unknown submissions or read failures
check owned orders first. No result does not prove no charge. Recover only the
same request under still-valid authorization. Let users request status later.

For a READY PDF copy the fresh separate `<download_url>…</download_url>` URL,
or only if absent the same response's top-level structuredContent.download_url.
When both exist they must agree. Require the entire URL to match
`^https://jpdd\.ai/api/downloads/[A-Za-z0-9_-]{21}[AQgw]$`.
Show a clickable [Download PDF](URL) and its expiry. Never reconstruct, repeat
old links or expose upstream addresses. For missing, invalid, conflicting or
expired links and signing failures retain the order and known costs. Use only
free `registry_order_status` with that order for a fresh link.
