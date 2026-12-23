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
