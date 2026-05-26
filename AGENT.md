# Hameed Olamide Bello — Portfolio Website

## Project Overview

**GitHub:** https://github.com/midobanks/Draft-portfolio

This is the personal portfolio website for **Hameed Olamide Bello**, a Product Manager and UX/UI Designer based in Germany. The site is a single-file HTML portfolio (`hameed-bello-portfolio.html`) designed to attract clients, recruiters, and early-stage startups. It showcases Hameed's case studies, services, process, and professional background.

**Live reference:** https://hameedbello.webflow.io/  
**LinkedIn:** https://www.linkedin.com/in/bholamide/  
**Booking link:** https://calendly.com/midobanks/30min  
**CV:** https://drive.google.com/file/d/1nJXk9WE9j_W-d_xxYiXaAJzE_zGIE2DK/view

---

## Owner Profile

| Field | Value |
|---|---|
| Full name | Hameed Olamide Bello |
| Role | Product Manager & UX/UI Designer |
| Location | Germany 🇩🇪 |
| Experience | 3+ years |
| Focus | Early-stage startups, AI solutions, process optimization |
| Tagline | *"Whichever challenge your product faces, I can drive it to success."* |
| Email contact | Via Calendly booking |
| Medium | https://medium.com/@bholamide |

### Companies worked with
- Conxai Technologies GmbH (82% front-end adoption rate achieved)
- Crust Africa
- Acowale
- Dev & Design HQ
- Amazon GmbH (60% error reduction on shopfloor)

### Key skills
Product Strategy, UX Research, Figma, Webflow, Miro, Agile/Scrum, Kanban, A/B Testing, Roadmapping, AI Solutions, Data Analysis, Stakeholder Management, No-Code Development

---

## Project Structure

```
index.html                    # Main single-file portfolio (HTML + CSS + JS)
assets/
  favicon.svg                 # Brand SVG favicon (orange H. mark)
  og-image.svg                # OpenGraph social preview (1200×630)
vercel.json                   # Vercel static deployment config
AGENT.md                      # This file — persistent agent context
```

The entire site lives in one HTML file. All CSS is in a `<style>` block in `<head>`. All JavaScript is in a `<script>` block before `</body>`. There are no external dependencies except Google Fonts.

---

## Design System

### Brand Colors
| Token | Value | Usage |
|---|---|---|
| `--orange` | `#FE7505` | Primary brand accent, CTAs, highlights |
| `--orange-light` | `#FF9A45` | Lighter accent on dark backgrounds |
| `--orange-dim` | `rgba(254,117,5,0.10)` | Soft tinted backgrounds |
| `--orange-border` | `rgba(254,117,5,0.25)` | Tinted borders, card outlines |
| `--ink` | `#0E0D0B` | Primary text, dark backgrounds |
| `--ink-2` | `#2A2825` | Secondary dark surfaces |
| `--muted` | `#6B6762` | Body text, labels, captions |
| `--faint` | `#F5F3EF` | Page background (light sections) |
| `--faint-2` | `#EDEBE6` | Secondary light surfaces |
| `--white` | `#FFFFFF` | Card backgrounds, contrast elements |

### Typography
| Font | Weight | Usage |
|---|---|---|
| **Syne** | 700, 800 | All headings, display text, numbers |
| **DM Sans** | 300, 400, 500 | Body copy, UI labels, navigation |

Letter-spacing on headings: `-0.04em`. Line-height for body: `1.65–1.8`.

### Spacing & Shape
- Border radius (cards): `16px` (`--radius`)
- Border radius (small elements): `8px` (`--radius-sm`)
- Section padding: `clamp(4rem, 8vw, 7rem)` vertical, `clamp(1.5rem, 5vw, 5rem)` horizontal
- Max content width: `1160px`

### Motion
- Default transition: `0.3s cubic-bezier(0.4, 0, 0.2, 1)`
- Hero elements: `fadeUp` keyframe animation with staggered delays
- Floating cards: `float` keyframe (4–5s, infinite, ease-in-out)
- Scroll reveal: `.reveal` + `.visible` classes via `IntersectionObserver`
- Ticker: 28s linear infinite scroll

---

## Page Sections

### 1. Navigation (`<nav id="navbar">`)
- Fixed, with blur backdrop
- Adds `.scrolled` class (shadow) after 20px scroll
- Links: About, Services, Work, Process, Book a Call (CTA pill)
- Mobile: hamburger menu toggles a slide-down panel with smooth animation, keyboard Escape support, and closes on link click. Fully implemented.

### 2. Hero (`<section id="hero">`)
- Two-column grid: text left, floating card stack right
- Availability badge with pulse animation
- Headline: "Your product needs a PM who delivers."
- Stats: 3+ years, 10+ products shipped, 82% adoption rate
- CTAs: "See My Work" and "Book a Call"
- Floating cards: main identity card, stat card (60% error reduction), achievement card, location card

### 3. Ticker (`.ticker-wrap`)
- Full-width orange strip
- Scrolling keywords: Product Strategy, UX Research, AI Solutions, Agile Delivery, etc.
- Pauses on hover

### 4. About (`<section id="about">`)
- Two-column: image placeholder left, text right
- Bio: PM with 3+ years UX design experience
- Skill pills (hover reveals orange tint)
- Companies worked with (tag list)
- Orange badge overlay on image frame (3+ years)
- **To do:** Replace `.about-img-placeholder` with Hameed's actual photo when available

