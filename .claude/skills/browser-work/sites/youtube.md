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

## Checking results

Run `curl -sL -A "Mozilla/5.0" https://www.youtube.com/@<handle>/about` and grep
for `q=http` to list the channel's links without a browser.
