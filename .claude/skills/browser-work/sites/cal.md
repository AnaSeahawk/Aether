# Cal.com

**Use `tools/calcom` first** (Cal.com API v2, both accounts, `--account main|circles`; keys in gopass `cal.com/api-key-main` and `cal.com/api-key-circles`): event types, schedules, availability, bookings and cancellations all go through it. See `.claude/skills/circle-booking/SKILL.md`. The browser is only for what the API can't do: PayPal on an event, PayPal app setup, and creating an API key (Settings → Developer → API keys, copied straight into gopass, never shown).

- **Sign-in:** Ana's own Chrome (Claude in Chrome). The built-in browser pane has no Cal.com or Google session.
- **Event types** live at `app.cal.com/links` (not /event-types). Seats are under the "Payments & Seats" tab.
- **Public page:** `cal.com/anaseahawk`. A slot can be opened straight into the booking form with `?date=YYYY-MM-DD&slot=<ISO UTC>&month=YYYY-MM`.
- **Cancel a booking:** `cal.com/booking/<uid>?cancel=true`; the reason is shared with the guests.
- **Test attendees:** Cal.com rejects addresses that can't receive mail (example.com/.org). Use plus-tags on Ana's Gmail only with her yes in chat.
- **Conflict checking** is account-wide. There is no per-event choice of calendars ("Consider only this booking link's bookings" needs an organization of 15+ members).
- **Finding (27 Nov 2026):** a booking on one event blocks that time on every other event of the same host. This is Cal.com's own check, not the Google calendars: with the booking written only to "Circles · Speaking Seats" (conflict check off), the listening event and the 60-minute event both lost the slot. So a speaking seat and a listening seat can't be two events on one account at the same time.
- **Check results** through Google Calendar (the GOA token): each test event writes to its own Circles calendar.
- **Isolated availability** (`useIsolatedAvailability`) is refused by the API with 403: "only available to organizations with at least 15 members" (checked 27 Nov 2026).
- **Two-seat answer (27 Nov 2026): a second host account works.** `cal.com/anaseahawk-circles` (display name Ana Seahawk; signed up under Ana's other Gmail, which stays out of this repo) holds the listening seats. Tested through the MCP: a speaking booking on `anaseahawk` left the listening slot on `anaseahawk-circles` fully open, and a listening booking left the speaking slot untouched. Test bookings cancelled.
- **Second account must keep "Hide organizer's email" on every event**, or bookers see the private address. Its Google sign-up also brought in the private name, which was changed to Ana Seahawk.
- Cloudflare's human check fails in the built-in browser pane; sign-ups go in Chrome.
- **Event settings routes (new layout, Dec 2026):** `app.cal.com/links/<short-uuid>?tabName=` `setup`, `availability`, `limits` (notice, slot interval, future-bookings date range), `payment` (paid booking, seats), `privacy` (Hide organizer's email, requires confirmation), `apps`. The "Search link settings" button finds any setting by name. Hidden-from-profile is the switch on the event's row in `/links` (on = shown).
- **Description editor:** typing a URL gets cut by the autolinker; dispatch a paste event with the URL instead.
- **Time fields on schedules** are text inputs: select all, type `2:30pm`, Tab.
- **PayPal setup:** `app.cal.com/apps/paypal` → Install app → `/apps/paypal/setup` asks for Client ID and Secret key (Ana types them).
- **Permission:** a helper's create/save clicks on Cal.com were refused (5 Dec 2026); the main agent does Cal.com edits itself.
- **API key capture (5 Dec 2026):** the create dialog offers 7, 30, 90 or 365 days, no "never". Create with 365, copy, store, then `tools/calcom --account … refresh-key` swaps it for a never-expiring key without printing it. The Copy button reports success but leaves the Wayland clipboard empty unless the Chrome window holds niri focus: `niri msg action focus-window --id <chrome>` first, then restore focus.
