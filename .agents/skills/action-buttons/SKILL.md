---
name: action-buttons
description: The two action buttons on Ana's sites, a filled Register button that goes straight to booking and an outlined Details button that goes to a gathering's own page first. Use whenever a page, card or letter invites someone to a Circle, call, gathering or booking, so the next step is always obvious and always looks the same.
---

# Skill — action-buttons

Visitors kept clicking two other things before finding "Details and
registration", because it looked like a line of text (Ana, 6 Dec 2026).
An invitation to act is always a button, and there are exactly two kinds.
Used consistently, people learn them after a visit or two: the outlined one
tells more, the filled one books.

| Button | Goes to | Looks like | Words |
|---|---|---|---|
| **Register** | the booking itself (Cal.com, a payment, a sign-up form) | filled pill, the brightest thing on the page | "Register for a seat →", "Speaking seat · US$10", "Book ↗" |
| **Details** | a page about the gathering, where the Register button waits | outlined pill in the accent colour, light tint inside | "Details and registration →" |

Rules:

- **One button, one meaning.** Never style a Details link as Register, or
  the other way round. A link to a gathering's own page, even one that has
  registration on it, is Details. A link that opens Cal.com is Register.
- **Full width on a card,** on its own line, after the date and time. Not
  inside a list of links, not as plain or italic text.
- **One short note may follow,** centred and small: what it costs, what
  arrives by email. The button text itself stays short.
- **Seats, not places.** "27 seats", "limited seats", "Register for a seat".
  "Places" reads as locations.
- **Give buttons are a third, quiet thing:** small neutral outlined pills
  (PayPal, Wise). They never use either action style.
- Plain links in prose stay underlined links. Buttons are only for the next
  step of an invitation.

## Mother Spirit (mother-spirit.com)

Built 6 Dec 2026 in `Components/mother-spirit-webpage/docs/styles.css`:

- Register: `<a class="btn-register" href="https://cal.com/…">Register for a seat →</a>`
  (teal to violet gradient, dark text).
- Details: `<a class="btn-details" href="open-circle/">Details and registration →</a>`
  (teal outline and text, faint teal fill; fills teal on hover).
- A `<p class="note">` right after either button is centred and small.
- Give: `.give-links` (unchanged).

When `styles.css` changes, raise the `?v=` on its `<link>` in every page
(`index.html`, `about/`, `founders/`, `gatherings/`, `gatherings/*/`), so
phones holding the old file fetch the new one.

## anaseahawk.com

Built 6 Dec 2026 at the end of `shape-v1.css`, so every page that loads it
has both:

- Details: `.btn-details`, an outlined gold pill with a soft gold tint, text
  a deeper gold for contrast; fills gold on hover. On a card that is itself
  the link, put the class on the closing span:
  `<i class="btn-details">Details and registration →</i>` (Conversations
  poster cards), `<span class="now-card__go btn-details">…</span>` (The
  Living Year cards).
- Register: `.btn-register`, a filled oxblood pill. The Pulse of Life page
  keeps its own filled `.ev-book` pills (oxblood speaking seat, plum
  `.ev-book--listen` listening seat), and the Conversations booking cards end
  in "Book ↗". All of these are Register.

Cloudflare keeps `shape-v1.css` for up to four hours. When it changes, raise
the `?v=` on its `<link>` in each page that needs the change, or visitors see
the old buttons until the cache expires.

## circle.mother-spirit.com

`AnaSeahawk/womens-shivambu-circle` already follows the pattern: a filled
`.button` "Register" to the booking page, and an outlined `.button.ghost`
"What to expect" to the `before/` page.

## Letters (Kit)

Email has no shared stylesheet. Use a table-cell button with inline styles:
filled for Register, outlined (border, transparent fill) for Details. Most
letters link to a page first, so Details is the usual one.

## Check

Preview at phone width (390 px) before publishing: the button is the first
thing the eye lands on in the card, and its words say where it goes.
