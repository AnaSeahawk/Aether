# Handover: The Pulse of Life, going live (written 5 December 2026, evening)

For a fresh session. Ana is home, signed in to PayPal and to her **second Cal.com account** (`cal.com/anaseahawk-circles`) in her own Chrome. The job: open both seats for The Pulse of Life, then publish the website changes and send the letter. Fuller history: `handover/2026-12-05-pulse-of-life.md`.

Load first: `circle-booking`, `living-year-circles`, `browser-work` (and its `sites/cal.md`), `curator`. Ana's rules: a task is her yes to every click; still ask before sending to others, money, deletes, terms. She never runs a CLI. Passwords, PayPal keys and codes are typed only by Ana.

## The Circle

The Pulse of Life, Monday 21 December 2026, 14:30–16:30 CST (America/Mexico_City), a **Witnessed Circle** hosted by Ana with **Li Goldragon**, astrologer and guest speaker. Six speaking seats in all (Ana and Li hold two), so **4 open to book at US$10**; listening seats **US$5**; the open seat is never booked. Google Meet room: `https://meet.google.com/pqw-mjnd-xtf` (event in Ana's primary Google Calendar).

## Done

- **Speaking seat** on the main account: event type **8186216**, `https://cal.com/anaseahawk/pulse-of-life-2026-12-21-speaking`, hidden, 4 seats, schedule 2729309, `slotInterval` 30, booking window 21 Dec only, location = the Meet link, writes to "Circles · Speaking Seats". API shows 21 Dec 14:30, 4 of 4 open. **PayPal is NOT on yet: it books free.**
- **Website** (`Components/website`, all commits local, nothing pushed; last `096341a`):
  - Conversations & Circles: booking first (with the Ana/You call picture), then subjects in order Living as Art, Place Readings, A Website of One's Own; then Circles in two styles: **Open Circle** (ring of eight; poster of Ana, Megan, Fiona linking to circle.mother-spirit.com) and **Witnessed Circle** (two-ring diagram; poster of Ana and Li linking to the programme); "How a Witnessed Circle is held" (`#held`) with a labelled acts-and-intervals run; The Living Year Circles; groups choose a style by size.
  - Programme (`The-Living-Year/pulse-of-life/programme.md`, build `python3 tools/pulse-of-life/build.py`): evening only, Li as astrologer, no next-Circle dates; a "This evening" box at the top and a "Take a seat" box at the end, each with Ana and Li's photo and two buttons. The listening button is the placeholder `#book-listening` in **two places**.
- Phone previews (private artifacts): Conversations `https://claude.ai/artifact/9R9rSkv6dw9jF8GYXKxcZa` (v8), programme `https://claude.ai/artifact/Mr7tobXNf6escfHDEAdqyZ` (v11). Rebuilt from the local pages with a scratch script that inlines all CSS and images.

## Giving the agent access

- **Cal.com MCP** (main account) may need signing in again: if its tools ask for authorization, Ana runs `/mcp` in the app and signs in. It reaches the main account only.
- **The second Cal.com account and PayPal are edited in Ana's Chrome** through Claude in Chrome. Ana connects it from the Claude side panel of the extension (puzzle-piece icon → Claude → sign in). On 5 Dec it was not connected. The built-in browser pane fails Cal.com's Cloudflare check.

## Next, in order

1. **PayPal on the speaking seat** (main account, Chrome): event 8186216 → Apps → PayPal on, US$10, collect on booking. The API cannot set payment. Check afterwards with `get_event_types` that `metadata.apps.paypal` shows price 1000.
2. **PayPal on the second account**: Ana creates a Live REST app at developer.paypal.com (same PayPal account as the main), then in the second Cal.com account installs PayPal and pastes her Client ID and Secret herself.
3. **Listening cap**: ask Ana (it was 100 earlier).
4. **Listening seat** on the second account (Chrome): title `The Pulse of Life · Listening seat`, slug `pulse-of-life-2026-12-21-listening`, 120 min, seats on with the cap, show seats left, hide attendees, hidden from profile, one-day schedule 14:30–16:30 America/Mexico_City (weekly Monday slot + 21 Dec override), slot interval 30 min, booking window 21 Dec only, location = the Meet link, PayPal US$5 on booking, **Hide organizer's email ON**, name Ana Seahawk. Check with `get_availability` (username `anaseahawk-circles`, that slug): 21 Dec 14:30 with the full count.
5. Wire the listening link into `programme.md` (both `#book-listening`), rebuild, commit.
6. Shorten The Living Year page's Circles section (it repeats the seat explanation) to a line pointing to `/conversations/#held`.
7. Show Ana the refreshed previews. On her **"publish"**: push the website; never request a new `?v=` CSS URL before the page using it is live. Check the live pages on a phone width. Link the programme from The Living Year calendar and the home page "Next on the calendar".
8. **The letter** (Kit, to all Soli Lunar Guide subscribers): just the news. The guide PDF and guide page link; the Women's Shivambu Circle (Friday 11 December, with Fiona and Megan, circle.mother-spirit.com); The Pulse of Life with the programme link and booking. Show Ana the full draft and send only on her yes. Routes: `.claude/skills/browser-work/sites/kit.md`.
9. Then the guide PDF, printed from the live guide page.

## Update, 5 December 2026, late evening: LIVE

Steps 1–7 done. Both seats take PayPal and the website is live (website `2ccde5e`, batch `PUBLISH_BATCH_2026-12-05-pulse-of-life.md`).

- Speaking seat, main account: event 8186216, PayPal US$10 on booking (`metadata.apps.paypal.price` 1000), 4 of 4 open.
- Listening seat, second account: event **8187335**, `cal.com/anaseahawk-circles/pulse-of-life-2026-12-21-listening`, schedule 2729634 "Pulse of Life 21 Dec", 100 seats, PayPal US$5 on booking (new Live REST app "Cal.com Circles"; Ana entered the keys), hidden, Hide organizer's email on, 100 of 100 open.
- The Meet event in Ana's primary calendar was busy and hid the speaking seat; it is now marked Free (no guests notified). Rule added to `circle-booking`.
- Chrome is now signed in to the **main** Cal.com account.
- Live: the programme's seat buttons go to both pages; The Living Year has the Pulse of Life card and the shortened Circles section; the home page lists it under "Next on the calendar". Checked at 375px.
- Not yet tested: a real paid booking on either seat.

Still to do: **step 8, the letter** (show Ana the full draft; send only on her yes), then **step 9, the guide PDF** from the live guide page.

## Later still: email deliverability and the letter

- anaseahawk.com and mother-spirit.com have **no mail DNS** (no MX, SPF, DKIM, DMARC; checked over DNS-over-HTTPS). Li never sent the Cloudflare invite; he makes DNS changes himself.
- **Sent to Li** (5 Dec, from Ana's Gmail, Ana's approval in chat): Email Routing for letters@ and contact@ → anaseahawk@gmail.com, DMARC `v=DMARC1; p=none;`, and Kit's own records to follow (or an invite with DNS access).
- **Next:** read Kit's sending-domain records (app.kit.com → Settings → Domains, in Ana's Chrome) and send them to Li in a short note; confirm Cloudflare's destination-verification email when it arrives; then set letters@anaseahawk.com as Kit's from address.
- **Newsletter draft** shown to Ana in chat (subject "Two Circles before the winter gate"). Open: whether the A5 PDF goes in this letter or at the new moon as the guide page promises.

