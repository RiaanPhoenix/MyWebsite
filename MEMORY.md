# MEMORY.md — MyWebsite (Vefliður)

## Project Overview

- **Company name:** Vefliður
- **Purpose:** Web design agency website — sells web redesign, SEO, AI optimization, and maintenance services
- **Language:** Icelandic
- **Repo:** `git@github.com:RiaanPhoenix/MyWebsite.git`
- **Local:** `/home/claw/.openclaw/workspace-worker-two/mywebsite/`
- **Stack:** Single `index.html` — inline CSS + JS, no build step, no dependencies except Google Fonts CDN

---

## Current State (2026-03-28)

- **Status:** Active development, 2 commits on `main`
- **File:** `index.html` — ~1763 lines
- **Git commits:**
  - `Initial commit: premium Icelandic web agency site`
  - `Add conveyor belt logo strip and contact request form`

---

## Design

- **Theme:** Dark — `#09090f` background, `#4F6EF7` accent (electric blue), white/muted text hierarchy
- **Fonts:** Sora (headings) + Inter (body) via Google Fonts CDN
- **Inspiration:** Fireblocks.com quality feel — clean, whitespace-heavy, B2B premium

---

## Sections Built

1. **Nav** — sticky, blur on scroll, hamburger mobile menu (Escape key support); links include "Senda beiðni" → `#form-section`
2. **Hero** — "Við breytum vefsíðu þinni í söluverkfæri." + CSS browser mockup + glow bg
3. **Trust / Credibility** — "Fyrir hvaða fyrirtæki hentar þjónustan?" + conveyor belt logo strip
4. **Services** (`#thjonusta`) — 4 cards: Endurhönnun, SEO, AI bestun, Viðhald
5. **Why It Matters** (`#af-hverju`) — two-column contrast: Gamall vefur vs Nútímalegur vefur
6. **Process** (`#vinnuferli`) — 5 numbered steps
7. **Projects** (`#verkefni`) — placeholder cards "Verkefni væntanlegt"
8. **Final CTA** (`#hafa-samband`) — "Tilbúinn að umbreyta vefsíðunni þinni?" + buttons linking to form
9. **Contact Form** (`#form-section`) — full request form (see below)
10. **Footer** — links, copyright 2026

---

## Contact Form (`#form-section`)

- **Dropdown options:** Endurhönnun vefsíðu, SEO bestun, AI bestun, Viðhald og rekstur, Heildarþjónusta, Frí úttekt á vefsíðu, **Annað**
- **Contact fields:** Nafn, Fyrirtæki, Netfang, Símanúmer, Núverandi vefsíða
- **Description:** Large textarea with highlighted info box emphasizing importance for free tailor-made proposition
- **Validation:** Required field highlighting (red border) on submit attempt
- **Submit state:** Turns green with "Beiðni send!" on success
- **Backend:** Front-end only for now — needs Formspree or similar wired up

---

## Conveyor Belt Logo Strip

- Located in the Trust section, below the trust grid
- Infinite auto-scrolling, pauses on hover, faded edges (CSS mask)
- 8 placeholder pills: "Fyrirtæki A–H" with grey icon block + name
- Animation: `conveyorScroll` keyframe, 28s linear infinite, seamless duplicate set

---

## Technical

- Semantic HTML5 (`header`, `nav`, `main`, `section`, `footer`)
- SEO meta tags: title, description, og:title, og:description, og:type, og:locale, robots
- Intersection Observer fade-in animations
- Smooth scroll
- Mobile-first, responsive (breakpoints at 860px, 680px, 600px)
- Zero images, zero JS libraries

---

## Placeholders / TODO

- [ ] Replace placeholder email/phone with real contact info
- [ ] Add real case studies to the Verkefni section
- [ ] Replace "Fyrirtæki A–H" conveyor placeholders with real client logos
- [ ] Hook up contact form to Formspree (or similar)
- [ ] Add real company details (address, registration, etc.) to footer
- [ ] Consider adding a blog/insights section later
- [ ] Add Google Analytics or similar tracking
- [ ] Custom domain setup

---

## Known Issues

- None logged yet

---

*Last updated: 2026-03-28*
