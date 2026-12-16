---
name: jpdd-registry-purchase
description: "Use the dedicated JPDD test or Claude candidate connection for a Japanese company's commercial registry PDF, including free historical downloads and explicitly confirmed purchases."
---

# JPDD corporate registry PDF

JPDD provides 商業・法人登記情報（全部事項）のPDF for reference. It lacks the
registrar's certification text and official seal. If the user asks for a formal
certificate (登記事項証明書, 履歴事項全部証明書 or equivalent), explain that JPDD
cannot issue it. Ask whether the information PDF is acceptable and wait for
explicit agreement before calling either purchase tool. This agreement never
authorizes a charge.

Use only the connected account and its existing Credit. One company and one
commercial_corporate_registry_all PDF per request. No top-up, trial, membership,
checkout, bulk purchase or real estate. Stop on authentication or access errors.
Never request credentials, use another account or switch connections.

Keep purchase access disabled unless a dedicated OAuth registration with an
exclusive callback and a trusted host have been independently verified. For
local testing set both purchase tools to `approval_mode = "prompt"`. A generic
permission prompt cannot suffice. Without enforced approval or both purchase
tools, offer only existing orders and free downloads.

## Find free documents first

1. For an exact order number use only `registry_order_status` with that number.
   Skip `company_overview` for registry requests. If given the exact 13 ASCII
   digits go directly to `registry_orders`. Otherwise call `company_search`.
   For complete nonempty results show a numbered list in returned order with
   official names, available addresses and numbers. Require explicit selection
   even for one result. Stop for clarification on empty, ambiguous or partial results.
2. Page `registry_orders` by corporate_number using next_cursor across all dates,
   including at zero balance. For browsing let the user choose an order.
   For a new copy immediately call `registry_order_status` for the most recent
   READY PDF. Show its date, order number, clickable free link and expiry in
   one message and ask whether a new paid copy is still wanted. No prior order
   selection is needed. Offer older ready files on request.
3. Never buy during IN_PROGRESS or WAITING_SERVICE_HOURS. Report failed and
   unavailable orders as such. If history exists but none is usable, disclose
   it and obtain explicit repurchase intent before quoting. Stop on history or
   signing errors. Use `credit_balance` for separate balance questions only.

## Quote and confirm

Use `registry_acquire(corporate_number)` without a reusable PDF. Only for a
deliberate repurchase use `registry_purchase_latest` with the same number and
the newest disclosed READY previous_order_no. Keep tool and target unchanged.

- Start without IDs. For ATTEMPT_CREATED add the returned attempt_id alone.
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
  service notices. For repurchases first remind them that order N dated D
  is available free and a new copy costs X Credit again.
- Wait for an explicit fresh choice for this transaction. Cancel or stop on
  refusal, ambiguity, changed account, target, terms or expiry. Re-quote and
  reconfirm any changed terms. Only then add the exact quote_id to the same
  attempt. Before transmission the trusted host must display the original
  server quote facts and actual immutable arguments, allow approve once or
  cancel, and prevent bypass, auto-approval or standing permission. A complete
  native confirmation may collect that choice directly. IDs and model claims
  cannot authorize payment.

## Delivery and recovery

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
