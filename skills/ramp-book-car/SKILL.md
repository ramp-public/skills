---
name: ramp-book-car
area: Travel
supported_surfaces: [cli, mcp]
description: "Finds, compares, and books rental cars through Ramp Travel, including airport pickups and one-way rentals, and cancels an existing car rental after confirmation. Use for rental car or car hire requests ('get me a car at AUS Tuesday to Friday', 'cancel my Hertz rental'); not for changing an existing rental, rideshares, or chauffeured rides."
---

# Book a Rental Car

The user describes a rental in plain words. Turn that into `ramp travel` commands (CLI) or
MCP tool calls, run them, and show clean results. Never show or ask the user to type a CLI
command or tool name; talk like a travel helper (`Searching cars at Austin airport, Mar 3-6...`),
not about tools or flags.

The steps, checklists, field names, and command names in this guide are your internal
scaffolding; never surface them to the user. Reason through them silently. Never mention this
skill, its instructions, whether you are following it, or how an internal tool name maps to a
CLI command. Give only concise, user-relevant action and result updates.

## Prerequisites

- **CLI:** `ramp` CLI installed and logged in (`ramp auth login`).
- **MCP:** Ramp MCP server connected. Tools are called by their CamelCase names
  (`SearchCarRentals`, `SubmitCarRentalBooking`, `SubmitCarCancellation`, etc.).

Rental car tools are enabled per business. Verify names with `ramp tools list --agent`, use the
leaf command's `--help` for flags, and `ramp tools schema` for request-body schemas; on MCP, use
the connected server's tool descriptions and input schemas. Those contracts, not the examples
below, determine how to supply arguments. If a rental car tool is missing, say rental car
booking isn't available for this account here and point the traveler to Ramp Travel in the web
app; do not substitute another tool.

## Check booking availability first

Before saying car booking is available, collecting rental details, or starting a new search,
call `GetBookingServiceStatus` (MCP) or `ramp travel status` (CLI). Check again for a new booking
flow or a retry after a disruption; an earlier flow's result is stale.

CLI:
```bash
ramp travel status --output json \
  --rationale "check car booking availability before the Austin rental, Mar 3-6"
```

MCP:
```json
{
  "rationale": "check car booking availability before the Austin rental, Mar 3-6"
}
```

Call `GetBookingServiceStatus` with the above.

Use `car_booking_status` and share its `message` and `note` before intake questions. If
`is_down` is true, stop car intake, search, and booking, and do not suggest the web app as a
workaround for the same outage. If it is false, share any advisory and continue. Do not block
cars because flights or hotels are down, invent a recovery time, or repeat an unchanged warning
on every turn. If the check fails, say availability could not be verified; do not claim an
outage or normal service.

## Scope and safety

- **Never post-process command output.** Read IDs and fields straight from the JSON response.
  Don't pipe output through `grep`, `jq`, `python`, or any other shell filter, and don't write it
  to temporary files.
- Use `ramp travel cars` (CLI) / `SearchCarRentals` (MCP) to search, and `ramp travel book-car`
  (CLI) / `SubmitCarRentalBooking` (MCP) to preview and book. Cancel with `ramp travel
  cancel-car` (CLI) / `SubmitCarCancellation` (MCP).
- Always use `--output json` (CLI); MCP callers receive structured JSON directly. Build readable
  tables instead of showing raw JSON.
- Always include a rationale that names the pickup place and rental dates.
- Present offers, funds, and the booking review as Markdown tables. Every option table starts
  with a `#` column, numbered `1`, `2`, `3` with no gaps and restarted for each new table, so the
  traveler can reply with a number ("book #2"). Keep a private `#`→`offer_id` map for the latest
  table; never print IDs.
