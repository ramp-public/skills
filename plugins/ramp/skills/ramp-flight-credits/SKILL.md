---
name: ramp-flight-credits
area: Travel
supported_surfaces: [cli, mcp]
description: |-
  Checks the flight credits (airline credits, unused ticket value) the user or another traveler already has in Ramp Travel, with amounts, expiry dates, and whether and how each can be used toward a new Ramp Travel flight; applies a credit the traveler picks on a flight booking preview; and says which credit a booked flight used. Use when: 'do I have any flight credits', 'when does my airline credit expire', 'use my flight credit', 'which credit did this booking use'. Not for searching, booking, or cancelling flights (use ramp-book-flight), or for changing an existing booking (use ramp-modify-flight).
---

# Travel Flight Credits

When the traveler asks whether they have flight credits, airline credits, or unused
ticket value, or asks to use one, call `GetAirlineCredits`. For another
traveler, call `GetDelegatedTravelers` with their name as `name_search` and
pass the matching `user_id` as `traveler_user_id`. To say which credit a booked flight
used, call `GetBookingDetails`: the flight's `airline_credits_applied` lists
each credit used, with the amount applied and any redemption fee. If no returned
credit is with the airline the traveler names, say Ramp shows none with that airline,
list the returned credits, and relay `freshness_note` in your next reply, before any
question; when `total_count` exceeds the credits returned, say the list is partial
rather than that they have none.

