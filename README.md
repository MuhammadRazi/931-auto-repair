# 931 Auto Repair and Towing — Website

Single-page site for 931 Auto Repair and Towing, McMinnville, TN.
Pure HTML/CSS/JS, no images, no dependencies. For GitHub Pages.

## Files
- index.html   — the ENTIRE site (CSS + JS + SVG logo inline). ONE FILE.

## Deploy on GitHub Pages
1. New **Public** repo (e.g. `931-auto-repair`).
2. Upload `index.html` + `README.md` to the repo ROOT.
3. Settings -> Pages -> Deploy from a branch -> `main` / `/ (root)` -> Save.
4. Live at `https://YOUR_USERNAME.github.io/931-auto-repair/`
No images folder needed — the 931 logo is inline SVG.

## Signature feature — THE SHOP LOG
A filterable board of their REAL Facebook job posts. Filter by MAKE
(Toyota / Ram / Subaru / Mercedes / Nissan / Chevrolet / Honda / Ford) or by
SERVICE (Brakes / Suspension / Engine / Drivetrain / Exhaust / Towing /
Maintenance). Live count updates: "Showing X of 9 jobs · Y makes shown".
Each job renders as a repair ticket with the itemised work.
WHY IT MATTERS: their pitch is "all makes and models no matter the year".
This PROVES it with 8 different makes instead of just claiming it.
Data lives in the JOBS array at the bottom of the file — as they post new
jobs on Facebook, add them to that array. The site gets stronger over time.

## Real data used — nothing invented
- 9 jobs, taken verbatim from their Facebook posts
- 4.6 / 33 Google reviews + 4.2 / 10 Facebook votes
- 3 REAL Google review quotes (short, attributed to Google, no fake names)
- "Our mechanic has 20 plus years of experience. We work on all makes and
  models no matter the year." — their own words
- Services from their shop banner: Oil Change, Brakes, A/C Repair, Tune Ups,
  Engine Rebuild, All Engine and Drivetrain Needs (+ Exhaust, Towing from FB)
- Address: 79 Bridge Builders Rd, McMinnville, TN 37110
- Phone: 931-743-5087

## !! HOURS — MUST CONFIRM BEFORE/AT LAUNCH !!
Google only showed "Closed · Opens 8 AM Fri". FULL HOURS WERE NOT AVAILABLE,
so NO hours table was invented. The site says "Opens 8:00 AM" and
"Today's hours — Call to confirm". Get the real hours from the owner and
replace that card. This is the single biggest gap on the site.

## Contact — how they get customers
Only Facebook + word of mouth + a Google listing. No email found.
So the site pushes: CALL / DIRECTIONS / FACEBOOK MESSAGE.
 - Sticky bottom bar on MOBILE: Call | Directions | Message
 - Nav: Directions + Call Now at every screen size
 - Directions link goes to Google Maps for 79 Bridge Builders Rd
NOTE: their Google listing says "Add website" — once this is live, the owner
should add the URL to Google Business Profile. Free, and it's a big SEO win.

## Design
Dark steel + red + diamond-plate texture, taken from their actual shop sign
(diamond plate + red lettering). Antonio + Rubik. Deliberately different from
the mobile-mechanic site: 931 is a REAL SHOP with a lift, engine rebuilds,
exhaust and towing — the site sells that, not "we come to you".

## Layout rule (do not break)
`.wrap` owns horizontal padding via padding-left/padding-right.
Sections use padding-top / padding-bottom ONLY. Never `padding: Xpx 0` on a
container inside .wrap — it resets side padding to 0 and text hugs the edge.

## Editing
Colours: CSS variables at top of <style> (--red #D42A28, --steel #181C21).

---
Built by **BizzBooster** — https://www.facebook.com/profile.php?id=61586213690864