- On the CLI, ID fields (`traveler_user_id`, `trip_id`, `car_offer_id`, `car_quote_id`,
  `spend_allocation_id`, `booking_id`, `booking_request_id`) and list filters (`car_types`,
  `preferred_companies`, `pay_types`, `pickup_counter_types`) go in one `--json '{...}'` object,
  which the CLI merges with the other flags. Read IDs from the prior JSON response and pass the
  exact literal value in the next call.
- Omit optional arguments whose defaults match the request, and never send placeholder, empty,
  null, or "no preference" values in a filter.
- Always follow this order: `cars` → traveler picks an offer → `book-car` preview → explicit
  approval → `book-car --confirm`.
- A car booking spends real money. Always preview first and wait for explicit confirmation.
  Never reuse an amount from search as `expected_total_amount`; use only the latest preview's
  exact `expected_total_amount`.
- Never expose offer, quote, fund, loyalty program, traveler, trip, or booking IDs.

## Resolve the traveler

For self-booking, omit `traveler_user_id` everywhere. Only book for another person when the
requester explicitly asks. Resolve that person among the people the requester can book for:

CLI:
```bash
ramp travel delegated-travelers --name_search "Taylor Smith" --output json \
  --rationale "resolve the traveler for the Austin rental car, Mar 3-6"
```

MCP:
```json
{
  "name_search": "Taylor Smith",
  "rationale": "resolve the traveler for the Austin rental car, Mar 3-6"
}
```

Call `GetDelegatedTravelers` with the above.

Use the matching entry's `user_id` as `traveler_user_id`. If several people match, ask the
requester to choose. If none match, say you couldn't find them among the people the requester
can book for and ask for a Ramp email or exact name; never silently switch to the requester. If
`results_truncated` is true, narrow `name_search`. Pass the same `traveler_user_id` to the
profile check, the new search, the resume call when `next_action` includes it, and both booking
calls.

## Check the traveler profile

Rental companies refuse drivers below their minimum age, so the driver's profile must be
complete. Before the first booking preview, check it:

CLI:
```bash
ramp travel profile --output json \
  --rationale "check the driver profile for the Austin rental car, Mar 3-6"
```

MCP:
```json
{
  "rationale": "check the driver profile for the Austin rental car, Mar 3-6"
}
```

Call `GetTravelerProfile` with the above (add `traveler_user_id` for delegated booking).

If `has_profile` is false, or first name, last name, email, phone number, date of birth, or ID
gender is missing, ask for every missing detail in one message. Saving them changes the
traveler's Ramp profile for future trips, so read the values back, say which traveler's profile
will be updated, and wait for an explicit yes. Only then call `ramp travel profile-update` (CLI) /
`UpdateTravelerProfile` (MCP) for that traveler with only the confirmed fields. If the requester
declines, stop before preview: the rental can't be booked without a complete profile. Continue
only after the update succeeds. Never change a profile value, such as the date of birth, to pass a
rental company's age check.

## Gather the rental

Required details are the pickup place, pickup date, and dropoff date. The dropoff place defaults
to the pickup place. Resolve relative dates to `YYYY-MM-DD` and repeat the pickup and dropoff
dates and times back before searching. Never assume a rental length: the search has no default
dropoff date. Use only dates the traveler stated or explicitly confirmed for this rental; dates
inferred from a flight, hotel, or trip are proposals that need the traveler's confirmation first.
Ask for all missing required details in one message.

**Times.** Times are the counter's local time and change the price, which counters are open, and
the number of rental days. Use the times the traveler states. When none is given, the search uses
10:00 for both pickup and dropoff; say so in the restatement so the traveler can correct it.

**Pickup and dropoff place.**

- Pass an airport the traveler names as `pickup_airport_code` (IATA code). When a city has several
  airports and the traveler said only "the airport", ask which one.
- Pass any other place (city, neighborhood, address, hotel, or landmark) as `pickup_location`, in
  the traveler's words plus the city. A traveler who rules the airport out ("not the airport",
  "downtown") also gets `pickup_counter_types: ["Non-Airport Location"]`.