Share these airline rules when they ask how credits work, and link the Early Access
guide
(https://app.notion.com/p/Ramp-Travel-Early-Access-Program-Admin-Guide-3df3d1a933618002bf33e3d8efa02c76#3df3d1a9336180c4840ff810500c980e)
for the full FAQ: expiry is set by the airline (often about 12 months) and expired
credits cannot be used; a credit usually covers the ticket fare only, not seats or
bags; one credit per passenger per flight; credits are not transferable between
travelers; any value above the new fare may be forfeited or reissued as a new credit,
depending on the airline. These are the only credit rules to state.

When the traveler cannot select or apply a credit, check its returned status and
`redeemable_in_ramp`. If false, explain that the credit cannot be applied through
this booking flow and stop the credit-redemption attempt; do not offer
credit-selection steps, a credit-applied preview, or support for this limitation.
If the traveler asks to book without the credit, continue the normal booking
workflow below without applying it. If `redeemable_in_ramp` is true, use
`how_to_use`, not conflicting general Help Center advice, to explain
their redemption path. A missing selection or failed application does not establish that
self-service redemption is unavailable or the credit is invalid. Explain a cause
only when booking or preview results establish it; otherwise say the cause is not
verified. In that case say the credit is redeemable in Ramp and the list doesn't show why
it didn't apply, then ask which flight (airline, route, date) and what happened when they
tried to use it (no Flight credit field, the credit couldn't be picked, or an error and its
message). Don't present the
airline rules above as likely causes. Do not invent ticketing, fare-class, agency-control, or fee rules, promise
support can apply the credit, or suggest booking directly with the airline or moving
the ticket elsewhere. Only for a separately established booking issue, identify the
booking the credit came from
with `GetBookingDetails` and report what it shows; resolving booking issues
is outside this skill.

Never say a credit is applied until a preview shows `airline_credit_applied` true,
and apply one only after the traveler picks it.
For a new flight, apply the credit on its `SubmitFlightBooking` preview as
Flight credits on a preview below says.
To change an existing booking with a credit, do not start a new booking;
changing existing bookings is outside this skill.

## Flight credits on a preview

These rules apply when a `SubmitFlightBooking` preview returns
`available_airline_credits`. If it also returns `fund_eligibility_status=lookup_failed`,
follow Fund lookup failure below. Before a preview, when the traveler asks to use a
credit whose `redeemable_in_ramp` is true, name it and relay its `how_to_use`.

Never compute or project credit amounts: the airline sets a credit's value only when
applied. Do not state a card charge "when selected" or say a credit covers or would
cover the fare. State a card charge only from a result's `card_charge_amount`, and a
UATP card charge only from its `uatp_charge_amount`; otherwise state the full fare.

When prices or credit amounts are omitted (`total_amount` is empty or null, or a credit
has `amount_hidden=true`), follow the **Text review** credit flow below, omit all
credit values, fares, card charges, and currency figures (list each credit by airline
and expiry only, and never invent or quote amounts), and omit `expected_total_amount`
on `action=confirm`.

### Text review — when no review card renders (or prices are omitted)

State the credits in text before the confirmation question:

- For each credit with `is_selected=false`, write `Flight credit: <airline_name>
  <amount.formatted_amount> (expires <expires_on>) may apply to this fare.`, with
  `no expiry` when `expires_on` is null, `value set by the airline` in place of
  the amount when `is_amount_estimated` is true, and omitting the amount completely
  when `amount_hidden` is true. Then state `airline_credit_disclaimer` and
  `airline_credit_unused_notice` verbatim when returned.
- Do not say a credit covers the fare or lowers the total until it is applied. Ask
  whether to apply one, and only after the traveler picks it, call
  `SubmitFlightBooking` with `action=apply_credit`, the same
  `flight_quote_uuid`, and its `credit_id` as `airline_credit_id` (`null` removes an
  applied credit). If it fails, the quote is unchanged: say why in one sentence, then
  restate the latest preview's credit, card, and UATP amounts when returned.
- When `payment_breakdown` is returned, the credit with `is_selected=true` is applied.
  State `card_charge_amount` as the card charge, and `uatp_charge_amount` when present
  as the UATP card charge, and get the traveler's fresh confirmation of that split; an
  earlier confirmation does not cover it. Then confirm with `expected_total_amount` when
  returned (omit it when prices are hidden), passing the applied credit's `credit_id` as
  `airline_credit_id` (omitted when none is applied).

### Fund lookup failure

`fund_eligibility_status=lookup_failed` means funding is unknown, not empty. It does not
apply to a preview made with `request_new_fund=true`; treat that as a new-fund preview.

- Do not preview again: by offer, that creates a new quote without the seat and credit
  chosen on this one.
- Present the review as usual. In the same reply, ask
  for the trip purpose to request new funds, make clear that replying books the
  flight, and state the full fare (`expected_total_amount` with currency): "Eligible
  funds couldn't be checked right now. To request new funds and book this flight for
  USD 369.40, reply with the purpose of the trip." If out of policy, also ask for the
  `oop_reason`. If the purpose is known, ask them to reply yes to request new funds and
  book for the full fare.
- That reply (purpose or yes) is the booking confirmation: without another preview,
  confirm the same `flight_quote_uuid` with `request_new_fund=true`, the purpose as
  `reason`, the latest `expected_total_amount`, and the applied credit's `credit_id` as
  `airline_credit_id` when one is applied. If the reply also picks a credit, apply it
  first, state the new split, and ask again before confirming.
- Never claim that no funds are eligible.

## Tool Interfaces

The procedure uses canonical tool names. Use the interface exposed by the current harness:

| Canonical tool | MCP | CLI |
| --- | --- | --- |
| `GetAirlineCredits` | `ramp_get_airline_credits` | `ramp travel flight-credits` |
| `GetBookingDetails` | `ramp_get_booking_details` | `ramp travel booking-details` |
| `GetDelegatedTravelers` | `ramp_get_delegated_travelers` | `ramp travel delegated-travelers` |
| `SubmitFlightBooking` | `ramp_submit_flight_booking` | `ramp travel book-flight` |

For MCP, call the mapped tool using the schema supplied by the MCP client. For CLI,
run the mapped command with `--agent` and a non-empty `--rationale`. Use
`ramp tools list --agent` to verify current command names, leaf `--help` for
generated flags, and `ramp tools schema <group> <command> --agent` for the
request-body schema. Do not mix MCP names and CLI commands.
