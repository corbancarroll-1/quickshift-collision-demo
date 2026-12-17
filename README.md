# Quickshift Collision & Performance: demo site

Demo website concept for **Quickshift Collision & Performance**, 40211 Industrial Park Cir, Georgetown, TX 78626, (737) 383-1023. Google: 5.0 from 86 reviews. No website, checked 2026-12-17 (Facebook and Instagram @quickshift_collision only).

## Pain points it answers
- Collision customers compare shops and want an estimate fast: **estimate form with photo upload** and insurance question.
- Insurance confusion: 4-step "we handle the claim" section, plus the Texas right to choose your own shop.
- No before/after photos online: a before/after block ready for their Instagram shots.
- Competes with Caliber / Crash Champions: perfect 5.0 and Josh's fast replies front and center.

## Look
Night garage: Michroma + Red Hat Text, near-black, candy red, chrome buttons, a car outline that draws itself on load.

## Photos
Two truck photos from the public Google Maps listing. Before/after collision shots still to add from their Instagram with the owner's OK.

## To confirm (marked * on the site)
- Insurance carriers / DRP programs; what "performance" work they offer.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Central Time. The owner edits one file: `data/hours.json` (holidays and a banner notice go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts (OFL licenses in `assets/fonts/`), headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. The form has a honeypot and client-side checks; it is demo-only and sends nothing. Wire it to a real endpoint and validate on the server before launch.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