- Never pass both an airport code and a location for the same end of the rental.
- Pass `dropoff_airport_code` or `dropoff_location` only for a one-way rental that returns the car
  somewhere else; otherwise omit both.

### Office and headquarters pickups

When the pickup or dropoff references the traveler's company office, HQ, or headquarters, resolve
it with `ramp travel offices` (CLI) / `GetOfficeLocations` (MCP) before searching:

CLI:
```bash
ramp travel offices --output json \
  --rationale "resolve the company office for the rental car pickup, Mar 3-6"
```

MCP:
```json
{
  "rationale": "resolve the company office for the rental car pickup, Mar 3-6"
}
```

Call `GetOfficeLocations` with the above.

If more than one `office_locations` entry could match, ask the traveler to choose; never infer an
office. Entries carry only a `display_name` and coordinates, and car search takes no
coordinates. When the chosen office's `display_name` names a specific place (for example "Austin
HQ, 600 Congress Ave"), pass it as `pickup_location` (or `dropoff_location`). When it is null or
doesn't identify a city or address (for example "Main Office"), ask the traveler for the office's
address or neighborhood instead of guessing. When the traveler means the company's registered
address, pass `company_address` as a street address. Never show coordinates. For an office that
isn't the traveler's company's, such as a client's, pass its street address directly.

## Search cars

Start the search once the required details are settled. Leave `wait_for_results` at its default
(true) so the call returns offers or a bounded timeout:

CLI:
```bash
ramp travel cars --output json \
  --pickup_airport_code AUS --pickup_date 2026-03-03 --pickup_time 15:30 \
  --dropoff_date 2026-03-06 \
  --rationale "search rental cars at AUS for the Austin trip, Mar 3-6"
```

MCP:
```json
{
  "pickup_airport_code": "AUS",
  "pickup_date": "2026-03-03",
  "pickup_time": "15:30",
  "dropoff_date": "2026-03-06",
  "rationale": "search rental cars at AUS for the Austin trip, Mar 3-6"
}
```

Call `SearchCarRentals` with the above.

Set a filter or sort only when the traveler asked for it:

- "cheapest" → `sort: "LOWEST_PRICE"`; "closest counter" → `sort: "SHORTEST_DISTANCE"`;
  otherwise keep the default recommended sort.
- A named class → `car_types` (`Standard`, `SUV`, `Van`, `Pickup Truck`, `Luxury`). `Standard`
  covers economy through full-size, so "something small" is not a filter.
- A named rental company → `preferred_companies`. It ranks those companies first and never
  removes others; say so if the traveler expects only that company.
- "free cancellation" → `free_cancellation_only: true`; "unlimited miles" →
  `unlimited_mileage_only: true`; "pay now" → `pay_types: ["PREPAID"]`; "pay at the counter" →
  `pay_types: ["POSTPAID"]`; "only in-policy cars" → `in_policy_only: true`.
- "in the terminal" → `pickup_counter_types: ["Within Airport"]`; "shuttle is fine" →
  `pickup_counter_types: ["Within Airport", "Shuttle"]`.

On the CLI, put list filters in `--json` and pass `sort` as the `--sort` flag, for example
`--sort LOWEST_PRICE --json '{"car_types": ["SUV"], "preferred_companies": ["Hertz"]}'`.

Don't ask preference questions before searching; apply the ones the traveler volunteers. If a
result still has `status: "searching"`, call once more with its `next_action.arguments` and every
known filter. Never poll in a loop or sleep.

**Refine, page, or restart.**

- A change to class, company, cancellation, mileage, payment timing, counter placement, policy
  filter, or sort refines the same search: call again with the same `job_id` (CLI: `--job_id`)
  and the complete cumulative filters. Place and date fields are ignored with `job_id`; omit them.
- A change to places, dates, times, or traveler invalidates the results: start a fresh search
  without `job_id` and discard every earlier offer number.
