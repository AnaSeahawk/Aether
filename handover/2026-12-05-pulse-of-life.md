# Handover: The Pulse of Life, the first Circle (5 December 2026)

For a fresh session whose one focus is launching **The Pulse of Life Circle**, Monday 21 December 2026, 14:30–16:30 CST (winter gate 14:50 CST, 20:50 UT). Follows `handover/2026-12-05.md` (the Soli Lunar Guide work of the same day).

Load first: the `living-year-circles` skill (seat rules, updated 5 Dec), `circle-booking` (Cal.com), `writing-voice`, `curator`. Ana's standing rules apply: web first, never PDF first; every circle runs counter-clockwise like a chart wheel; IAST for Sanskrit; limit "I"/"you"; a task is her yes to every click, but ask before sending to others, money, deletes.

## Where it stands

- **Programme page built, NOT live.** `Components/website/The-Living-Year/pulse-of-life/`
  - words: `programme.md` (pandoc Markdown, front matter: title, eyebrow, deck, description);
  - figures and tables: `parts/*.html` (year-as-a-wave, the-analemma, two-zodiacs-at-the-gate, the-eight-phases, the-two-forces, the-four-directions, the-afternoon, the-two-rings, table-lun/sky/order/watch/pos);
  - style: `programme-v1.css` (programme voices and tables) on top of the guide's `guide/guide-v1.css` (figures);
  - images: `assets/pulse-of-life/` (cover.webp, instruments.webp, mark.webp);
  - build: `python3 tools/pulse-of-life/build.py`; reading copy: `python3 tools/pulse-of-life/standalone.py out.html`, then publish to Ana's programme artifact https://claude.ai/artifact/Mr7tobXNf6escfHDEAdqyZ (version 6). The artifact is now only a reading copy; the Markdown is the master. The diagrams artifact https://claude.ai/artifact/DkxytegTtV3UnBzW4JifqW is superseded (its eight phases still run clockwise; don't reuse it).
  - `_config.yml` keeps `programme.md` and `parts/` from being served.
  - Website commit `864951a` is local only (also carries the dark-mode Moon fix for the guide, CSS `?v=20261205d`). Push when Ana says "publish". **Never request a new `?v=` CSS URL before the page using it is live**: Cloudflare then caches the old file under the new name.
- Checked at 390 px, light and dark. Eight phases mirrored to counter-clockwise, New Moon dark, balsamic a crescent, the gate marked at 150º.
- **Cal.com:** no Pulse of Life event yet (only hidden test seats "speaking-seat-test" / "listening-seat-test" on the main account). Ana: use **her one main Cal.com account** now (the circle-booking skill describes two accounts; follow Ana).
- **Nothing links to the programme yet** from The Living Year, Conversations & Circles, or the home page calendar.

## Ana's decisions today (5 Dec)

- **Contributions:** US$10 for a speaking seat, US$5 for a listening seat, worded as a contribution ("held with a contribution of US$10"; never "donation", never "sold"). She earlier toyed with a flat US$5 for this first one and dropped it for this plan.
- **Six speaking seats in all, host included.** Ana holds one; **Li Goldragon is guest speaker** and holds another; so **four speaking seats are open to book** on 21 Dec, plus the one empty/open seat. Never more than six speakers plus the open seat.
- **Split the page in two** (agreed in principle; Claude recommended it):
  1. **How a Circle is held**: lasting, general. Two rings; six speaking seats and who counts toward them; the open seat; listening seats; contributions; the shape of an evening (Overture, acts, intervals, Curtain, without the evening's titles); the recording note; how to book. Proposed home: grow the Circles part of Conversations & Circles (`/conversations/`, which already opens "Every voice counts.") rather than a second page saying the same; Ana to confirm.
  2. **Each programme**: only that evening's content (theme, acts by title, sky, instruments, what to watch). A "This evening" box near the top: date/time, seats open that evening, the two contributions, a booking button for each seat, "How a Circle is held →". Running order with times can stay. Move "Two kinds of seat", "The open seat" and the recording note out to the general page.
- **The letter** (first new-moon letter, to the whole Soli Lunar Guide list in Kit): **just the news**, sent **as soon as Ana approves the draft** (not held for the new moon). Contents: the guide PDF and a link to the guide page; the Women's Shivambu Circle, Friday 11 December (paid, with Fiona and Megan via Mother Spirit, register at circle.mother-spirit.com); The Pulse of Life with the programme link and booking. Show Ana the full draft before sending.
- **Guide PDF:** printed from the live guide page only once the website is settled.

## Open questions for Ana

1. **"Open seat" or "open chair"?** decisions.md (27 Nov) chose "the open seat"; the updated skill says "open chair". Pick one, everywhere.
2. **How the open seat works.** The skill: the host invites one listener who raises a hand, as time allows. The programme says any listener may take it. Align the wording to the skill unless Ana says otherwise.
3. **Where "How a Circle is held" lives** (inside `/conversations/` or its own page).
4. **Li's billing:** how Li is named on the programme and the page ("with Li Goldragon, guest speaker"?), and whether he has a line about himself.
5. Booking details for Cal.com: listening cap (was 100, no limit shown), payment app (PayPal on the main account), the "programme name" of the event type.

## Next steps, in order

1. Settle questions 1–3 with Ana; write the general "How a Circle is held" text (writing-voice), preview in an artifact.
2. Trim the programme to the evening; add the "This evening" box.
3. Create the two Cal.com seats for 21 Dec on the main account (4 speaking, listening per Ana), get the links, wire them into the programme.
4. Ana's "publish": push website, link from The Living Year calendar, Conversations & Circles and the home page "Next on the calendar".
5. Draft the letter in Kit (broadcast to all subscribers), show Ana, send on her yes. Kit needs Ana signed in to app.kit.com (routes: `.claude/skills/browser-work/sites/kit.md`); also replace the guide form's confirmation-email PDF and add the guide-page link.
6. Then the guide PDF.
