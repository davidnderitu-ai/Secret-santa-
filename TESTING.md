# Testing report

Honest summary: the application logic, the privacy boundaries and the phone-sized interface were tested and pass. **The deployed site on Netlify's production servers, and real phones, were not tested**, because those need your Netlify account and your devices. Do the short checklist in README step 8 after you deploy.

## What was run

| Layer | How | Result |
|---|---|---|
| Server logic and privacy (44 checks) | `npm test`: calls the real function code with an in-memory stand-in for Blobs that behaves like the real one for conditional writes | 44 passed |
| Real Netlify function runtime (15 steps) | `test/smoke.mjs` over HTTP against the functions running under the Netlify CLI (`netlify functions:serve`), including the real `@netlify/blobs` client | 15 passed |
| Interface on a phone-sized screen (37 checks) | Headless Chromium, 390 x 844, touch enabled, driving the real page against the real function code (`test/dev-server.mjs`, in-memory storage) | 37 passed |

## What the checks cover

**Registration:** several participants; duplicate names (case, spacing, accents); missing name; missing list; comma-separated and individual entries; markup in input; editing before closing; refusal to register or edit after closing; automatic close after a deadline; participant cap; rate limiting; 8 simultaneous registrations with different names (all succeed); 6 simultaneous registrations of the same name (exactly one succeeds, also confirmed on the Netlify runtime).

**Draw:** every person gives once and receives once; nobody gets themselves; one-way and two-way restrictions respected; impossible restrictions rejected with a plain explanation of who is the problem (nothing saved); draw refused while registration is open and with fewer than 3 people; draw needs explicit confirmation; locked after success; repeated and simultaneous draw attempts refused (exactly one wins); registration, restriction and removal changes refused after the draw; a draw that fails halfway leaves nothing behind; controlled reset requires password plus `RESET`, wipes results, bumps the draw number shown to participants, and allows exactly one new draw.

**Algorithm:** 10,000 random draws of 6 people with restrictions, all valid under a separately written validator; uniformity (9 possible draws of 4 people each came up about equally often over 18,000 draws); 300 random restriction sets for 9 people produced valid draws or a stated impossibility; 400 random cases for 5 people agreed exactly with brute force on whether a draw exists and on how many exist; the validator rejects self-assignment, forbidden pairs, duplicate recipients, missing givers and strangers.

**Privacy:** each credential opens only its owner's result; random, malformed, truncated and altered credentials are refused; extra fields such as another person's name or ID are ignored; each stored result can be opened by exactly one of the six credentials; no stored value (settings, participants, results) contains a readable pairing or a plain credential; the dashboard data contains no pairing and an unknown action such as `export` or `pairs` is refused; anonymous and forged admin requests are refused on every action; wrong admin password and rate limiting; cross-site POSTs blocked; admin cookie flags (HttpOnly, Secure, SameSite=Strict); GET requests to admin, draw and reveal expose nothing; missing server secrets produce a setup message and never leak the password; nothing is written to browser storage.

**Interface (phone size):** welcome, join, confirmation, code entry, waiting, organiser login, dashboard, confirmation sheet and reveal pages all render with no sideways scrolling and no stray `null`/`undefined` text; chip entry; inline errors for duplicate and missing fields; private link survives a refresh; wrong code gives a friendly message; envelope follows the finger while dragging, can be dragged back down and released to close again, and opens by drag, by tap, and by keyboard; the recipient's name is not in the page until the envelope is opened; the reveal shows the recipient, the exact heading "Things they would rather NOT receive.", deadline, budget and instructions; reduced-motion mode still works without confetti; no console errors and no Content-Security-Policy violations (the test server sends the same policy as `netlify.toml`).

## Problems found and fixed during testing

1. Tapping **Join** right after typing a pending item could miss the tap because the list re-laid itself out on blur. Fixed: pending text is now added when you submit.
2. Several screens printed the word "null" where an optional element was missing (dashboard, reveal, home). Fixed and covered by a check on every screen.
3. The reveal page kept the old "your envelope is here" heading after opening, and the letter's text was hidden behind the envelope front. Both fixed.
4. The page heading showed a gold keyboard-focus ring on load. Fixed.
5. The wording of the "impossible draw" explanation was clumsy. Simplified.

## Not tested, and remaining limitations

- **Netlify production:** deployment from GitHub, production Blobs, environment variables in the Netlify UI, security headers from `netlify.toml`, and behaviour of the live site under real concurrency. The Netlify CLI's local runtime was used instead. The full `netlify dev` command could not start in the test environment (it could not set up its edge-function component), so the functions were run with `netlify functions:serve` and the page was served by a small test server.
- **Real devices and other browsers:** only Chromium with a phone-sized, touch-enabled viewport was used. Safari on iPhone, Firefox, small Android phones and real finger feel were not tested. The envelope uses standard pointer events and CSS 3D transforms, which iPhone Safari supports, but please check it on a real phone.
- **Clipboard buttons** ("Copy private link") depend on the browser allowing clipboard access; if a browser refuses, the page tells the person to select the code instead. This fallback message was not exercised.
- **Load:** not tested beyond a handful of simultaneous requests, which is far above what 12 friends will produce.
- **Privacy limit:** the organiser owns the Netlify account and could, by changing the server code, capture credentials or pairings. See "Privacy" in the README. This is a limit of the hosting setup, not something a test can remove.
