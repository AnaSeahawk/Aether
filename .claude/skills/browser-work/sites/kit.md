# Kit (app.kit.com)

- **Sign-in:** Ana is signed in in her own Chrome (Claude in Chrome).
- **Forms:** `/forms`, then the "Forms" tab, then "New form".
- **Sending settings:** `/account_settings/email`. "Domains" is in the
  Settings menu.
- **API check:** the public V3 API key is in gopass at `kit.com/v3-api-key`.
  Use it to check forms and tags after a helper's changes. Pipe it in; never
  print it.
- **Form editor:** `/forms/designers/<id>/edit?iframe=false`. Its only save
  button is "Save & Publish", which publishes the form, so ask Ana first.
- **Welcome email:** the form's Settings has no "Incentive" section; it is
  called "Confirmation email". "Send confirmation email" is on by default,
  which makes it double opt-in. "After confirming" offers Download with a
  file upload, and Kit renames the file it is given.
- **Forms so far:**
  - "Ana Seahawk" 9877706 (uid f98310d679), older; no page uses it;
  - "Mother Spirit" 9993901, used by mother-spirit.com. Since 2026-12-23 its
    confirmation email has words of its own, comes from Mother Spirit
    <letters@mother-spirit.com>, and leads to the Gatherings page;
  - "The Soli Lunar Guide" 10224590 (uid 78f97b8f73), published 2026-11-21, "Clare"
    template, email field only;
  - "Women’s Śivāmbu Circle" 10224695 (uid f13d154062), published
    2026-11-21, used by circle.mother-spirit.com. Its confirmation email has
    words of its own since 2026-12-23, signed Ana, Megan and Fiona, and
    confirming leads back to the Circle's page.
- **Edit a confirmation email:** Settings, "Confirmation email", "Edit Email
  Contents". Triple-click a line and type over it; the button's label the same
  way. Save there, Save in Settings, then "Save & Publish". Reload and read back.
- **Recommendations (Creator Network):** `/creator-network`, then Settings,
  then Recommendations. "Edit" picks which forms show other creators'
  newsletters; as of 2026-11-21 none do, and "Enable by default" is off.
- **Helpers:** they decline or are refused on save, publish and settings
  clicks. The main agent makes those clicks, where Ana's yes was given.
- **Add a subscriber by hand:** `/subscribers`, then "Add subscribers", then
  add a single subscriber, with first name, email and a tag (no form, so no
  confirmation email). A new tag can be made from that dialog's "new tag"
  toggle. Search with the status filter cleared to see unsubscribed people too.
  New subscribers can take 10–30 seconds to show in the list.
- **Send an old letter to a few people:** open the sent broadcast, use
  "Duplicate", then on the Publish step tick "Send email" and replace "All
  Subscribers" with "Subscribed to → tags → <tag>". The "Review Broadcast"
  modal shows the recipient count and a black "Send email" button. Helpers
  stop at that modal; the main agent sends.
- **Edit a letter's body:** Ana's letters are one custom HTML block. Hover the
  block and press its "Edit" (the block's toolbar can cover it), change only
  the passage in the "Edit HTML" box, then Save. Kit autosaves the draft;
  reload the page and read the text back.
  The box is a Slate editor that keeps its own copy of the text. For more than
  a short passage, select the range and dispatch a `paste` ClipboardEvent whose
  DataTransfer holds the new text; that saves. `execCommand('insertText')` over
  a long range looks right in the box but does not save (22 Dec 2026).
- **Send a test:** on `/campaigns/<id>/draft`, the eye icon "Open preview
  email", then "Send test email", then "Send preview". The address is already
  Ana's own. Reload the draft first: a test sent without a fresh load may
  never arrive, though Kit says "Sent". It lands in Gmail's Promotions tab;
  check with gws, not by eye.
- **Send only to those who had an earlier letter:** on the Publish step, "Add
  Filter" → "Subscription date" → before → the day (or "after", for those who
  joined since). Look at the count beside
  "Select your subscribers" before Continue: the list grows between letters.
- **Tags so far:** "Mother Spirit hosts" 27089252 (Fiona and Megan, 9 Dec 2026).
