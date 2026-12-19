---
name: circle-booking
description: Open a Circle date for booking on Cal.com — a speaking seat on Ana's main account and a listening seat on her second account, made to feel like one booking. Use when Ana sets a date for a Circle, changes its seats or prices, or asks how Circle booking works.
---

# Skill — circle-booking

**Read the Circles master first** (`Components/website/conversations/circles-master.md`).
Since 19 December 2026 it holds all Circle language for anaseahawk.com, Mother
Spirit and circle.mother-spirit.com: the names (Sharing Circle, Interactive
Learning Circle, Free to Book, Paid Seat, Dāna), the card line (where · kind ·
seat), how each kind is held, the seat terms, the recording line, the Cal.com
description standard and the checklist for making and retiring a Circle.
Change wording there first, then carry it to the sites and to Cal.com.

**Since 13 December 2026 (Ana): one kind of seat.** Every Circle is an Open
Circle; everyone books the same seat. Since 19 December 2026 a seat is Free to
Book (gift after, US$7–23 suggested) or a Paid Seat (set price, limited,
non-refundable, non-transferable); see the master. From
14 December 2026 (Ana) Circles are booked on the **main account**; the second
account is kept but paused (nothing linked to it). The Pulse of Life is event
8186216 on main: "The Pulse of Life", cal.com/anaseahawk/pulse-of-life-2026-12-21,
free (PayPal off), 27 seats, hidden, same Meet room. The second account's
free Pulse event (8256929) is unlinked. Everything below about two seats and
two accounts is history, kept in case two tiers ever return.

A Circle has two kinds of seat: a **speaking seat** (joins the conversation)
and a cheaper **listening seat** (present and receiving). On one Cal.com
account, a booking on one event blocks that hour on every other event of the
same host, so the two seats can't share a time there. The answer, tested on
27 Nov 2026: two accounts that look like one.

| Seat | Cal.com account | Reached by | Google calendar |
|---|---|---|---|
| Speaking | `cal.com/anaseahawk` (main) | `tools/calcom --account main` | Circles · Speaking Seats |
| Listening | `cal.com/anaseahawk-circles` (second) | `tools/calcom --account circles` | Circles · Listening Seats (to be shared with the second account) |

Both Circle calendars are excluded from conflict checking on the main account.
The second account's sign-in email is private: it carries a name Ana keeps out
of public view. Never write it into this repo or onto a page.

## Use tools/calcom first

`tools/calcom` calls Cal.com API v2 for either account, chosen per call
(`--account main` or `--account circles`). Each account's API key lives in
gopass (`cal.com/api-key-main`, `cal.com/api-key-circles`); the tool reads it
itself, so it never appears in output or on a command line. Run
`tools/calcom` with no arguments for its commands: `event-types`,
`event-type <id>`, `update-event-type <id> '<json>'`, `schedules`,
`update-schedule`, `slots`, `refresh-key`, and `api <METHOD> <path> [json]` for anything else
(bookings, `POST /v2/event-types`, `POST /v2/schedules`).

Field names for `update-event-type`: `title`, `seats`
(`{"seatsPerTimeSlot":N,"showAttendeeInfo":false,"showAvailabilityCount":true}`),
`scheduleId`, `bookingWindow` (`[{"type":"range","value":["YYYY-MM-DD","YYYY-MM-DD"]}]`),
`slotInterval`, `locations` (`[{"type":"link","link":…,"public":false}]`),
`hidden`, `hideOrganizerEmail`.

**Keys:** both accounts have an `aether-agent` key that never expires, tested
on 5 Dec 2026: event types, schedules, slots, and a reverted title edit.

The browser is the last resort (see `.claude/skills/browser-work/sites/cal.md`):
only for what the API can't do, such as PayPal on an event.

## Opening a Circle date

Get from Ana: the Circle, the date and hour (her time zone, America/Mexico_City
unless she says otherwise), the length (most Circles run two hours: 90 minutes,
then 30 minutes of open conversation), the price and the cap for each seat.

