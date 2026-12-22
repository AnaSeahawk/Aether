# StreamYard

## Interfaces checked

StreamYard has no public API (checked 21 Dec 2026); broadcasts are made in the browser.

## Sign-in

Ana's Chrome (Claude in Chrome). Free plan: 6 on screen, local recording 2 h/month,
one destination per stream. Ana Seahawk's YouTube channel is a connected destination.

## Routes

- **Schedule a stream:** streamyard.com/broadcasts → "Live stream" → Source "Studio" →
  pick only the destination wanted (hover the round icons for names) → title,
  description, privacy, schedule (the scheduler shows CST). A "Try StreamYard Advanced"
  box may appear on the first click: close it with X and click again. Never press its
  "Continue". Unticking the referral line in the description opens an upgrade box: leave it.
- **Guest link:** the studio URL (streamyard.com/<code>) is the guest invite link.
- Scheduled streams never go live on their own: Go Live in the studio at the hour.

## Checking results

`curl -sL -A "Mozilla/5.0" https://www.youtube.com/watch?v=<id>` and grep for
`"isUnlisted":true` and `"isUpcoming":true`.
