# Content still needed

Everything below is either a `[bracketed placeholder]` in `index.html` /
`dsa-robotics-coding-singapore.html`, or missing entirely. Search the HTML
files for the exact text in quotes to find where to edit.

## Urgent — affects every "book a class" button
- [ ] **Confirm the WhatsApp number.** Every booking button currently uses
  `6588633005` (the phone number already listed elsewhere on the site,
  +65 8863 3005, in wa.me format). If that number is not on WhatsApp, replace
  every occurrence of `6588633005` in both HTML files with the correct one
  (country code, no spaces, no `+`).

## Business details not published anywhere yet
- [ ] Term dates and class times
- [ ] Price per term / per class
- [ ] Equipment/kit policy — do parents need to buy anything? (FAQ: "Do we need to buy a kit?")
- [ ] Exact class address in Bishan (currently just says "Bishan, Singapore" — WhatsApp for the address)
- [ ] Instagram and YouTube links (only TikTok is live right now)

## Course copy to confirm
- [ ] **Confirm the Lower Primary / Upper Primary age split.** The site now
  says Lower Primary is ages 5–8 and Upper Primary is ages 9–12 — that even
  split wasn't explicitly given, so double-check it matches how you actually
  group students (e.g. if it should follow P1–P3 / P4–P6 instead).

## People
- [ ] Keyzeon Chan Kei Jeun's co-founder bio (`"[One or two lines on this founder's background...]"` in `index.html`)

## Awards
- [ ] **The written Awards list is now out of date.** It only says "4th place"
  x2 for IDE SumoBot / Nullspace 2026, but the gallery photos show an IDE
  Sumobot Secondary **Champion** trophy, an IDE Maker Secondary Engineering
  Award, COSPACE Robot Challenge gold medals, a RoboCup Singapore Best
  Achievement Award, a RoboCup Asia-Pacific Tianjin award, and a Best Team
  Description Paper award — and the trophy labels read **"2025 Singapore,"**
  not 2026. Give the exact student name(s), competition, and placement for
  each and I'll update the written Awards section to match.

## Testimonials
- [ ] All 3 testimonial cards on the homepage are placeholders. Replace with
  real parent quotes (name + what changed for their kid) as you collect them.
  Don't publish invented quotes.

## Photos
- [x] `founders.jpg` and `gallery-1.jpg` through `gallery-6.jpg` are in and
  wired up (resized/compressed for web).
- [ ] `hero.jpg` still needed — none of the photos supplied so far show kids
  actively building/coding, which is what that spot is for. See `images/README.md`.
- [ ] `dsa-og.jpg` for the DSA guide's social preview — still needed.
- [ ] **Confirm who's in `founders.jpg`.** Its alt text currently just says
  "icodewithyou instructors with students" — if the two in icodewithyou polos
  are Keyvon and/or Keyzeon, say so and I'll update the alt text and caption.
- [x] Gallery video — `images/class-video.mp4` is in and playing via a native `<video>` player.
- [ ] Get parent consent in writing before publishing any photo of a real child
  (the two girls and the boy in `founders.jpg` — confirm this is covered).

## DSA guide page (`dsa-robotics-coding-singapore.html`)
- [ ] Every DSA date/fact on this page is written as "for the 2026 exercise" —
  update it each year when MOE publishes new dates at moe.gov.sg/secondary/dsa.
  Don't let this page go stale; a visibly current DSA page is the whole point.
- [ ] Once real, replace `dsa-og.jpg` in the `images/` folder (see above).

## Housekeeping
- [ ] This project also contains an older Next.js implementation of the same
  site (`app/`, `components/`, `content/`, `lib/`, `package.json`, etc.). It
  was left in place rather than deleted. If you're fully switching to the
  plain HTML version in `index.html`, you can delete those — just say so and
  they'll be removed; nothing in the new site depends on them.
