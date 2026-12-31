# Xgo Local Events — v1000.0

An original demo events board for Sunshine Coast local markets and community events. Single file, works offline — open `index.html` in a browser.

## Version history

- **v100.0 (13 Dec 2026)** — Music, art festivals & Ticketek (Joel's request): board now covers local music events and art festivals as well as markets and community events, with filters Music / Art Festival / Markets / Community and a "By category" sort. Ticketed demo events link out to Ticketek's verified Queensland what's-on page (`premier.ticketek.com.au/shows/whatson.aspx?d=NDays&dn=30&c=2053`, verified 13 Dec 2026 — Ticketek's own site needs cookies in a text fetch, so no specific real event, date, venue, price or Ticketek event page is invented or linked anywhere). New demo samples: Demo Live Music Night (Fri, ticketed), Demo Acoustic Afternoon (Sun, ticketed), Demo Sunshine Art Festival (Sat, ticketed), Demo Street Art Walk (Wed, free) — board total now 16 events (4 markets + 12 demo). Ticketek card section, per-event "Check tickets on Ticketek" links, detail-panel Ticketek button, CSV gains Category + Tickets columns. Caught and fixed a real bug in the new category sort (music's order value 0 was treated as missing). Re-tested: **40/40 jsdom checks pass, 0 JS errors**; `node --check` PASS.
- **v91–v100** — Final polish (see v100.0 above).
- **v81–v90** — Dark mode toggle: a Dark/Light button in the header, saved locally (`xgo_local_events_theme_v1`), overriding the system setting when set; no stored choice still follows the system setting.
- **v71–v80** — Week insight: the week view now names the busiest day (Saturday, 5 events) and the quietest days (Monday, Tuesday, Thursday, Friday, 1 event each), computed from the same data — and every day of the week now has at least one listed event, thanks to the new demo events.
- **v61–v70** — "What's on this week" view: one row per day (Sun–Sat) with the count and event names, today highlighted; tap a day to filter the board to that day. Counts come from the same day → events map, no new data.
- **v51–v60** — Exports, all local files made in the browser: filtered list as `.csv` (name, type, days, hours, place), my favourites as `.txt`, and a Print board button with a print stylesheet (controls, filters and demo log hidden on paper). Filenames carry the v100.0 version.
- **v41–v50** — Peak performance: cached DOM lookups (one query per element for the life of the page) and event delegation — one click + one keydown listener on the event list instead of a listener pair on every row.
- **v31–v40** — Accessibility pass: skip link to the events list, `aria-live="polite"` on the event count, focus moves to the detail heading when a detail opens and returns to the event row on close, Space as well as Enter opens an event from the keyboard, labelled week-view and theme controls; reduced-motion support kept.
- **v21–v30** — Copy event summary: the detail panel has a Copy button that copies a plain-text summary of the event (name, days, hours, place, demo note); clipboard is used where available and the copy is logged in the demo log either way.
- **v11–v20** — Four more demo community events, each clearly labelled DEMO with sample times and a sample location only: Demo Monday Yoga in the Park (Mon), Demo Tuesday Story Time (Tue), Demo Thursday Walking Group (Thu), Demo Friday Night Trivia (Fri). Board total is now 12 events (4 markets + 8 demo). No real events invented.
- **v2–v10** — Sort control (by day of week, by name A–Z, markets first), "This weekend" (Sat + Sun) day filter, and a Clear all filters button that resets day, type, search and sort together.
- **v1.2 (13 Dec 2026)** — Peak Performance upgrade: single cached time formatter for the demo log; search text precomputed per event and search debounced to 150 ms; "today" uses the day computed once per render; event list built in a DocumentFragment with DOM nodes; "what's on today / next" is a day → events map lookup, and the today/next lines are only rewritten when their text actually changed.
- **v1.1 (13 Dec 2026)** — 2027-spec polish: rounder (18px) glassy cards with soft shadows, SVG calendar icon in the header, tabular numbers on the event count line; on-screen **Demo log · simulated entries only** panel (timestamped local demo entries, capped at 20, with a Clear button; session-only, not saved or sent anywhere); 44px touch targets, visible keyboard focus, dark-mode colours (follows your system setting), responsive phone + desktop layout, no external resources.
- **v1.0 (13 Dec 2026)** — First release. Demo board with 4 real markets, 4 demo community events, today/next lines, day and type filters, search, detail panel, favourites saved locally.

## What's in it

- **4 real markets, only with the days and hours already known** — nothing else invented about them:
  - Eumundi Markets — Wednesdays & Saturdays (hours not listed in this demo)
  - Noosa Farmers Market — Sundays (hours not listed in this demo)
  - Kawana Farmers Market — Saturdays, 7am–12pm
  - Yandina Country Market — Saturdays, 6am–12pm
- **12 demo events, each clearly labelled DEMO** — 8 community (Demo Community Picnic, Demo Garage Sale, Demo Neighbourhood Book Swap, Demo Park Clean-Up Morning, Demo Monday Yoga in the Park, Demo Tuesday Story Time, Demo Thursday Walking Group, Demo Friday Night Trivia), 2 music (Demo Live Music Night, Demo Acoustic Afternoon) and 2 art (Demo Sunshine Art Festival, Demo Street Art Walk). Made-up samples with sample times and a sample location only, to show how the board works and how the Ticketek link works. Not real events.
- **Tickets — Ticketek** — ticketed demo events (the 2 music events and the art festival) show a "Check tickets on Ticketek" link in the list and in the detail panel, plus a Ticketek card on the board. Every Ticketek link goes to Ticketek's verified Queensland what's-on page — no specific real event, date, venue, price or Ticketek event page is invented or linked. The app sells no tickets and shows no prices. Xgo is not affiliated with Ticketek.
- **What's on today** — computed from the real day of the week, plus the next day with events.
- **What's on this week** — one row per day with counts and names; tap a day to filter to it. Busiest day: Saturday (5 events). Quietest: Monday, Tuesday, Thursday, Friday (1 event each).
- **Filter by day** — All days, Today, This weekend, or any weekday (Sun–Sat).
- **Filter by type** — All events, Music, Art Festival, Markets, Community, My favourites.
- **Search** — by event name or place (debounced).
- **Sort** — by day of week, by name (A–Z), markets first, or by category (music → art → markets → community).
- **Detail panel** — tap (or Enter/Space on) any event for days, hours, place and a note that no tickets are sold here; ticketed events show a "Check tickets on Ticketek" button; focus moves into the panel and back on close; Copy event summary button.
- **My favourites** — save events; stored locally in the browser only (`xgo_local_events_favs_v1`), with a favourites-only view and a favourites `.txt` export. Nothing leaves the device.
- **Exports** — filtered list as `.csv`, favourites as `.txt`, print stylesheet. All created locally in the browser.
- **Dark mode toggle** — header button, saved locally (`xgo_local_events_theme_v1`); without a saved choice it follows the system setting.
- **Demo log** — timestamped local demo entries (filters, sorting, favourites, detail views, theme, exports), capped at 20, with a Clear button; session-only, not saved or sent anywhere.

## Honest limits

Demo only — not a live events guide. Xgo is not affiliated with any market listed or with Ticketek. No tickets, prices or bookings are sold or handled in the app — ticketed events link out to Ticketek's Queensland what's-on page only, and no real event dates, times, venues, artists or Ticketek event pages are invented. The demo music, art and community events are labelled DEMO wherever they appear. Market hours can change — the app says to check with each market before going.

Original design, no copied branding, no external scripts or images.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Test

jsdom tests (test script in `/tmp/localevents-test/test.js`, jsdom from `/tmp/xgo-test/node_modules`): page loads with 16 events (4 markets + 12 demo: 2 music, 2 art, 8 community), market days/hours exactly as given, no invented hours for Eumundi/Noosa, all demo events labelled DEMO, Saturday/Sunday/Weekend filtering, Today view, type filters (Music 2, Art 2, Markets 4, Community 8), Ticketek links only on the 3 ticketed demo events and only to the verified Queensland what's-on URL, no invented Ticketek event URLs anywhere in the file, detail panel Ticketek button shown/hidden per event, category sort (music first — caught a real 0-is-falsy bug), debounced search, all four sorts, clear-all filters, week view (7 rows, busiest/quietest computed), week-row click to filter, detail panel (open/close/Escape/focus in and back, copy text), favourites add/remove/persist, favourites-only view, favourites `.txt` and filtered `.csv` exports (CSV now has Category + Tickets columns), dark-mode toggle + persistence, demo log + clear, skip link, aria-live count, print/reduced-motion/responsive CSS, spacing scale, no fetch/XHR. Re-tested after the Ticketek rework (13 Dec 2026): **40/40 jsdom checks pass, 0 JS errors**; `node --check` PASS on the extracted inline script.

Subscription: A$20/month via the official Stripe checkout in this package.

Status (30 Dec 2026): part of the Xgo catalogue on GitHub (ask-first, permission-only; only moelzy merges). Subscription-only via Xgo Premium A$20/month at the official Stripe checkout in this package — no one-off sale. Local upgrades batch for moelzy's approval before pushing.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.


## New specifications (28 Dec 2026) — v1000.0

Local upgrade to the Xgo new specifications; not published/pushed in this run. Separate and single-purpose.

- **Version:** v1000.0, shown in the app and page title.
- **Navigation:** left-hand scrolling icon rail; every rail button works (Top, the main sections, and Help/limits).
- **Phone-first:** responsive layout checked for no horizontal overflow at 390px wide; everything stays in line.
- **Honest demo limits:** Demo board with sample/local listings only — not a live events feed; always check the venue/organiser before going, and ticket links go to the official seller.
- **Local / privacy:** Favourites stay in this browser on this device; no network calls except official outbound ticket links you tap.
- **How to use:** open `index.html` in a browser, use the left icon rail to jump between sections, and read the Help/limits note at the top. Run `node test.js` for the test suite.
- **Guide/promo:** step-by-step guide (`guide.png`) and promo video (`promo.mp4`) are referenced where they exist in the GitHub package; they are not added locally in this run.
- **Licence / permission rules:** All Rights Reserved © Joel Garland / Xgo (see `LICENSE`). Ask first / open an issue before coding, pull request only, at least 1 approval, and moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Local Events uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: An original demo events board for Sunshine Coast local markets and community events.