- A request for more cars is pagination, never a new search: call with the same `job_id`,
  filters, and sort, and pass `cursor` as its field description directs. Skip offers already
  shown (by `offer_id`).
- An unknown or expired `job_id` error means start a fresh search with the same places, dates,
  and filters.

If the search returns an error, relay its message. For an unknown airport or unresolvable place,
ask for a clearer place. On a timeout, say availability is unknown and nothing was booked; offer
to retry but wait for the traveler to ask. Never describe a timeout as no cars.

## Present the offers

Read the result's `assistant_note` and follow it; never show it to the traveler. When
`dropoff_counter_notice` is present, say first where these offers return the car and why, and
offer a fresh search with an earlier dropoff time. Then render the offers as one Markdown table
in returned order (bookable offers first, blocked offers last):

| # | Company | Car | Total | Rate | Payment | Pickup counter | Policy | Notes |
|---|---------|-----|-------|------|---------|----------------|--------|-------|
| 1 | Hertz | Toyota Corolla or similar (Economy Car) | $153 | $42 per day | Pay at pickup | Car at airport, AUS | In policy | Free cancellation; unlimited mileage |

- Fill the total, rate, payment, and counter cells as `assistant_note` directs, with amounts and
  `placement` exactly as returned. Note the dropoff counter only when it differs.
- **Policy:** `policy_display` verbatim. `in_policy: null` means the policy check was still
  running; never call that offer in or out of policy. Mention `warnings` verbatim; an in-policy
  offer with warnings is still bookable without a reason.
- **Notes:** "Free cancellation" when `free_cancellation` is true, "Unlimited mileage" when
  `unlimited_mileage` is true, "Company preferred" when `is_preferred` is true, and seats or bags
  when the traveler asked. Show `-` when none apply.
- Offers with `is_blocked: true` can't be previewed or booked. Show them last, with
  `blocked_reasons` verbatim, and surface `blocked_options.message` once.

After the table, say how many offers are shown (out of `total_count` only when `in_policy_only`
is false), at most one policy caveat, and ask the traveler to pick a number. Use `pay_type_counts` and `company_counts`, never one
page, to answer how many offers a payment timing or company has. When the result has
`web_search_url`, end with exactly `[See all results](<web_search_url>)`.

## Preview the selected offer

When the picked offer is out of policy (`in_policy: false` or non-empty `policy_violations`), ask
first what approvers should know about why the traveler needs this car, naming the violation in
plain words, and end the turn. Keep their exact words as `oop_reason`; never write or suggest a
reason yourself.

Then preview with the picked `offer_id` as `car_offer_id`. Omitting `--confirm` is the preview:

CLI:
```bash
ramp travel book-car --output json \
  --json '{"car_offer_id": "<selected_offer_id>"}' \
  --rationale "preview the selected Hertz rental at AUS, Mar 3-6"
```

MCP:
```json
{
  "car_offer_id": "{selected_offer_id}",
  "rationale": "preview the selected Hertz rental at AUS, Mar 3-6"
}
```

Call `SubmitCarRentalBooking` with the above. Add `traveler_user_id` for delegated booking,
`trip_id` only when the traveler chose an existing trip, and `oop_reason` when collected.

The preview re-prices the offer and returns a `car_quote_id` (the quote to confirm), an
`expected_total_amount` (the exact amount to confirm with), and `review_details`. When
`price_changed_since_search` is true, say the price changed and show only the preview's amounts.
If the preview says the quote expired or wasn't found, run a fresh search and have the traveler
pick again. If it says the company doesn't rent to drivers of the traveler's age, offer other
offers and note that the profile's date of birth drives that check. If booking rules block the
offer, return to the bookable offers.

Present `review_details` as a Markdown table:

