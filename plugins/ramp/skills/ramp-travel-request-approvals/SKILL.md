---
name: ramp-travel-request-approvals
area: Travel
supported_surfaces: [cli, mcp]
description: |-
  Review, approve, or reject travel booking requests awaiting your approval,
  or withdraw your own travel booking request that is still awaiting approval
  with no reservation. Use when: 'travel requests waiting on me',
  'approve this flight request', 'reject the hotel request',
  'withdraw my travel request', 'cancel my booking request'.
  Already-approved requests are not withdrawable, and withdrawing a request
  never cancels a reservation. For one queue across transactions, bills,
  reimbursements, and travel, use ramp-approval-dashboard.
---

# Travel Request Approvals

## Withdraw Your Own Request

“Delete/cancel/withdraw a booking request” means withdraw that request, not delete
records or cancel a reservation. Do not enter reservation cancellation or partner
support for this intent, even if the request has since been fulfilled.

For a known request identifier, read `GetBookingRequest` directly.
Otherwise find the requested entry with `GetBookings`, reusing known
travel details as filters. Do not use the approver inbox to find the traveler's own requests.
If several entries match, ask which one before acting; never withdraw all matches
unless the user selected each one. For each selected request, read
`GetBookingRequest` and use its `booking_request_id`, `booking_id`,
`request_status`, and `approval.status` as evidence, not the UUID shape or a nested
flight/hotel “processing” label.

Only offer withdrawal when `request_status="REQUESTED"`, `approval.status="PENDING"`,
and `booking_id` is null. An `APPROVED` request is not withdrawable here, even when
`booking_id` is null: do not offer withdrawal or ask for its confirmation. Missing
local reservation linkage does not prove purchase or ticketing has not started.
These are necessary, not sufficient, conditions: the action checks additional
eligibility, including soft approval, bundles, and modifications; a refusal is not
permission to cancel something else.
If already closed, report it without another write. If the lifecycle evidence is
unclear, explain the limitation rather than guessing. A now-fulfilled request
requires a new, explicit reservation cancellation instruction before switching intents.

Every state-changing call is gated on a confirmation you actually received in this
conversation.

1. **Read the current state first.** Fetch what the change would overwrite, and show
   current beside proposed. If the target already holds the requested value, say so and
   make no call.
2. **Present the whole change.** Name what will change, how many items it touches, and
   the exact values that will be written, in the words the product uses. A count with
   no values, or values with no count, is not a complete summary.
3. **Wait for a new turn that authorizes it.** End your turn on the summary. The
   request that opened the conversation is not consent, and neither is a selection, a
   reason, an answer to your own question, impatience, or silence. Only a fresh
   affirmative reply is.
4. **Then call once** and report what the tool returned.

Never confirm and execute in the same turn. Confirmation is permission to attempt the
write — never say or imply that anything changed before a tool result says it did.

Do not open a gate you cannot close: if something in this session blocks the write —
a missing tool, a missing permission, an object that cannot be edited — say that
instead of collecting a confirmation you have no way to spend.


For an eligible request, present it and explain that only the request will be withdrawn,
not a reservation, if it is still eligible when executed. Do not promise to prevent
ticketing. After confirmation, call `TravelRequestAction` with
`action="cancel"`. Report the actual `request_status` and `changed` result. Do not
claim background cleanup is complete or that a reservation was cancelled. A
state-change refusal ends this attempt; do not fall back to reservation tools.

## Approver Decisions

Use `GetPendingTravelRequests` to list flight, hotel, and car rental
requests awaiting the user's approval. The result includes the request ID needed
for an action, booking details, total amount, requester and traveler names, policy
violations, and any soft-approval notice. Present each request separately. Include
the total amount as its own bullet and, when present, show `soft_approval_notice`
verbatim as its own bullet. If `next_page_cursor` is present, pass it back unchanged
to retrieve the next page before claiming to have shown every pending request.

Before taking action, identify exactly one request and decision from the user's
current instruction. A pronoun such as "approve it" or "reject it" is sufficient
only when it unambiguously refers to the exact request shown in the immediately
preceding assistant turn. After completing an action, that request remains the
pronoun's referent: never infer that a subsequent "approve it" means another,
next, or remaining request. Ask which request the user means instead. If rejecting,
ask for a reason when the user has not already provided one.

Call `TravelRequestAction` once with the selected `booking_request_id`,
`action`, and `rejection_reason` when rejecting only after that target-resolution
rule is satisfied.
Report the tool result without claiming success when the request was already
processed or the action failed.

## Tool Interfaces

The procedure uses canonical tool names. Use the interface exposed by the current harness:

| Canonical tool | MCP | CLI |
| --- | --- | --- |
| `GetPendingTravelRequests` | `ramp_get_pending_travel_requests` | `ramp travel request-pending` |
| `TravelRequestAction` | `ramp_travel_request_action` | `ramp travel request-approve` |
| `GetBookings` | `ramp_get_bookings` | `ramp travel bookings` |
| `GetBookingRequest` | `ramp_get_booking_request` | `ramp travel booking-request` |

For MCP, call the mapped tool using the schema supplied by the MCP client. For CLI,
run the mapped command with `--agent` and a non-empty `--rationale`. Use
`ramp tools list --agent` to verify current command names, leaf `--help` for
generated flags, and `ramp tools schema <group> <command> --agent` for the
request-body schema. Do not mix MCP names and CLI commands.