For each seat, make one event with the same title, words and length:

- **Title:** `<Circle name> · Speaking seat` and `<Circle name> · Listening seat`.
- **Slug:** `<circle-slug>-<yyyy-mm-dd>-speaking` and `…-listening`.
- **Seats on,** with Ana's cap; show the count of seats left; don't share
  attendee information between guests.
- **Hidden from the profile.** People arrive from the website, not the
  Cal.com profile.
- **One hour only:** a booking window of that one date (range type), and an
  availability schedule that opens only that hour (a weekly slot on that
  weekday plus a date override). Set `slotInterval` to 30: a two-hour event
  otherwise steps in two-hour slots from midnight, and a start such as 14:30
  never appears.
- **Payment:** PayPal at that seat's price, paid on booking. The API cannot
  set payment; turn it on in the Cal.com web app (event → Apps → PayPal).
- **Same video link** in both, so speakers and listeners meet in one room.
  Ana uses Google Meet: make the Circle's event in her primary Google
  Calendar with a Meet link (see the Gmail access memory), then set that link
  as each seat's location: `update-event-type` with
  `{"locations":[{"type":"link","link":…,"public":false}]}`.
- **Mark the Circle's Google Calendar event Free** (`transparency:
  transparent`, `sendUpdates=none`). Ana's primary calendar is checked for
  conflicts on the main account, so a busy Meet event hides the speaking
  seat's hour (found 5 Dec 2026).
- **Thank-you page:** Cal.com's own. A success redirect needs a paid team
  plan (refused 5 Dec 2026).
- **Second account only:** turn on *Hide organizer's email* on every event.

Then book nothing. Check both events with `tools/calcom --account … slots <id> <date> <next day>`: the hour shows, with the full seat count.

## Mother Spirit Open Circle

The Open Circle is free (dāna), so it is one event on the main account, not
two seats: slug `mother-spirit-open-circle-<yyyy-mm-dd>`, seats on, hidden,
one-date booking window, Meet link as the location. The first was 13 Dec 2026
(event 8192992); copy its description for each new date.

Its description always ends with the sign-up line, then the Open Circle page
(Ana, 12 Dec 2026):

```
Invitations to future Open Circles come through the Mother Spirit letter. To receive them, sign up at https://mother-spirit.com/#posted-h

https://mother-spirit.com/gatherings/open-circle/
```

Guests who book are not added to Kit: they join the letter themselves, by
that line or by Ana's word on the call. Mail to guests never goes from the
Mother Spirit Gmail, which is for admin only.

## One booking, not two

The visitor never chooses an account. On the Circle's page on anaseahawk.com,
one "Take a seat" block shows the date once, then the two seats side by side:
the speaking and listening pictures already used on the site, a line each, the
price, and a button. Each button opens that seat's Cal.com page.

Keep the two Cal.com accounts looking the same: name **Ana Seahawk**, the same
photo, brand colour and bio. Confirmation emails then come from the same name.

## Set up so far (checked 5 Dec 2026)

- PayPal is connected on both accounts and on for both Pulse of Life seats
  (speaking 10 USD on main, listening 5 USD on the second, paid on booking).
  For each new date, turning it on per seat is still a web-app step.
- The second account's photo matches the main one. Ana's Google Meet is the
  default video app on main.
- The first real date exists: The Pulse of Life, 21 Dec 2026, both seats.

## Calendar and colour (checked 5 Dec 2026)

- Circles · Listening Seats is shared with the second account (can edit), and
  that account's Cal.com now writes bookings to it (destination calendar). It
  is not used for conflict checking. The share only appears in the second
  account's calendar list once it has opened the calendar's add link in
  Google Calendar, done as `calendar.google.com/calendar/u/<n>/r?cid=<base64 id>`
  in Chrome while signed in to that account.
- Brand colour: both accounts use the same colours (`#292929` light,
  `#fafafa` dark).

Nothing else is outstanding.
