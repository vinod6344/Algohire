# Session 1: Booking accuracy with DevTools (DRAFT)

**Charter:** Explore the guest booking flow with DevTools open to discover whether price, dates and room on screen match what the API sends and returns.
**Heuristic:** SFDIPOT (Data, Interfaces, Function): I compared the Data shown on screen with the Interface (API) and then with the admin Function that consumes it.
**Environment:** Chrome 158.0.8127.91 (64-bit), Windows 11, laptop, hosted site automationintesting.online, 5 to 6 December 2026 (IST)
**Time box:** approx. 23:15 IST on 5 December to 00:10 IST on 6 December 2026 (from screenshot timestamps and the server Date header)

## What I tried
- Opened the home page with Network (Fetch/XHR, Keep log on) and listed the calls: `rum`, `branding`, `room`.
- Compared the `room` and `branding` responses with the page.
- Opened the Single Room page, selected dates and read the Price Summary.
- Made two bookings of Room 101 (fake data, QAtest Candidate): booking 1 (13 to 17 Dec) and booking 2 (20 to 23 Dec), and captured each request and response.
- Checked the confirmation message, then admin Report and Messages, then the public calendar again.

## What I saw
| Check | Result | Evidence |
|---|---|---|
| `GET /ui-api/room` vs Our Rooms | 3 rooms; prices, types, features match the page | S1_room-response-headers, S1_api-calls |
| `GET /ui-api/branding` vs page | 200 OK; `description` and `directions` hold identical text | S1_branding-response |
| Price Summary, 4 nights | £100 x 4 + £25 + £15 = £440, correct | S1_price-summary |
| Booking 1 `POST /ui-api/booking` | 201; bookingid 5; 2026-12-13 to 2026-12-17; matches 4 nights | S1_booking1-request-payload, S1_booking1-response |
| Booking 2 `POST /ui-api/booking` | 201; bookingid 12; 2026-12-20 to 2026-12-23; payload, response and confirmation agree | S1_confirmation |
| Booking 3 `POST /ui-api/booking` | 201; bookingid 11; 2026-12-27 to 2026-12-30 (3 nights); roomid 1; response omits email and phone again | S1_booking3-timing-1, S1_booking3-response-headers |
| Confirmation message | Shows 2026-12-20 - 2026-12-23 (YYYY-MM-DD; home page fields use DD/MM/YYYY) | S1_confirmation |
| Admin Report | "QAtest Candidate - Room: 101" on 20, 21, 22 Dec (the three nights) | S1_admin-report |
| Admin Messages | "You have a new booking!" with matching name, phone, email, dates 2026-12-20 to 2026-12-23 | S1_admin-messages, S1_admin-message-detail |
| Public calendar after booking | 20, 21, 22 Dec show Unavailable; 23 Dec (check-out day) stays free | S1_calendar-after-booking |

- A console 404 for a room image was a truncated URL (`room1.j`); `/images/room1.jpg` loads fine. Not a bug (S1_room1-jpg-loads).
- Booking 2's and booking 3's responses were copied as text from DevTools (no screenshot of the JSON).

## Timing of the booking request (third booking, dates to confirm)
- Waiting for server response 325.17 ms; queueing 1.23 ms, stalled 2.97 ms, request sent 0.88 ms, content download 0.78 ms (about 331 ms in all). Response `Content-Type: application/json`; server `Date` header 18:36:20 GMT on 5 Dec (00:06 IST on 6 Dec), so this third booking was made just after midnight IST (S1_booking3-response-headers). Similar to `branding` (333 ms) and `room` (283 ms). Evidence: S1_booking3-timing-1, S1_booking3-timing-2.
- The request carries `Content-Type: application/json` and a `Cookie: token=...` header (value redacted in S1_booking3-request-headers-REDACTED). I was logged in to admin in the same browser, so this is probably the admin token; not confirmed.

## What surprised me
- Neither the booking request nor the response contains a total price. The £440 appears to be calculated in the browser only.
- The response omits `email` and `phone`, which the payload sent (seen on both bookings).
- The new-booking message says "a room" but never names it, although the Report shows "Room: 101".
- Booking ids jumped from 5 to 12 within about an hour, the Messages badge changed from 7 to 1, and an Unavailable bar I saw earlier disappeared: other testers share the site and data resets.
- The Single Room page shows an "Accessible" badge and "Max 2 Guests", so my Part 1 note that accessibility is not shown only holds for the room cards; check this.

- Booking 3 (made about 00:06 IST) got bookingid 11, a lower id than booking 2 (bookingid 12, made about 23:49 IST). Most likely the shared data was reset between my bookings (the Messages badge also dropped from 7 to 1), but I did not re-verify it, so this stays an unconfirmed observation.

## Questions raised
- Q-01: Where is the booking total stored, if it is not in the request or response?
- Q-02: Is leaving email and phone out of the booking response intended?
- Q-03: Is the identical description/directions text in branding intended?
- Q-05: Why did a later booking (id 11) get a lower id than an earlier one (id 12)? Probably a data reset on the shared site; not confirmed. My admin Report evidence is the earlier screenshot of booking 12 (S1_admin-report).
- Q-04: Why does a Single room allow "Max 2 Guests"?

## Candidate bugs (confirm before Part 6)
- C-01 (UX / functional gap): the new-booking notification does not say which room was booked. Expectation: the booking has a room and the Report shows it. Suggested severity Low to Medium. Evidence: S1_admin-message-detail, S1_admin-report.

## Not captured (stated honestly)
- Price Summary for booking 3 (expected 3 x £100 + £25 + £15 = £340, not seen).
- Full text of the console error: the visible part read `GET room1.j...` 404, cut off.
- Booking request as cURL: not copied. In Part 4 I will rebuild the request in Postman from the payload and headers above.
- Read/unread: the row was bold with badge 1 before opening, and the badge was gone while the message was open (S1_admin-message-detail); the list afterwards was not checked.

## Covered
Room and branding data, price rule, booking request and response, confirmation, admin Report and Messages, public calendar after booking.

## Consciously skipped
Load testing and security attacks (forbidden by the rules). Admin management, date boundaries and validation are in Sessions 2 and 3.
