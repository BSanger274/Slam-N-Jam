# Slam-N-Jam — Site Quality TODO

Items from the Dec 2026 audit. Add a "Done" line when something ships.

---

## Missing (not done at all)

- [ ] **Open Graph / social preview** — No `<meta property="og:title">`, `og:description`, `og:image>`, or `twitter:card` tags. A texted link shows nothing. Add these to `<head>`.
- [ ] **Favicon / app icon** — No favicon link in `<head>` and no favicon file in `/public`. Tabs show a blank icon.
- [ ] **Meta description** — No `<meta name="description">`. Needed for SEO and social previews.
- [ ] **robots.txt + sitemap.xml** — Neither file exists. No way to tell crawlers to stay out (or in).
- [ ] **Branded 404 page** — Unknown paths (e.g. `/anything`) serve the Express static-file middleware, then fall through to nothing. Add a catch-all in `server.js` that returns a 404 status with a styled "not found" page.
- [ ] **Footer** — No footer at all. Add at minimum: © Slam-N-Jam, year, and links to Privacy and Terms (even if those pages are minimal for a private league).
- [ ] **Privacy Policy + Terms pages** — None exist. Even a private league should have these for the footer links.
- [ ] **HSTS / security headers** — `server.js` sets no security headers beyond CORS. Add `helmet` (or manual headers) for `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, and `Content-Security-Policy`.
- [ ] **Tabular numbers on scores/countdowns** — `font-variant-numeric: tabular-nums` is not set on the Bebas Neue score and countdown digits. They jitter as single digits change width.
- [ ] **`prefers-reduced-motion` support** — The spinning basketball, live-pulse dot, logo-bounce animations, fadeIn page transitions and countdown all run with no reduced-motion fallback. Add `@media (prefers-reduced-motion: reduce)` rules.
- [ ] **Button press state** — No `:active { transform: scale(0.96) }` on nav buttons, team cards, or player rows. Everything should press in slightly when tapped.
- [ ] **`transition: all` on many elements** — `.nb`, `.prd-btn`, `.tc`, `.back`, `.btn`, `.tab`, `.rtab` all use `transition: all`. Change to specific properties only (color, border-color, background, transform).
- [ ] **Analytics** — No analytics script detected. Add Plausible or similar.
- [ ] **`text-wrap: balance`** — Not set on any heading. Add to `.btitle`, `.dn`, `.bkt-title`, offseason hero headings.

---

## Partly Done (needs improvement)

- [ ] **Emoji in headings** — "⭐ Top Individual Scorers" and "🏆 Standings" use emoji as decoration. Remove or replace with SVG.
- [ ] **Focus outlines** — No visible `:focus-visible` ring on nav buttons, tabs, player rows with `onclick`, or search input. Tab-navigating the page shows no focus indicator.
- [ ] **Aria labels on icon-only buttons** — Several icon buttons lack `aria-label`. Screen readers read "button" with no context.
- [ ] **"Tap for next fact"** — Label wraps across 4 lines on mobile. Write it as one phrase: "Tap for Next Fact".
- [ ] **Bottom ticker edge fade** — The Final Four scroll row has no edge fade to show more content is available.
- [ ] **Em dash in "Did You Know" fact** — Fact text uses " — " em dash. Use " – " (en dash) or rephrase.

---

## Already Fine ✓

- Dark-only design — consistent, intentional, on-brand
- Responsive at 900px and 600px — layout stacks correctly
- No horizontal scroll on mobile (375px)
- No purple-to-blue gradients, gradient text, testimonials, buzzwords, bento grids, or cursor glows
- Live dot only animates during live games
- Player drawer slides up from bottom on mobile
- No secrets in browser code
- Score data is real (ESPN API + manual entry)
- Countdown always visible and current
- No vague button labels

---

## Priority Order

1. Favicon
2. OG / social preview + meta description
3. `prefers-reduced-motion`
4. Focus outlines (accessibility)
5. Tabular numbers
6. Button press states (`:active` scale)
7. `transition: all` → specific properties
8. Emoji in headings
9. 404 page
10. robots.txt
11. Security headers (helmet)
12. Analytics
13. Footer + Privacy/Terms (minimal)
