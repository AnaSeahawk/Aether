# YouTube

## Interfaces checked

The YouTube Data API cannot set a channel's links, so link and profile edits go
through YouTube Studio in the browser.

## Sign-in

Ana's Chrome (Claude in Chrome). The browser pane holds only the Mother Spirit
Google account, which manages no channel. Chrome has two Google accounts signed
in with these channels:
- Ana Seahawk (@anaseahawk), Mother Spirit (@MotherSpiritCommunity) and Seahawk
  Broadcast (@SeahawkBroadcast);
- Soil Makers (@lifestylesforchange, channel id UCJsiffL5swNOi37qDOsk8ZQ), an old
  channel whose description points to @anaseahawk.

## Routes

- **Switch channel:** studio.youtube.com, then avatar → Switch account → the channel.
- **Channel links:** Customization → Profile → Links → edit a row in place →
  Publish (top right). Studio confirms with "Changes published".

- **Delete a video:** studio.youtube.com/video/<id>/edit (Studio must be on the owning
  channel first, or the page is blank/"Oops") → ⋮ top right → Delete → tick "I understand…"
  → Delete forever. Check the dialog's title and date before confirming. Only on Ana's own
  word in chat; a helper refuses a relayed yes, so the main agent clicks.

## Checking results

Run `curl -sL -A "Mozilla/5.0" https://www.youtube.com/@<handle>/about` and grep
for `q=http` to list the channel's links without a browser.

- **Upload a video:** Studio on the owning channel → Create → Upload videos; the hidden
  "file-input" takes the file. The Chrome upload tool stops at 10.4 MB a call (23 Dec 2026),
  so a full-quality Short does not fit, and packing 89 seconds into 10 MB softens the
  picture. Links in a Short's description can be read but not tapped.
  - An 89-second Short packed as AV1 at about 780 kb/s fits the limit and looks only a
    touch softer. Pages: Details (title, description, not Made for Kids) → Next → Video
    elements, Next → Initial check, Next → Visibility: Private → Save.
  - **Going public:** /video/<id>/edit → Visibility → Public → Done → Save. YouTube's
    checks take about 10 minutes; "still checking your content" means wait, not Publish
    anyway. Confirm signed out with youtube.com/oembed?url=<link>.
- **Find streams, unlisted ones too:** /channel/<id>/videos/live (the address ending in
  /content/live shows an error page). Studio → the video → Editor trims a stream already
  on the channel, so a long recording need not be uploaded again.
- **Memberships** (help page 13429240, read 23 Dec 2026): 500 subscribers, 3 public uploads
  in 90 days, and 3,000 watch hours in a year or 3 million Shorts views in 90 days.
- **Ana Seahawk channel** (id UC6UhKKH3-R8GhsoadsmFlPA), 23 Dec 2026: links in descriptions
  are not clickable until Ana does YouTube's one-time verification. The Earn tab gives
  subscribers and watch hours; count recent public uploads on the Content page.
- **Trim a video in Studio** (23 Dec 2026): /video/<id>/editor → Trim and cut. Type the
  start in the time box (H:MM:SS:FF, 30 frames a second) → New cut → type the end → tick.
  Repeat, then Preview, then Save. Saving is permanent on YouTube, so first check that the
  whole recording is kept elsewhere. It is applied in minutes to hours; until then viewers
  see the old version and the editor is locked. Studio must be on the owning channel.
  - `yt-dlp -J <link>` gives YouTube's own word timings, to check a cut list against.
- **A long video onto a second channel:** no hands-free route found (23 Dec 2026). The Chrome
  upload tool is too small, and StreamYard publishes only recordings in its own library
  (up to 2 hours, Edit → Videos 16:9 → Publish). Studio → ⋮ → Download gives the trimmed
  file (720p, 97 min was 584 MB); Ana drops it once into the other channel's upload window.
  Done this way 23 Dec 2026. `google-chrome-stable <upload address>` opens the upload window
  in a front tab; put the folder beside it with niri at 50% each.
  - **Write the words after publishing, or check them again.** A draft's Edit draft →
    Publish put the channel's default description back over the one saved on /edit.
- **Memberships on Ana Seahawk** (23 Dec 2026): the Earn tab asks for 1,000 subscribers and
  4,000 hours, though Mexico is on the list for the lower step (500, 3 uploads, 3,000).
  Settings → Channel → Country of residence is empty, which may be why. Not proven.
- **A video can change after it was checked.** Short 1 was public on both channels in the
  afternoon of 23 Dec 2026 and private on both that evening, not by the agent. Ana
  keeps it private on purpose. Ask before turning such a video public again.
- **Ban someone** (24 Dec 2026): set on each channel separately. Studio → Settings →
  Community moderation → User management → Hidden users → Manage (the fourth Manage) →
  paste the person's channel address → pick the match → Done → Save. Reopen the list to
  check. It also removes their existing comments; they are not told. The Data API bans
  only from a comment or a live chat, so a ban by address goes through Studio.
  - Studio keeps its own channel, apart from youtube.com: switch from Studio's own avatar
    menu. In a half-width window the Done button falls off the edge; widen it first.
