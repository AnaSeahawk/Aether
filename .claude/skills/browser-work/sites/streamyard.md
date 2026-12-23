# StreamYard

## Interfaces checked

StreamYard has no public API (checked 21 Dec 2026); broadcasts are made in the browser.

## Sign-in

Ana's Chrome (Claude in Chrome). Core plan, billed monthly (read
23 Dec 2026): 10 in the studio in all, hosts included; 3 destinations per stream;
50 h of recordings kept; 10 h per stream; 6 AI clip sets a month; one cohost seat,
already used. Connected YouTube destinations include Ana Seahawk and
Mother Spirit (@MotherSpiritCommunity; StreamYard shows no handle, hover for the name).

## Routes

- **Schedule a stream:** streamyard.com/broadcasts → "Live stream" → Source "Studio" →
  pick only the destination wanted (hover the round icons for names) → title,
  description, privacy, schedule (the scheduler shows CST). A "Try StreamYard Advanced"
  box may appear on the first click: close it with X and click again. Never press its
  "Continue". Unticking the referral line in the description opens an upgrade box: leave it.
  Privacy starts as Public, so set Unlisted; privacy, hour, minutes and AM/PM are
  plain selects. The row's three-dot menu → "View on YouTube" holds the video id.
- **Change a broadcast's destination:** three-dot menu → Edit → pick the new channel,
  deselect the old. Removing the old one resets the broadcast to "Record only" and wipes
  description, schedule and privacy: fill them in again before saving. Leave "Delete on
  YouTube" unticked unless Ana has said to delete; the old upcoming post then stays on
  the old channel. The studio link does not change; a new YouTube post is made.
- **Read the right studio link:** take it from that row's own "Enter studio" href; the
  first link on the page belongs to whichever broadcast is listed first.
- **Guest link:** the studio URL (streamyard.com/<code>) is the guest invite link.
- Scheduled streams never go live on their own: Go Live in the studio at the hour.

## Checking results

`curl -sL -A "Mozilla/5.0" https://www.youtube.com/watch?v=<id>` and grep for
`"isUnlisted":true` and `"isUpcoming":true`.

Plan and features: streamyard.com/plan (the info circles explain each one). Storage
and AI clips used are at the lower left of the home page; seats are under Members.
Help pages (support.streamyard.com) refuse automated fetches but open in Chrome.

## Recordings and clips (23 Dec 2026)

- Library → the recording: **Download** (whole recording, sound only) and the
  **Local recordings** tab (each person's own camera, 1080p, own Download button).
  "Complete upload" beside a name means that person must reopen StreamYard in the
  same browser to finish.
- **Edit** → Shorts and Reels (9:16): trims one unbroken stretch only, up to 3
  minutes, everyone small with blur above and below. Its transcript can hang on
  "Generating". **Generate clips** is their AI: Ana does not want it used.
- Local cameras start a fraction of a second apart; line them up by their sound.
