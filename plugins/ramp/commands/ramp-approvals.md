---
description: Surface and clear your pending Ramp approval queue (transactions, bills, reimbursements, requests, travel).
---

# /ramp-approvals

Review and act on everything awaiting your approval in Ramp.

Use the `ramp-approval-dashboard` skill to:

1. Fetch transactions, bills, reimbursements, requests and travel requests. Follow
   the dashboard’s pagination instructions for each. Pending reimbursements have
   a limit only. Their `total_count` is an upper bound. Flag incomplete coverage.
2. Group by queue, then currency. Show item counts and sort highest first within
   each currency. Keep bill subtotals separate by `currency` in major units.
   Never combine queues into one monetary total. For card subtotals use signed
   `amount_value` grouped by `amount_currency`. Flag missing pairs as partial.
   Show each travel request’s `total_amount` and any `soft_approval_notice`
   verbatim. Follow `ramp-travel-request-approvals` for travel decisions.
3. For any item the user wants to act on, fetch full details first, then confirm before
   executing. Rejections must include a clear reason. Never blind-approve, and confirm
   before any bulk action.

Follow the steps and tool/command syntax defined in the `ramp-approval-dashboard` skill, and the
`ramp-safety` guardrails for all write actions.