| Detail | Value |
|--------|-------|
| Traveler | Taylor Smith |
| Car | Hertz - Toyota Corolla or similar (Economy Car, Automatic, 5 seats, 2 bags) |
| Pickup | Car at airport, AUS - Tue Mar 3, 3:30 PM (counter open 6:00 AM-11:00 PM) |
| Dropoff | Same counter - Fri Mar 6, 10:00 AM |
| Total | $152.09 (taxes and fees $31.20) |
| Payment | Pay at pickup: $0 at booking, $152.09 at pickup |
| Cancellation | Free cancellation |
| Mileage | Unlimited mileage |
| Policy | In policy |
| Approval | No approval needed |
| Spend from | Client Travel (recommended) |

- Fill it from the latest preview's `review_details`, with display values exactly as returned.
  Omit null values; never say a field is null.
- Repeat `security_deposit_note` and every `checkout_disclaimers` entry; they cover
  payment and what the counter requires.
- **Policy:** in or out of policy, every `policy_violations` entry, and any `warnings`.
- **Approval:** `approval_display_status` verbatim; don't infer approval wording from
  `requires_approval` or `approval_steps`.
- **Loyalty:** a matching saved program from `loyalty_programs` with only the last four
  characters of its `loyalty_number`.
- **Payment:** when the rental is direct-billed or covered by the host company, show only
  `payment_display`, without the amounts at booking and pickup.
- **Arrival flight:** when `arrival_flight_display` is set, show it under the pickup.

### Funding

- When `direct_billing_applied` is true, the rental is billed to the company's direct billing
  account: show "Billed to the company's direct billing account" and send no fund.
- When the preview's `message` says no existing fund or fund selection is needed, send no fund and
  tell the traveler how `message` says the rental is paid. If `message` says not to mention travel
  cards or funds, leave out "Spend from" and don't mention them.
- Otherwise the booking needs an eligible existing fund. If no fund was selected, the preview
  uses `recommended_fund_uuid`; label that fund `(recommended)`. A fund the traveler picked never
  gets the label; the preview echoes it as `selected_fund_uuid`. When the traveler wants to
  choose, show `eligible_funds` as a table (`#`, Fund, Available balance, Spending limit) and
  keep a private `#`→`fund_uuid` map. When `is_booker_fund` is true, say the requester's card is
  charged, not the traveler's.
- To change the fund, re-preview with the chosen `fund_uuid` as `spend_allocation_id`; its
  approvals may differ.
- `fund_eligibility_status: "none_eligible"`, or a preview error saying the traveler has no
  eligible travel fund, means they must get an approved travel fund before booking. Car rentals
  can't request a new fund here (`request_new_fund` must stay false), so tell them that and stop;
  don't retry the preview.
- `fund_eligibility_status: "lookup_failed"` means funding is unknown, not empty. Preview again
  once with the same inputs; if it still fails, say funds couldn't be checked and booking can't
  proceed now. Never confirm a `lookup_failed` preview.

### Arrival flight

When the preview has `collects_arrival_flight: true`, the pickup counter may refuse the booking
without the driver's arrival flight. The flight is optional. Ask about it once per selected offer,
as the only question of a turn and before the confirmation question: with
`suggested_arrival_flight`, ask whether to send its `display_name`; otherwise ask for the airline
and flight number and say they can book without it. Never invent or complete a flight. When the
traveler gives or confirms one, re-preview with `car_arrival_flight` (`airline_code` and
`flight_number`). When they decline or don't know it, keep the current preview and go to the
confirmation question. `collects_arrival_flight` stays true after either answer, so don't ask
again unless the traveler picks another offer. Never ask about a flight when
`collects_arrival_flight` is false.

### Loyalty

If `loyalty_program_names_to_offer` is non-empty and this is a self-booking, offer to save one of
those exact program names with the membership number the traveler provides, using `ramp travel
loyalty-program-set` (CLI) / `SetTravelerLoyaltyProgram` (MCP), then re-preview so the quote
carries the membership. Never offer it when the list is empty, and never save loyalty for a
delegated traveler.

