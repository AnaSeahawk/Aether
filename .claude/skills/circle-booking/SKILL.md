---
name: circle-booking
description: Open a Circle date for booking on Cal.com — one event on Ana's main account, one kind of seat for everyone, Free to Book, Paid Seat or Dāna as the Circles master names it. Use when Ana sets a date for a Circle, changes its seat or price, or asks how Circle booking works.
---

# Skill — circle-booking

**Read the Circles master first** (`Components/website/golden/circles.md`).
Since 19 December 2026 it holds all Circle language for anaseahawk.com, Mother
Spirit and circle.mother-spirit.com: the names (Sharing Circle, Interactive
Learning Circle, Free to Book, Paid Seat, Dāna), the card line (where · kind ·
seat), how each kind is held, the seat terms, the recording line, the **Cal.com description template** (section 9) and the checklist
for making and retiring a Circle (section 10). Change wording there first,
then carry it to the sites and to Cal.com.
The gift sentence, its links and the one-to-one prices live in its sibling
Golden Document, `Components/website/golden/offers-and-giving.md`.

## The shape of a booking

- **One kind of seat, the same for everyone** (Ana, 13 Dec 2026). Every Circle
  is an Open Circle. One Cal.com event per Circle date, on the **main account**
  (`cal.com/anaseahawk`).
- **The seat is one of three**, decided when the Circle is made:
  - **Free to Book**: no payment on Cal.com (PayPal off). The gift comes after.
  - **Paid Seat**: PayPal on at the set price, paid on booking. Limited seats;
    non-refundable and non-transferable.
  - **Dāna**: only Mother Spirit's Community Call. No payment.
- **People arrive from the Circle's own page**, never from Cal.com directly:
  card buttons read "Details →" and lead to that page, whose Register button
  opens the Cal.com event (see the action-buttons skill).

**An Interactive Learning Circle has two events** (since 21 Dec 2026, golden
section 3): **Speak** on the main account, three seats, carrying the StreamYard
studio link, and the replay link in the guest calendar invite
(`calendarInvites.guest`, custom; write-only, new bookings only; never in the
public description); **Watch** on the second account (`cal.com/anaseahawk-circles`,
`--account circles`), slug ending `-watch`, 108 seats, carrying the unlisted
YouTube link, `hideOrganizerEmail` on. Two accounts, because one Cal.com host
can't take two events in the same hour. The second account's sign-in email is
private: it carries a name Ana keeps out of public view. Never write it into
this repo or onto a page.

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

Get from Ana: the Circle, its kind (Sharing or Interactive Learning) and seat
(Free to Book, Paid Seat and its price, or Dāna), the date and hour (her time
zone, America/Mexico_City unless she says otherwise), the length (about ninety
minutes for a Sharing Circle, two hours for an Interactive Learning Circle)
and the cap.

Make one event:

- **Title:** the Circle's name. **Slug:** `<circle-slug>-<yyyy-mm-dd>`.
- **Description:** fill in the master's Cal.com template (section 9): card
  line, date, what it is, how it is held, the seat wording, the recording
  line, the before-the-Circle advice.
- **Seats on,** with Ana's cap; show the count of seats left; don't share
  attendee information between guests.
- **Hidden from the profile.**
- **One hour only:** a booking window of that one date (range type), and an
  availability schedule that opens only that hour (a weekly slot on that
  weekday plus a date override). Set `slotInterval` to 30: a two-hour event
  otherwise steps in two-hour slots from midnight, and a start such as 14:30
  never appears.
- **Payment:** for a Paid Seat only, PayPal at the price, paid on booking. The
  API cannot set payment; turn it on in the Cal.com web app (event → Apps →
  PayPal). Free to Book and Dāna leave PayPal off.
- **Video link:** a Sharing Circle is held in Google Meet (a Learning Circle in
  StreamYard, as above). Make the Circle's event in her primary
  Google Calendar with a Meet link (see the Gmail access memory), then set it
  as the location: `update-event-type` with
  `{"locations":[{"type":"link","link":…,"public":false}]}`.
- **Mark that Google Calendar event Free** (`transparency: transparent`,
  `sendUpdates=none`). Ana's primary calendar is checked for conflicts, so a
  busy Meet event hides the Circle's own hour (found 5 Dec 2026).
- **Thank-you page:** Cal.com's own. A success redirect needs a paid team
  plan (refused 5 Dec 2026).

Then book nothing. Check with `tools/calcom --account main slots <id> <date> <next day>`:
the hour shows, with the full seat count. Announce the date at least a week
ahead.

## After it is held

Follow the master's checklist (section 10): hide the Cal.com event, take its
cards down on every site, and turn its page to "Held on …" with no booking
button.

## Mother Spirit Community Call (Dāna)

The Community Call is always Dāna, with 36 seats (a third of 108; Ana, 21 Dec 2026): one event on the main account, no payment, slug `mother-spirit-community-call-<yyyy-mm-dd>` (the first, 13 Dec 2026, was `mother-spirit-open-circle-2026-12-13`), seats on, hidden,
one-date booking window, Meet link as the location. The first was 13 Dec 2026
(event 8192992); copy its description for each new date.

Its description always ends with the sign-up line, then the Community Call page
(Ana, 12 Dec 2026):

```
Invitations to future Open Circles come through the Mother Spirit letter. To receive them, sign up at https://mother-spirit.com/#posted-h

https://mother-spirit.com/gatherings/community-call/
```

Guests who book are not added to Kit: they join the letter themselves, by
that line or by Ana's word on the call. Mail to guests never goes from the
Mother Spirit Gmail, which is for admin only.

## Set up so far

- PayPal is connected on the main account; Google Meet is its default video
  app. Brand colour `#292929` light, `#fafafa` dark.
- The Pulse of Life is event 8186216 on main:
  cal.com/anaseahawk/pulse-of-life-2026-12-21, Free to Book (PayPal off),
  27 seats, hidden. Held 21 Dec 2026; retire it after, per section 10.
- The second account's free Pulse event (8256929) is unlinked.