## 6 December 2026: Athena (Li's assistant) and Kit's records

- Athena Goldragon (athenagoldragon@gmail.com), Li's assistant, turned on Cloudflare Email Routing for anaseahawk.com and mother-spirit.com, added DMARC `p=none`, and sent Ana a Cloudflare invite (DNS of both domains only; not accepted, not needed).
- Ana's routing destination anaseahawk@gmail.com is **verified** (Cloudflare link opened in Ana's Chrome). Athena now forwards letters@ and contact@.
- Kit → Settings → Email → "Set up your Verified Sending Domain" started for anaseahawk.com. Records: CNAME `ckespa` → `spf.dm-d6f40ab892355503.sg1.convertkit.com`; CNAME `cka._domainkey` → `dkim.dm-87e3f9f79373c05e.sg1.convertkit.com`; CNAME `cka2._domainkey` → `dkim2.dm-96bfaab8b79ceb50.sg1.convertkit.com`; TXT `_dmarc` already in place.
- Sent to Athena by reply (Ana's yes in chat), asking for DNS-only CNAMEs.
- **Next:** when Athena confirms, press Validate in Kit's dialog, add letters@anaseahawk.com as from address and make it default. The letter goes on 8 December (new moon), the A5 PDF at the new moon as the guide promises.
- **Done, 6 Dec:** Athena added the CNAMEs and forwarding; DNS checked; Kit validated anaseahawk.com; "Ana Seahawk <letters@anaseahawk.com>" added, confirmed (Kit's mail arrived in Gmail through letters@, so forwarding works) and set as Kit's **default** from address. Next: put the letter into Kit as an unsent broadcast for Ana to read.
- **The letter, 6 Dec:** Kit broadcast 27485894 "Two Circles before the winter gate" (draft, Text only template, one HTML block). Carries the guide link, the A5 PDF (`/The-Living-Year/guide/A-Soli-Lunar-Guide-A5.pdf`, printed from the live page, 46 pages), and both Circles with cropped photos at 260px (`/assets/letters/2026-12/`). Women's Circle: seats limited, US$5. Test reached Ana's Gmail (Promotions) from letters@. Ana chose to send it now rather than at the new moon; **sent only on her yes** after she reads the test.
- Open: the guide page's sign-up still promises the PDF "at the new moon of 9 December"; new subscribers after this send need the PDF in Kit's confirmation email or the page's own link.
- **Scheduled, 6 Dec:** broadcast 27485894 goes to all 12 subscribers on **Monday 7 Dec, 10:00 EST (15:00 UT)**, Ana's choice. Letter now says the A5 edition comes with it "a little before the new moon", and adds: a letter each new moon, short notes between when a Circle or call is set at short notice; a free Mother Spirit call is already planned before the next new moon.
- Kit form 10224590: after confirming, redirects to the PDF on anaseahawk.com (was an older uploaded PDF); welcome email's last line adds the short notes between new moons. Saved & published.
- Website `5fdfdd1` (local, **not pushed**): sign-up wording on home, guide page (via build.py) and The Living Year: the guide arrives as a welcome; letter each new moon, short notes between. Waits for Ana's "publish".

## Mother Spirit Open Circle, 13 Dec 2026 (set up 6 Dec)

- *The Wisdom We Gather Along the Way*, Sunday 13 Dec, 17:00–18:30 UT (11:00 Mexico City), hosted by Ana Seahawk, free (dāna).
- Cal.com main: event 8192992, slug `mother-spirit-open-circle-2026-12-13`, 27 seats, hidden, schedule 2731396, booking window 13 Dec, location = the Meet link (private).
- Google Calendar primary: event `70ef19ubu109esjgp7onpr2gd4`, marked Free (transparent) so it does not hide the Cal.com hour.
- Live: mother-spirit.com/gatherings/open-circle/ (mother-spirit-webpage df872f4), Gatherings card; anaseahawk.com Conversations card + Women's Circle date (website 5706397).
- Done 6 Dec evening: Kit broadcast 27485894 is now "Three Circles before the winter gate" (order Women's, Open, Pulse; hosts named in full; 240px photos; outlined Details buttons), still scheduled Mon 7 Dec 10:00 EST = 15:00 UT, 12 subscribers; test arrived in Ana's Gmail.
- Done 6 Dec night: Cal.com workflows 539102 "Open Circle · 24 hours before" and 539103 "Open Circle · 1 hour before" on the main account, email to attendees (default text, carries the meeting link), active on event 8192992 only. Cal.com shows an expired Zoom permission banner; Zoom is unused (Meet is the default).