### Ask for confirmation

Any change after a preview (fund, arrival flight, saved loyalty, or price) needs a re-preview:
call `SubmitCarRentalBooking` again without `confirm`, with the latest `car_quote_id`, the changed
input, and every other input the latest preview used (`traveler_user_id`, `trip_id`,
`spend_allocation_id`, `car_arrival_flight`, `oop_reason`). The preview doesn't remember earlier
inputs: omitting a selected fund falls back to the recommended one, and omitting the flight drops
it. Present the refreshed result. A different offer, place, date, time, or traveler
needs a fresh search instead. Approval of an earlier preview never covers a later one.

Finish with one explicit confirmation question naming the car, company, pickup and
dropoff, all-in total, payment timing, cancellation terms, policy and approval state, funding, and
the out-of-policy reason when applicable. Stop and wait for a clear yes. The original request, an
offer pick, a reason, a fund choice, or an instruction not to ask questions is not confirmation.

## Confirm only after explicit approval

Use the latest preview's `car_quote_id`, copy its `expected_total_amount` verbatim with no
currency symbol, and keep the same traveler, trip, arrival flight, and funding:

CLI:
```bash
ramp travel book-car --confirm \
  --expected_total_amount <preview_expected_total_amount> --output json \
  --json '{"car_quote_id": "<latest_car_quote_id>",
    "spend_allocation_id": "<fund_uuid_from_latest_preview>"}' \
  --rationale "book the previewed Hertz rental at AUS, Mar 3-6; traveler approved the preview"
```

MCP:
```json
{
  "car_quote_id": "{latest_car_quote_id}",
  "confirm": true,
  "expected_total_amount": "{preview_expected_total_amount}",
  "spend_allocation_id": "{fund_uuid_from_latest_preview}",
  "rationale": "book the previewed Hertz rental at AUS, Mar 3-6; traveler approved the preview"
}
```

Call `SubmitCarRentalBooking` with the above.

- `spend_allocation_id`: the fund from the latest preview (the recommended UUID when the preview
  auto-selected it). Omit it only when `direct_billing_applied` is true or the preview says no
  existing fund or fund selection is needed.
- `oop_reason`: required when the latest preview's `in_policy` is false; pass the traveler's
  words. If the policy violations changed after a re-preview, check the reason still applies.
- `traveler_user_id`, `trip_id`, `car_arrival_flight`: the same values the latest preview used.
- `reason`: optional trip purpose shown to approvers; include it only when the traveler gave one.

If the confirmation fails for any reason, stop. Relay the error's `message`, follow its guidance,
and never retry, change parameters, or book another offer without a fresh preview and a fresh
explicit confirmation. A changed total means preview again; an error saying a booking request
already exists for this quote means check `travel bookings` instead of submitting again.

### If the booking is held for approval in Ramp

Some businesses require the user to approve a money-moving agent action in Ramp before it runs.
Then the confirmation succeeds (the CLI exits 0) but returns a hold instead of a booking:
`status` (`pending`), `held_tool_call_id`, `approval_url`, `expires_at`, and a `message` saying
nothing has happened yet.

**No idempotency key.** `book-car` (CLI) and `SubmitCarRentalBooking` (MCP) have no idempotency
option today, so a repeated confirmation isn't tied to the hold and can ask the user to approve a
second booking. Never repeat the confirmation; find the result as described below.

- Tell the traveler the booking is waiting for their approval in Ramp, give them `approval_url`,
  and say nothing is booked until they approve it there. Mention when the approval expires.
- Approving in Ramp runs this exact booking once. Don't preview or confirm a different offer
  while it is pending.
