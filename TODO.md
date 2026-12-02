# Slam-N-Jam — Site Quality TODO

Items from the Dec 2026 audit. Add a "Done" line when something ships.

---

## Done ✓ (shipped in PR #1)

- **Favicon** — SVG emoji favicon in `<head>`
- **Open Graph / social preview + meta description** — og:title, og:description, og:image, twitter:card; meta description (em dash removed)
- **robots.txt** — `Disallow: /`
- **Branded 404 page** — catch-all in server.js, returns real 404 status
- **`prefers-reduced-motion`** — Full media query block covering all animations
- **Focus outlines** — `:focus-visible` on all interactive elements
- **Button press states** — `:active { transform: scale(0.96) }` on nav/tabs/rows
- **`transition: all` → specific properties** — `.nb`, `.prd-btn`, `.tc`, `.back`, `.btn`, `.tab`, `.rtab`
- **Tabular numbers** — `font-variant-numeric: tabular-nums` on all score/count elements
- **Emoji in headings** — "⭐ Top Individual Scorers" and "🏆 Standings" emoji removed
- **`text-wrap: balance`** — Added to `.btitle`, `.dn`, `.bkt-title`, `.oh-cd-title`
- **Player drawer: layered shadow** — Multi-layer box-shadow with orange highlight + ease-out expo transition
- **Page tab transitions** — Upgraded to `cubic-bezier(0.16,1,0.3,1)` ease-out
- **Ticker edge fade** — Gradient mask-image on `.ticker-track-wrap`
- **Active row tint** — Orange bg tint on press for `.pr[onclick]`, `.tc`, `.hc`
- **Staggered card fade-in** — `cardIn` animation with nth-child delays on `.tgrid .tc` and `.rgrid .pc`
- **"Tap for Next Fact"** — Title Case
- **En dash in Did You Know** — Replaced all `--` with `–` in fact text

---

## Intentionally Skipped (private league)

- Footer + Privacy/Terms
- Security headers (helmet)
- Analytics

---

## Remaining (optional future work)

- [x] **Aria labels on icon-only buttons** — Added `aria-label="Close"` to H2H, box score, and roster modal close buttons
- [x] **Numbers that roll/count up** — `countUp()` helper + updated `set()` to animate integer values over 500ms with ease-out cubic; respects `prefers-reduced-motion`
- [x] **Score flash on update** — `scoreFlash` keyframe pulses green on value change; respects `prefers-reduced-motion`
- [ ] **sitemap.xml** — Not needed for private league but would complete the SEO setup