### 5. Services (`<section id="services">`)
- 2×2 grid of service cards
- Hover: orange gradient overlay, card lifts
- Four services: Product Development, UX/UI Design, Stakeholder Management, Data-Driven PM
- Each card has a large muted number, icon, title, description, and bullet items

### 6. Work (`<section id="work">`)
- Dark section (`--ink` background)
- 3-column grid with one featured (spanning 2 columns)
- Six case studies:
  1. **NIS AI Document Processing** → `https://hameedbello.webflow.io/nis`
  2. **Amazon GmbH Shopfloor UX Audit** → Medium article
  3. **VR Bank Mobile App** → `https://midobanks-projects.webflow.io/vr-bank`
  4. **N26 Vault Feature** → `https://midobanksproject.webflow.io/n26-vault`
  5. **RentEasy PRD** → Medium article
  6. **KinderVest App** → Medium article
- Each card: emoji icon, category tag, title, description, metric badge
- Arrow rotates to 45° on hover

### 7. Process (`<section id="process">`)
- 4-step horizontal flow with connecting line
- Steps: Discover → Define → Design & Build → Measure & Scale
- Numbered circles animate to filled orange on hover

### 8. Testimonial (`<section id="testimonial">`)
- Single quote from Gavin Pringle, CEO of JAKAPA
- Quote: "Our new website increased our users' confidence in our new product and led to high conversions."

### 9. CTA (`<section id="cta">`)
- Orange background with decorative circles
- Three action buttons: Book a Call, Connect on LinkedIn, View CV

### 10. Footer (`<footer>`)
- Dark background
- Logo, copyright, links to Medium, LinkedIn, Calendly

---

## JavaScript Behaviours

| Feature | Implementation |
|---|---|
| Custom cursor | `mousemove` listener moves `.cursor` and `.cursor-ring`; hover states enlarge ring |
| Navbar scroll state | `scroll` listener toggles `.scrolled` class |
| Scroll reveal | `IntersectionObserver` on `.reveal` elements, adds `.visible` |
| Smooth scroll | `click` listener on `a[href^="#"]` anchors |

---

## Known TODOs / Extension Points

1. **Photo** — Replace `<span class="about-img-placeholder">HB</span>` in the `.about-img` div with `<img src="assets/hameed-photo.jpg" alt="Hameed Olamide Bello" />` once a photo is available.
2. **Contact form** — A contact section (`<section id="contact">`) can be added between the testimonial and CTA. Suggested fields: Name, Email, Message, and a budget/project-type selector.
3. **Blog section** — Pull in Medium posts via RSS or the Medium API and render them as cards linking to `https://medium.com/@bholamide`.
4. **Carré Mobility case study** — Add `https://midobanksproject.webflow.io/carremobility` as a work card.
5. **Piggyvest case study** — Add the Customer Journey Map Google Slides link as a work card if desired.
6. **Dark mode** — The site is light-first. A dark mode toggle could be added by toggling a `[data-theme="dark"]` attribute on `<html>` and overriding CSS variables.
7. **OG image** — Replace `assets/og-image.svg` with a real 1200×630 PNG screenshot of the hero section for optimal social previews.
8. **Structured data** — Expand JSON-LD with `alumniOf`, `worksFor`, and `award` fields if desired.

## Completed (v1.0)

- ✅ Mobile hamburger navigation fully functional (slide-down panel, keyboard Escape, aria states)
- ✅ Google Tag Manager (`GTM-WHN9FGF`) — script in `<head>`, nosnippet after `<body>`, `data-gtm-event` attributes on all CTAs and work cards
- ✅ Favicon — `/assets/favicon.svg` with orange "H." logo mark
- ✅ OpenGraph meta tags (title, description, image, url, locale)
- ✅ Twitter Card meta tags (summary_large_image)
- ✅ Canonical URL
- ✅ JSON-LD structured data (Person schema)
- ✅ `vercel.json` deployment config
- ✅ `:focus-visible` keyboard focus styles added
- ✅ Decorative SVGs/emojis marked with `aria-hidden="true"`
- ✅ Landmark roles and labels on nav, footer, sections

---

## Agent Instructions

When modifying this project, follow these rules:

- **Never change the brand color** `#FE7505` unless explicitly requested.
- **Never change the fonts** (Syne for headings, DM Sans for body) unless explicitly requested.
- **Preserve all external links** exactly — they point to Hameed's live case studies, CV, Calendly, and LinkedIn.
- **Maintain the single-file structure** — keep all CSS in `<style>` and all JS in `<script>` unless the user asks to split into separate files.
- **Keep animations performant** — use `transform` and `opacity` only; avoid `top/left` animations that trigger layout reflow.
- **Respect the section order:** Hero → Ticker → About → Services → Work → Process → Testimonial → CTA → Footer.
- When adding new work cards, match the existing card pattern: `.work-card` with `.work-card-thumb`, `.work-card-body`, `.work-tag`, `<h3>`, `<p>`, `.work-card-metric`, and `.work-card-arrow`.
- When adding new service cards, follow the `.service-card` pattern with numbered `.service-num`, `.service-icon`, `<h3>`, `<p>`, and `.service-items` list.
- Stats mentioned in the hero and about sections are real metrics — do not alter them without Hameed's instruction.

---

## Deployment Notes

- This is a **static HTML file** — no build step required.
- **Vercel** is the configured deployment target. `vercel.json` at root enables clean URLs and trailing-slash removal.
- Rename to `index.html` before deploying for automatic root routing (already done).
- Google Fonts are loaded from `fonts.googleapis.com` — ensure the deployment environment allows external font loading (no strict CSP blocking it).