- After they say they approved it, find the result. The hold carries no booking ID, so call
  `travel bookings` / `GetBookings` with the pickup city, the pickup date as `travel_date`,
  `include_failed: true`, and the same `traveler_user_id`, and look for a car entry with the previewed company and the exact
  previewed pickup and dropoff date and time. This is the only place to match by company and
  times. If exactly one entry matches, say it is most likely this booking but the match isn't
  certain, and check it with booking details as "Verify the booking request" describes. If none
  or several match, say you can't confirm the result yet and point the traveler to
  `approval_url`, where they can see the approval's status; don't call it booked.
- If they cancel it or it expires, nothing was booked; start again from a fresh preview if they
  still want the car.
- If the hold's `status` is already `cancelled`, `expired`, or another final state, relay its
  `message` and don't retry.

### After a successful confirmation

`booked: true` means a booking request was created, not that the rental company confirmed the
reservation. Present `booking.outcome`, `booking.total_amount`, and `booking.next_steps`, plus
`approval_display_status` verbatim:

- `pending_approval`: waiting for an approver; not booked yet.
- `processing`: approved or under soft review; the reservation isn't confirmed yet. When
  `booking.soft_approval_window_end` is present, render it verbatim. A car usually reaches
  `fulfilled` within about a minute, so recheck booking details a few times yourself before asking
  the traveler to come back later.
- `fulfilled`: the reservation is confirmed.
- `failed`, `rejected`, or `cancelled`: say so and relay the reason; do not retry on your own.
  For `failed`, don't claim nothing was reserved or charged unless the result says so.

Restate the payment timing: a prepaid rental is charged at booking, a pay-at-pickup rental at the
counter, plus any security deposit note. Never call the rental confirmed unless the result or a
later lookup says so.

## Verify the booking request

Look the request up by the confirmation's `booking.booking_request_id`:

CLI:
```bash
ramp travel booking-details --output json \
  --json '{"booking_request_id": "<booking_request_id>"}' \
  --rationale "verify the Austin rental car booking request, Mar 3-6"
```

MCP:
```json
{
  "booking_request_id": "{booking_request_id}",
  "rationale": "verify the Austin rental car booking request, Mar 3-6"
}
```

Call `GetBookingDetails` with the above.

The result resolves the request and, once the rental company has a reservation, its `booking_id`.
Report `request_status` and the car reservation status as returned, and keep the `booking_id`
for later questions or cancellation. Without a `booking_id`, Ramp hasn't confirmed a reservation;
that alone doesn't prove the rental company has none (a failed request can still leave one, or a
charge), so say the reservation isn't confirmed rather than that nothing was reserved. Never
call it confirmed from `booked: true` alone.

To list or link the traveler's rentals, call `travel bookings` / `GetBookings` with the pickup
`city` and `travel_date` (and `traveler_user_id` for delegated booking). An unfulfilled request
appears with its `booking_request_id`; a reserved rental appears with its `booking_id`, so match
this booking by the `booking_id` from booking details, never by company or dates. Link a rental
with its `booking_link` as returned. If it is missing, retry once with `include_failed: true`; if
it is still missing, say verification couldn't find it. If `results_truncated` is true, add a
filter and retry. The bookings response uses uppercase states:

- `CONFIRMED`: the reservation is confirmed; internal approval may still be pending, so don't
  infer that it is complete.
- `PENDING_APPROVAL`: awaiting approval, not booked.
- `PROCESSING`: fulfillment is still processing. A car usually reaches `FULFILLED` within about a
  minute, so recheck booking details a few times yourself before handing back to the traveler.
- `FAILED`: show `error_message`; address it before a new booking attempt.
- `CANCELLED` or `REJECTED`: report it as such.

## Cancelling a car rental

Cancelling can forfeit money, so it follows the same preview → explicit yes → confirm discipline
as booking. `ramp travel cancel-car` (CLI) / `SubmitCarCancellation` (MCP) always cancels the
entire rental.

### Identify the exact rental first

