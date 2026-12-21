---
name: ramp-upcoming-travel
area: Travel
supported_surfaces: [cli, mcp]
description: |-
  Review or find the user's own trips, flights, hotel stays, and car rentals, including saved trips without a Ramp booking, booking request status, confirmation numbers, and day-of-travel flight gates, terminals, delays, connections, and baggage carousels. Use when:
  'review my upcoming travel', 'I created a trip and can't find it',
  'is my hotel confirmed', 'what gate is my connection', 'is my flight on time'.
  Do NOT use for: booking or cancelling travel (use ramp-book-flight, ramp-book-hotel, or ramp-book-car), changing or replacing a booking (use ramp-modify-flight, ramp-rebook-flight, or ramp-rebook-hotel), approving or withdrawing travel requests (use ramp-travel-request-approvals), or company-wide travel reports (use ramp-reporting).
---

# Upcoming travel

## Procedure

For a company-wide traveler list, such as everyone arriving at an airport on a
given date, treat the request as company-wide unless the user asks about their own
travel. Do not use `GetBookings` or another individual-traveler lookup to
build the list, and do not enumerate employees one at a time. Individual lookup
results cannot establish company-wide coverage.
Company travel reporting is not part of this skill. Use another available
reporting workflow that keeps the viewer's travel permissions if there is one;
otherwise state that scope limitation. Do not claim there are no matching travelers.

For a personal named trip, trip summary, or arrival question, or a trip the user
created or cannot find, start with `GetTrips` rather than requiring a Ramp
booking; a trip can exist without any booking. Match the returned trip's
name, description, and dates to the request. Identify the matched trip by name and,
when its destination differs from the arrival airport's city, state both places.
Follow `next_page_cursor` with the same
filters until the named trip is found or the matching list is complete. Clarify
genuinely competing trips instead of guessing. Use date filters for supplied dates
or `include_past=true` for a requested past trip.

For a trip the user cannot find, call it with `include_past=true` and `sort_order="desc"`
so recent trips come first, and say whether it exists: give the matching trip's name,
dates, and status, or say none of their recent saved trips matches. Without a name or
dates to match, use the first page rather than paging through older history. When
several could match, list them and ask which one they mean. When the user says they
booked it, also check `GetBookings` with `include_failed=true`: a failed or
pending booking request can be what they are looking for, so report it too. Do not guess
why a page or list omits an existing trip.

For the user's own travel, exclude trips marked `booked_for_someone_else`. Read the
matching segments in `flights[].segments`: state the airports, flight number,
and requested departure/arrival times with each airport's local date, time, and
explicit timezone or numeric UTC offset as returned. Include that offset in trip
reviews too; saying only "local time" is not enough. Never convert to the user's
timezone or re-derive the date from UTC. If the time or
timezone is missing, say what is unknown instead of inventing it. Describe it as
the saved trip itinerary, not live flight status or proof of confirmation. A missing
`booking_id` does not invalidate an attached itinerary; do not claim it was booked
through Ramp or specifically extracted from a receipt unless the returned evidence
establishes that source. Stop once the itinerary answers the question.

For a general booking review:

Call `GetBookings` once with no filters.
Answer in one message, soonest first, grouped as flights, hotels, and car
rentals. One line per booking:

