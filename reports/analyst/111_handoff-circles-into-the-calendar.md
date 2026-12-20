# Handoff: entering the Circles into the calendar

*Written 19 December 2026, for the chat that begins on 20 December.*

Ana arrives with a list of Circles to put into the calendar. **Begin with her
list.** Everything below is the ground to work from, so nothing needs
rediscovering.

## Read first

1. `Components/website/golden/circles.md`: the Circles Golden Document. It is
   the single source for all Circle wording across anaseahawk.com, Mother
   Spirit and circle.mother-spirit.com. Section 9 is the Cal.com description
   template. Section 10 is the checklist for making a Circle and for retiring
   it after it is held.
2. `Components/website/golden/offers-and-giving.md`: prices, the gift sentence
   and its links, the Talk card.
3. `.claude/skills/circle-booking/SKILL.md`: how to open a date on Cal.com
   (one event on the main account, `tools/calcom`, a Meet link, the one-hour
   booking window, `slotInterval` 30, and marking the Google Calendar event
   Free).
4. `Components/website/golden/README.md`: what Golden Documents are. Three are
   named and not yet made.

## What to ask Ana for each Circle

Ask only for what her list doesn't already say:

- **Name.**
- **Kind:** Sharing Circle (about ninety minutes, no presenting) or Interactive
  Learning Circle (about two hours, hosts and presenters). Movement, a reading
  or a theme goes in the description, never a new kind.
- **Seat:** Free to Book (gift after, US$7–23 suggested), Paid Seat (set
  price; limited, non-refundable, non-transferable) or Dāna (only Mother
  Spirit's Community Call).
- **Date and hour.** Ana chooses hours from in-mundo angle crossings. Give
  each time in her time zone (America/Mexico_City unless she says otherwise)
  and in UT.
- **Cap, and any guest presenters.**

## Making each Circle (section 10)

1. Name its kind and seat.
2. Give it its own page, with the card line at the top
   (`where · kind · seat`, for example "The Living Year · Interactive Learning
   Circle · Free to Book"), the programme, a Register button to Cal.com, and
   the gift sentence.
3. Make the Cal.com event from the section 9 template.
4. Put its card on Conversations ("Circles ahead"), on The Living Year if it
   belongs to it, and on Mother Spirit if it belongs there. Card buttons read
   **Details →** and lead to the Circle's page, never straight to Cal.com.
5. Announce it at least a week ahead, on the site and in the new-moon letter.

**Date notation:** wherever a calendar date appears in Living Year material,
its date line goes with it: year of the world · ☉ Nº sign – ☽ Nº sign, with
glyphs and the ordinal º. The Pulse of Life page shows the form.

## Where things stand

**The Circles planned by quarter.** At most three a quarter, as listed on The
Living Year page, each with its own page:

| Quarter | Circles |
|---|---|
| Aries | True Time ("a Circle for keeping the year", softened 19 Dec), Soil Makers |
| Cancer | First Waters, Peel Jar, Edges and Play (an Interactive Learning Circle, held in movement) |
| Libra | The Living Waters, Reading the Waters |
| Capricorn | The Turning (a reading Circle), The Year Gathered |

- **The upcoming Circle pages** (First Waters, Edges and Play, The Living
  Waters) already say: "Its date is announced at least a week ahead, here and
  in the new-moon letter, with its seat: Free to Book or a Paid Seat."
- **Women's Shivambu Circle:** a Sharing Circle with a US$5 Paid Seat, hosted
  by Megan Macdonald and Fiona Gardner. Its card reads "next date to come".
- **Mother Spirit Community Call:** always Dāna.
- **From the 17 Dec business notes:** free recorded topic Circles while in
  Oaxaca, until 8 March, with give-what-you-can. Clips show only Ana; the
  recording line is in section 6. Where the business notes and the Golden
  Document differ (for example an older US$25 suggested gift), the Golden
  Document is the later word.

**The Pulse of Life** is on Monday 21 December 2026, 14:30–16:30 CST
(20:30–22:30 UT), Cal.com event 8186216, Free to Book. A scheduled task,
`pulse-of-life-retire-after-21-dec`, fires on Tuesday 22 December at 10:00.
It prepares a preview of the after-the-Circle changes (cards down, "Held on",
the Cal.com booking closed) and publishes nothing without Ana's yes.

**All repositories are clean and pushed** as of the evening of 19 December:
website, mother-spirit-webpage, womens-shivambu-circle and aether. In aether,
the untracked files in `.agents/skills/browser-work/`, `.claude/launch.json`,
`reports/analyst/110_…` and `reports/curator/circle-art-preview/` belong to
other work. Never stage them.

## Working rules to carry over

- Ana never runs a CLI. A task is her yes to the clicks it needs. Ask first
  before any send to others, money, deletion or accepting terms.
- Preview first: website-preview on 8765, mother-spirit-site on 8776,
  circle-site on 8775 (`.claude/launch.json`). Then publish, then check live
  with curl and a cache-buster.
- Commits are gpg-signed: prepend
  `PATH=$HOME/.nix-profile/bin:/run/current-system/sw/bin:$PATH`. Push every
  commit, then the aether pointer ("Point website at …"), staging only the
  submodule paths.
- Cal.com goes through `tools/calcom` (API) first. The browser is only for
  what the API can't do: turning PayPal on for a Paid Seat.
- Circles turn counter-clockwise, like a chart wheel. No season names. IAST
  for Sanskrit.