Never guess which rental to cancel. Look it up with `travel bookings` / `GetBookings` (same
`traveler_user_id` for a delegated traveler), passing every known `city` and `travel_date`, and use
the matching car entry's `booking_id`. If more than one rental could match ("cancel my Austin
car"), show the likely matches and ask which one. If the traveler pastes an ID this conversation's
lookup never returned, look the rental up first. An entry with only a `booking_request_id` is
still being booked; cancellation reports that rather than cancelling, so tell the traveler to wait
until it is confirmed.

### Preview the terms (read-only)

Always call without `--confirm` first. This cancels nothing and returns the current terms and a
`preview_id`:

CLI:
```bash
ramp travel cancel-car --output json \
  --json '{"booking_id": "<booking_id>"}' \
  --rationale "preview cancellation terms for the Austin Hertz rental, Mar 3-6"
```

MCP:
```json
{
  "booking_id": "{booking_id}",
  "confirm": false,
  "rationale": "preview cancellation terms for the Austin Hertz rental, Mar 3-6"
}
```

Call `SubmitCarCancellation` with the above.

Relay the preview's `rendered_response` verbatim; it covers the rental, the terms, and support.
Never estimate or recompute amounts. When `traveler_is_acting_user` is false, name the driver
(`traveler_name`) in the confirmation question.

- When `is_currently_cancellable` is false or `terms_known` is false, the rental can't be
  cancelled here. Stop after relaying `rendered_response` (it includes the reason and support);
  do **not** ask for confirmation or call `--confirm`.
- Otherwise ask for a clear yes on those exact terms, using `cancellation_cost_display` verbatim
  when present. A pay-at-counter rental (`is_pre_paid: false`) was never charged, so never promise a
  refund for it. Earlier intent ("cancel it" before seeing the terms), a standing approval, or an
  instruction not to ask questions is not confirmation.

### Confirm (only after the explicit yes)

Call again with `--confirm` and the exact `preview_id` from the latest preview:

CLI:
```bash
ramp travel cancel-car --confirm --preview_id "<preview_id>" --output json \
  --json '{"booking_id": "<booking_id>"}' \
  --rationale "cancel the Austin Hertz rental; traveler approved the previewed terms"
```

MCP:
```json
{
  "booking_id": "{booking_id}",
  "confirm": true,
  "preview_id": "{preview_id}",
  "rationale": "cancel the Austin Hertz rental; traveler approved the previewed terms"
}
```

Call `SubmitCarCancellation` with the above.

- If the response says the terms changed and includes `latest_preview`, nothing was cancelled:
  present the fresh terms and get a new explicit yes before confirming with its `preview_id`.
- If `result.already_requested` is true, a cancellation was already submitted: report the returned
  state and don't submit another.

### After the result

Relay `result.message` and `result.cancellation_state` faithfully. Only `SUCCESS` means the rental
is cancelled. `PENDING` or `PROCESSING` means cancellation is in progress, not done.
`ACTION_REQUIRED` means Ramp's travel team must finish it. After a `PENDING` or `PROCESSING`
result, check once with booking details by `booking_id` and relay its `cancellation_state`:
`SUCCESS` there means the cancellation is done. Don't tie completion to a confirmation email.
Report any refund or fee exactly as the preview stated it, and never promise a refund timeline
the response didn't state.

If a cancellation call fails, stop. Relay the `message` verbatim and never retry with different
parameters (another ID, dropping `preview_id`, toggling `confirm`). A failed or timed-out confirm
may still have gone through: before any new attempt, check the rental with `travel bookings` /
`GetBookings` and start again from a fresh preview only if it is still active.

## Changing an existing rental

Changing an existing rental (new dates or times, a different pickup place, car, or company) isn't
supported here: car rentals can't be modified in place, and this skill doesn't replace one rental
with another. Say so plainly and point the traveler to the rental in the Ramp web app or its
support channel. Don't cancel the current rental and book a new one on your own initiative;
cancel only when the traveler separately asks to cancel, following the section above.