- Flight: `display_name` or the route, airline and flight number, the departure and
  arrival `departure_time`/`arrival_time` as returned (they are in each airport's
  local time with its offset; state the local date and time and never re-derive the
  date from UTC or the user's timezone), cabin, `status`, and `trip_name`.
- Hotel: `hotel_name`, `city`, check-in and check-out dates, `status`, and whether it
  is prepaid or paid at the property when `payment_type` says so. When
  `ramp_handles_card_authorization` is true, use `card_authorization_guidance`
  verbatim instead of saying it is paid at the property.
- Car: `company_name`, `pickup_city`, pickup and dropoff times, `status`.

Flag anything not confirmed first: `PENDING_APPROVAL` or `PROCESSING` requests are
not booked yet, and `FAILED` carries `error_message`. Identify each booking with the
typed id that matches its state and link it as the tool result describes. Use a
returned ready-made link, such as a car rental's `booking_link`, exactly as given;
when you cannot show a link, give the id in plain text. Never invent a web URL. When
`past_*_excluded` is nonzero, mention past bookings are available on request; when
`results_truncated` is set, say more upcoming bookings exist and offer to narrow by
city, hotel, airline, or date. Empty lists mean only that no upcoming Ramp bookings
are visible to this user, not that no trip or saved itinerary exists.
When bookings are empty or do not answer the requested trip or arrival question,
use `GetTrips` as above before concluding no matching itinerary is visible.
For an empty general review, summarize the user's own returned trips and their attached
flights/hotels; do not treat trips marked `booked_for_someone_else` as the user's travel.
If the trip has no relevant itinerary, distinguish that from a missing trip. If lookup
fails or is denied, report the limitation, not absence; never widen the user scope.
Do not search for new travel to answer an existing-itinerary question.

Use `GetBookingRequest` with a request's `booking_request_id` only when
the user asks about its approval progress, amount, or failure reason; a `failed`
request is a failed booking attempt, not a rejection. Use
`GetBookingDetails` when the user asks for one reservation's
details, such as its confirmation numbers.
This skill does not change or cancel a booking or resend its confirmation. Hand
that request to an available workflow that changes, cancels, or supports that booking
type; when none is available, say it can't be done here.
Do not quote change or refund terms from this list.

For status and detail lookup replies, keep reservation, approval, and flight
ticketing states separate. When `soft_approval_window_end` is present, apply these
review rules:

- In every flagged-for-review (soft approval) reply, explicitly say it is flagged
  for review and an approver can still reject it before the review window ends.
  Ramp books it without waiting for approval; never say approval is not required.
  Use `outcome` (`booking.outcome` in a submission result), not raw
  `request_status`, for request progress. When `outcome` is
  `processing`, say Ramp is still booking it; do not call the reservation made or
  confirmed. When `outcome` is `fulfilled`, say the reservation was made, even if
  `request_status` is `PROCESSING`. A detail lookup's `CONFIRMED` reservation also
  means the reservation was made, not that approval or ticketing is complete.
  For flights, report `ticketing_status=TICKETING` as tickets still issuing and
  `FAILED` as ticketing failed; only `TICKETED` establishes completed issuance.
  Missing ticketing status is unknown. Prefer these specific states to the
  ambiguous word "secured".
- For submission results and booking status or detail lookups, when
  `soft_approval_window_end` (in a submission result,
  `booking.soft_approval_window_end`) is present, include `Booking will be
  auto-approved on <date/time> unless rejected` in the reply. Replace `<date/time>`
  with the returned deadline exactly; it is already in the user's local timezone,
  not the departure time. Keep this deadline and “unless rejected” condition even
  in a short status reply. Never invent a deadline or infer ticket issuance from it.


## Day of travel

For a flight's gate, terminal, baggage carousel, delay, connection, or where to go
next, call `GetBookingDetails` for that flight booking; the list shows
neither connections nor live status. A flight that landed earlier today drops out
of the upcoming list, so if it is missing, call `GetBookings` again with
`travel_date` set to today's date and `include_past=True`.

Departed and landed are known only from `live_status.airline_lifecycle` (`DEPARTED`,
`LANDED`, `ARRIVED`) or its `actual_departure_time`/`actual_arrival_time`; anything
inferred from the clock is an estimate. The next leg is the earliest leg not
confirmed as departed whose departure, the live `estimated_departure_time` when
present and otherwise the scheduled `departure_time`, is not long past; a long
delay keeps a leg next. Pick the leg the question is about:

- Gate, departure terminal, delay, connection, or where to go next: the next leg.
  Use the leg in the air only when the user asks about the flight they are on now.
- Arrival terminal, arrival gate, or baggage carousel: the most recently landed leg,
  otherwise the leg in the air, otherwise the next leg.

Report actual times as actual, not estimated.

Answer from that leg's `live_status`. When it is null, say no live gate or delay
information is available for that flight and give the scheduled times; keep any
cancellation the booking shows, and do not guess why the information is missing.
When `live_status.source` is `stale`, the airline has not updated the flight
recently: give its gate and times but say they may be out of date, and do not call
the flight on time.

## Tool Interfaces

The procedure uses canonical tool names. Use the interface exposed by the current harness:

| Canonical tool | MCP | CLI |
| --- | --- | --- |
| `GetBookings` | `ramp_get_bookings` | `ramp travel bookings` |
| `GetBookingDetails` | `ramp_get_booking_details` | `ramp travel booking-details` |
| `GetBookingRequest` | `ramp_get_booking_request` | `ramp travel booking-request` |
| `GetTrips` | `ramp_get_trips` | `ramp travel trips` |

For MCP, call the mapped tool using the schema supplied by the MCP client. For CLI,
run the mapped command with `--agent` and a non-empty `--rationale`. Use
`ramp tools list --agent` to verify current command names, leaf `--help` for
generated flags, and `ramp tools schema <group> <command> --agent` for the
request-body schema. Do not mix MCP names and CLI commands.
