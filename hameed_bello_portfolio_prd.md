# Product Requirements Document (PRD)

# Hameed Olamide Bello Portfolio Website

**Product:** Personal Portfolio Website  
**Owner:** Hameed Olamide Bello  
**Document Type:** Product Requirements Document  
**Version:** 1.0  
**Prepared for:** Portfolio website development, refinement, and launch  
**Primary artifact:** `hameed-bello-portfolio.html`  

---

## 1. Executive Summary

Hameed Olamide Bello’s portfolio website is a single-page personal portfolio designed to position him as a Product Manager and UX/UI Designer who can help startups, recruiters, and business stakeholders solve complex product challenges. The website communicates his experience, services, selected work, product process, credibility, and booking pathways through a polished, responsive, brand-consistent landing page.

The current product exists as a single-file HTML website with embedded CSS and JavaScript. The MVP already includes core sections such as Hero, Ticker, About, Services, Work, Process, Testimonial, CTA, and Footer. This PRD defines the product vision, target users, functional requirements, non-functional requirements, success metrics, scope, release plan, and future enhancement opportunities.

---

## 2. Product Vision

To create a high-converting personal portfolio website that clearly presents Hameed Bello as a credible, strategic, and execution-focused Product Manager and UX Designer, while making it easy for recruiters, founders, clients, and collaborators to review his work and book a call.

---

## 3. Business Goals

The portfolio website should support the following business and career objectives:

1. Increase inbound opportunities from recruiters, founders, and early-stage startup teams.
2. Showcase Hameed’s product management, UX/UI design, AI solution, and process optimization capabilities.
3. Build trust through case studies, measurable impact, testimonials, and recognizable company experience.
4. Drive users toward high-value actions such as booking a call, viewing case studies, connecting on LinkedIn, or reviewing the CV.
5. Establish a strong personal brand that differentiates Hameed as both a product thinker and hands-on UX practitioner.

---

## 4. Target Users

### 4.1 Primary Users

**Recruiters and Hiring Managers**  
They want to quickly understand Hameed’s experience, role fit, skills, selected work, and measurable impact.

**Startup Founders and Product Leaders**  
They want to assess whether Hameed can help them define, design, validate, and ship products.

**Potential Clients**  
They want to understand available services, previous work, design/product capability, and how to start a conversation.

### 4.2 Secondary Users

**Professional Peers and Collaborators**  
They want to learn more about Hameed’s work, connect on LinkedIn, or explore his Medium case studies.

**Academic or MBA Network Contacts**  
They may use the website to understand Hameed’s professional direction, projects, and expertise.

---

## 5. User Problems

1. Recruiters often need to assess a candidate’s relevance within seconds.
2. Potential clients may not know which services Hameed offers or whether he has relevant experience.
3. Case studies can be scattered across Webflow, Medium, and external links, making discovery harder.
4. Visitors may abandon the page if booking, CV, or contact actions are unclear.
5. A mobile user may have difficulty navigating the site if the hamburger menu is not fully functional.

---

## 6. Value Proposition

The website should communicate:

> “Hameed Bello helps teams turn complex product challenges into scalable, user-centered solutions through product strategy, UX design, AI-enabled thinking, and data-driven execution.”

---

## 7. Product Scope

### 7.1 In Scope for MVP

The MVP includes:

- Single-page portfolio website.
- Hero section with positioning, metrics, and primary CTAs.
- Ticker section highlighting key capabilities.
- About section with bio, skills, companies, and profile image placeholder.
- Services section with four service offerings.
- Work section with six selected case studies.
- Process section with four product delivery steps.
- Testimonial section.
- CTA section with booking, LinkedIn, and CV links.
- Footer with key external links.
- Responsive layout for desktop, tablet, and mobile.
- Scroll reveal animations.
- Smooth scrolling navigation.
- Custom cursor on desktop.
- Static deployment readiness.

### 7.2 Out of Scope for MVP

The MVP does not include:

- Backend CMS.
- User authentication.
- Dynamic blog API integration.
- Payment functionality.
- Multi-page routing.
- Admin dashboard.
- Advanced analytics dashboard.
- Automated case study imports.

---

## 8. Current Product State

The current implementation is a static single-file HTML project. CSS is embedded in the `<style>` block, JavaScript is embedded before the closing `</body>` tag, and the only external dependency is Google Fonts.

The website uses a defined brand system built around orange `#FE7505`, Syne for headings, and DM Sans for body content. The section order is fixed as:

Hero → Ticker → About → Services → Work → Process → Testimonial → CTA → Footer

The current site already contains strong visual polish, animated cards, measurable stats, work cards, service cards, CTAs, and responsive breakpoints. However, important enhancements remain, especially mobile navigation behavior, replacing the placeholder profile image, analytics, favicon, OpenGraph image, and optional contact/blog features.

---

## 9. Product Goals and Success Metrics

### 9.1 Acquisition Goals

| Goal | Metric | Target |
|---|---:|---:|
| Increase recruiter/client engagement | CTA click-through rate | 8–12% of visitors |
| Improve booking intent | Calendly clicks | 5–8% of visitors |
| Improve case study discovery | Work card clicks | 15–25% of visitors |
| Improve professional networking | LinkedIn clicks | 5–10% of visitors |

### 9.2 Engagement Goals

| Goal | Metric | Target |
|---|---:|---:|
| Keep visitors engaged | Average time on page | 90+ seconds |
| Encourage portfolio review | Scroll depth | 70%+ average scroll depth |
| Reduce early drop-off | Bounce rate | Below 55% |

### 9.3 Technical Goals

| Goal | Metric | Target |
|---|---:|---:|
| Fast page load | Largest Contentful Paint | < 2.5 seconds |
| Good responsiveness | Mobile usability issues | 0 critical issues |
| Accessibility baseline | Lighthouse accessibility score | 90+ |
| SEO baseline | Lighthouse SEO score | 90+ |
| Performance baseline | Lighthouse performance score | 85+ |

---

## 10. User Personas

### Persona 1: Recruiter Rachel

**Role:** Tech recruiter or hiring manager  
**Goal:** Quickly determine whether Hameed fits Product Manager, Product Owner, or UX/Product Designer roles.  
**Needs:** Clear positioning, measurable impact, work samples, CV access, LinkedIn link.  
**Success Moment:** Rachel clicks “View CV” or “Connect on LinkedIn.”

### Persona 2: Founder Felix

**Role:** Early-stage startup founder  
**Goal:** Find a product-minded designer or PM who can help validate, design, and ship an MVP.  
**Needs:** Service clarity, process confidence, proof of past work, easy booking.  
**Success Moment:** Felix clicks “Book a Call.”

### Persona 3: Product Lead Priya

**Role:** Product leader or hiring manager  
**Goal:** Assess Hameed’s ability to manage stakeholders, define strategy, and drive product outcomes.  
**Needs:** Case studies, measurable results, process, tools, collaboration signals.  
**Success Moment:** Priya reviews selected work and opens LinkedIn or Calendly.

---

## 11. User Journey

### Journey A: Recruiter Evaluation

1. User lands on the Hero section.
2. User reads positioning and key metrics.
3. User scrolls to About and Services.
4. User reviews Work cards for proof of impact.
5. User clicks CV or LinkedIn.

### Journey B: Client/Founder Conversion

1. User lands on Hero.
2. User clicks or scrolls to Services.
3. User reviews service cards.
4. User checks Process and Testimonial.
5. User clicks “Book a Call.”

### Journey C: Case Study Exploration

1. User lands on page.
2. User clicks “See My Work.”
3. User reviews selected case studies.
4. User opens a case study on Webflow or Medium.
5. User returns and books a call or connects on LinkedIn.

---

## 12. Information Architecture

### Navigation

- About
- Services
- Work
- Process
- Book a Call

### Page Sections

1. **Hero** — Positioning, availability, metrics, primary CTAs.
2. **Ticker** — Capability keywords.
3. **About** — Bio, profile visual, skills, company experience.
4. **Services** — Four service offerings.
5. **Work** — Six selected case studies.
6. **Process** — Four-step delivery method.
7. **Testimonial** — Social proof.
8. **CTA** — Final conversion block.
9. **Footer** — Brand, copyright, Medium, LinkedIn, Calendly.

---

## 13. Functional Requirements

### FR1: Navigation

**Requirement:** The website shall provide a fixed navigation bar that allows users to jump to key page sections.

**Acceptance Criteria:**

- Navigation remains visible at the top of the page.
- Navigation includes About, Services, Work, Process, and Book a Call.
- Navigation adds a scrolled visual state after the user scrolls down.
- Anchor links scroll smoothly to the correct section.
- On mobile, the hamburger menu must open and close a mobile navigation drawer or dropdown.
- Mobile menu links must close the menu after selection.

**Priority:** High

---

### FR2: Hero Section

**Requirement:** The Hero section shall clearly communicate Hameed’s positioning and drive users to view work or book a call.

**Acceptance Criteria:**

- Hero includes availability badge.
- Hero headline communicates product management delivery value.
- Hero subtext introduces Hameed as a Product Manager and UX Designer based in Germany.
- Hero includes “See My Work” and “Book a Call” CTAs.
- Hero includes metrics: 3+ years, 10+ products shipped, and 82% adoption rate.
- Floating cards are visually balanced on desktop and do not break on mobile.

**Priority:** High

---

### FR3: Ticker Section

**Requirement:** The website shall include a horizontal ticker displaying core capability keywords.

**Acceptance Criteria:**

- Ticker displays repeated keywords such as Product Strategy, UX Research, AI Solutions, Agile Delivery, Data-Driven PM, Stakeholder Management, Roadmapping, Figma & Webflow, and Process Optimization.
- Ticker animation is smooth.
- Ticker pauses on hover.
- Ticker does not cause horizontal overflow.

**Priority:** Medium

---

### FR4: About Section

**Requirement:** The About section shall communicate Hameed’s professional background, skills, and company experience.

**Acceptance Criteria:**

- Section includes Hameed’s bio.
- Section includes a visual profile area.
- Placeholder “HB” should be replaceable with an actual image.
- Skills are displayed as pill-style labels.
- Company experience is displayed using tags.
- The 3+ years badge is visible and responsive.

**Priority:** High

---

### FR5: Services Section

**Requirement:** The Services section shall present Hameed’s core service offerings.

**Acceptance Criteria:**

- Four service cards are displayed:
  1. Product Development
  2. UX/UI Design Expertise
  3. Stakeholder Management
  4. Data-Driven Decision Making
- Each card includes a number, icon, title, description, and supporting bullet points.
- Cards respond to hover with visual elevation and brand accent styling.
- Layout changes from 2×2 grid on desktop to 1-column on mobile.

**Priority:** High

---

### FR6: Work Section

**Requirement:** The Work section shall showcase selected projects and case studies.

**Acceptance Criteria:**

- Work section includes six cards.
- Cards include category tag, title, description, metric badge, visual initials/emoji, and arrow.
- Cards link to the correct external case study destinations.
- One card may be featured on desktop by spanning two columns.
- Cards remain readable on mobile.
- External links must be preserved exactly unless explicitly updated by Hameed.

**Priority:** High

---

### FR7: Process Section

**Requirement:** The Process section shall communicate Hameed’s product delivery approach.

**Acceptance Criteria:**

- Section includes four steps:
  1. Discover
  2. Define
  3. Design & Build
  4. Measure & Scale
- Desktop layout uses a horizontal flow with connector line.
- Mobile layout stacks or adapts cleanly.
- Hover state fills numbered circles with the orange brand color.

**Priority:** Medium

---

### FR8: Testimonial Section

**Requirement:** The website shall include social proof from a credible testimonial.

**Acceptance Criteria:**

- Testimonial quote is clearly visible.
- Author name and role are displayed.
- Styling aligns with the brand system.

**Priority:** Medium

---

### FR9: CTA Section

**Requirement:** The CTA section shall provide final conversion actions.

**Acceptance Criteria:**

- Section includes a compelling conversion headline.
- Section includes Book a Call, LinkedIn, and CV actions.
- CTA uses orange background and high-contrast buttons.
- All links open correctly.

**Priority:** High

---

### FR10: Footer

**Requirement:** The footer shall provide brand reinforcement and secondary links.

**Acceptance Criteria:**

- Footer includes H.Bello logo mark.
- Footer includes copyright.
- Footer includes links to Medium, LinkedIn, and Calendly.
- Footer is responsive.

**Priority:** Medium

---

### FR11: Mobile Navigation Enhancement

**Requirement:** The hamburger menu shall become fully functional on mobile devices.

**Acceptance Criteria:**

- Hamburger button toggles a visible mobile menu.
- Mobile menu includes the same navigation items as desktop.
- Menu supports open and close states.
- Menu closes when a navigation item is clicked.
- Menu is keyboard accessible.
- Menu has appropriate `aria-expanded` state.

**Priority:** High

---

### FR12: Contact Form Enhancement

**Requirement:** The website may include an optional contact form to support users who prefer direct written inquiries over Calendly.

**Acceptance Criteria:**

- Contact section can be placed between Testimonial and CTA.
- Form includes Name, Email, Message, and optional Project Type/Budget selector.
- Form includes validation for required fields.
- Form has a clear submit state.
- Form submission method is defined before implementation, such as Netlify Forms, Formspree, or custom backend.

**Priority:** Medium

---

### FR13: Analytics Integration

**Requirement:** The website shall support analytics tracking for conversion and engagement measurement.

**Acceptance Criteria:**

- Google Tag Manager snippet is added before `</head>`.
- GTM noscript snippet is added after `<body>`.
- CTA clicks are trackable.
- Work card clicks are trackable.
- LinkedIn, CV, Medium, and Calendly outbound clicks are trackable.
- Analytics implementation does not block page rendering.

**Priority:** High

---

### FR14: SEO and Social Sharing

**Requirement:** The website shall include baseline SEO and social sharing metadata.

**Acceptance Criteria:**

- Page title is descriptive.
- Meta description is present.
- OpenGraph title, description, and type are present.
- `og:image` is added using a 1200×630 image.
- Favicon is added using a brand-consistent icon.
- Canonical URL is added once the final deployment URL is confirmed.

**Priority:** High

---

### FR15: Blog/Medium Section Future Enhancement

**Requirement:** A future Blog section may display Medium posts.

**Acceptance Criteria:**

- Blog cards display title, short description, date, and link.
- Content can be manually curated or pulled from Medium RSS/API.
- Section does not degrade performance.
- External links open correctly.

**Priority:** Low

---

### FR16: Additional Case Study Cards Future Enhancement

**Requirement:** Additional case study cards may be added while preserving the existing card pattern.

**Acceptance Criteria:**

- New work cards follow the existing `.work-card` structure.
- New cards include thumbnail text, emoji, tag, title, description, metric, and arrow.
- Existing links are not changed.
- Layout remains clean and responsive.

**Priority:** Low

---

## 14. Non-Functional Requirements

### 14.1 Performance

- Page should load quickly on mobile and desktop.
- Animations should use `transform` and `opacity` only.
- Avoid layout-thrashing animations using `top`, `left`, width, or height changes where possible.
- JavaScript should remain lightweight.
- External dependencies should be minimized.

### 14.2 Accessibility

- All interactive elements must be keyboard accessible.
- Mobile menu must support `aria-expanded` and appropriate focus behavior.
- Images must include descriptive alt text.
- Color contrast must meet WCAG AA where possible.
- Links and buttons must have clear labels.
- Custom cursor must not break usability; default cursor should remain available on mobile.

### 14.3 Responsiveness

- Layout must support desktop, tablet, and mobile.
- No horizontal overflow should occur.
- Work cards, service cards, hero cards, and process steps must adapt to small screens.
- Mobile navigation must be functional below 900px width.

### 14.4 Maintainability

- Maintain single-file architecture unless otherwise requested.
- Keep CSS in the `<style>` block.
- Keep JavaScript in the `<script>` block.
- Preserve brand tokens and external links.
- Use reusable class patterns for service cards and work cards.

### 14.5 Browser Compatibility

- Support current versions of Chrome, Safari, Edge, and Firefox.
- Website should remain usable if animations are reduced or unavailable.

---

## 15. Design Requirements

### 15.1 Brand Rules

- Primary brand color must remain `#FE7505` unless Hameed explicitly requests a change.
- Syne must remain the display font.
- DM Sans must remain the body font.
- Section order must remain unchanged unless explicitly requested.
- External links must be preserved exactly.

### 15.2 Visual Style

- Clean, premium, modern portfolio aesthetic.
- Strong orange CTA treatment.
- Dark Work section for contrast and portfolio emphasis.
- Soft cards, rounded corners, subtle shadows, and lightweight motion.
- Clear hierarchy with large display typography.

### 15.3 Motion Rules

- Use subtle reveal, float, pulse, and hover interactions.
- Avoid distracting or excessive animation.
- Animations must not prevent content readability.
- Respect reduced-motion preferences in future optimization.

---

## 16. Content Requirements

### 16.1 Hero Content

The hero must include:

- Availability status.
- Primary positioning headline.
- Short bio.
- See My Work CTA.
- Book a Call CTA.
- Key metrics: 3+ years, 10+ products shipped, 82% adoption rate.

### 16.2 About Content

The About section must include:

- Hameed’s role as Product Manager with UX/UI design experience.
- Germany-based professional positioning.
- AI solutions, no-code, process optimization, and startup interest.
- Skills list.
- Companies worked with.

### 16.3 Services Content

The Services section must include:

- Product Development.
- UX/UI Design Expertise.
- Stakeholder Management.
- Data-Driven Decision Making.

### 16.4 Work Content

The Work section must include:

- NIS AI Document Processing.
- Amazon GmbH Shopfloor UX Audit.
- VR Bank GmbH Mobile App / Millennial Adoption Strategy.
- N26 Vault Feature.
- RentEasy Smart Rental Platform PRD.
- KinderVest Financial Literacy App.

### 16.5 CTA Content

The CTA section must drive users to:

- Book a call.
- Connect on LinkedIn.
- View CV.

---

## 17. Analytics and Tracking Plan

Recommended events:

| Event Name | Trigger | Purpose |
|---|---|---|
| `click_book_call` | Calendly CTA click | Measure booking intent |
| `click_see_work` | Hero “See My Work” click | Measure portfolio exploration |
| `click_case_study` | Any work card click | Measure project interest |
| `click_linkedin` | LinkedIn click | Measure networking intent |
| `click_cv` | CV click | Measure recruiter intent |
| `click_medium` | Medium click | Measure thought leadership interest |
| `scroll_70_percent` | User reaches 70% page depth | Measure engagement |
| `submit_contact_form` | Contact form submitted | Measure direct inquiry conversion |

---

## 18. SEO Requirements

Recommended SEO improvements:

1. Add canonical URL once final live URL is chosen.
2. Add `og:image` with a 1200×630 hero screenshot.
3. Add Twitter/X card metadata.
4. Add favicon.
5. Ensure headings follow logical structure: one H1, section H2s, card H3s.
6. Add structured data for personal profile if desired.
7. Ensure external links use appropriate attributes where relevant.

---

## 19. Accessibility Requirements

The website should meet the following baseline accessibility standards:

- One clear H1 on the page.
- All buttons and links are keyboard reachable.
- Hamburger menu has `aria-label`, `aria-expanded`, and visible focus state.
- Profile image includes meaningful alt text when added.
- Decorative SVGs are hidden from screen readers where appropriate.
- Color contrast is tested for orange text/buttons against backgrounds.
- Motion should be reducible using `prefers-reduced-motion`.

---

## 20. Technical Requirements

### 20.1 Architecture

- Static single-page HTML website.
- Embedded CSS and JavaScript.
- No build step required.
- No frontend framework required.
- External dependency limited to Google Fonts unless future requirements change.

### 20.2 Deployment

Supported static hosting options:

- Netlify
- GitHub Pages
- Vercel
- Cloudflare Pages

Recommended deployment action:

- Rename `hameed-bello-portfolio.html` to `index.html` before deployment, or configure the host to serve it as the root page.

### 20.3 File Structure

Current:

```text
hameed-bello-portfolio.html
AGENT.md
```

Optional future structure:

```text
index.html
assets/
  hameed-photo.jpg
  og-image.png
  favicon.svg
netlify.toml
```

---

## 21. MVP Acceptance Criteria

The MVP is considered complete when:

1. All existing sections render correctly on desktop, tablet, and mobile.
2. Desktop navigation works with smooth scrolling.
3. Mobile hamburger navigation is fully functional.
4. All CTA and external links work correctly.
5. Profile photo placeholder is either accepted for MVP or replaced with Hameed’s actual image.
6. Lighthouse scores meet baseline performance, accessibility, SEO, and best-practice targets.
7. Analytics tracking is installed and tested.
8. Favicon and OpenGraph image are added.
9. No unintended horizontal scrolling occurs.
10. Website is deployed to a static hosting platform.

---

## 22. Release Plan

### Phase 1: Stabilize MVP

- Review existing HTML, CSS, and JavaScript.
- Fix mobile navigation.
- Test all anchor links and external links.
- Check responsive layouts.
- Add favicon.
- Add OpenGraph image.
- Add basic analytics.

### Phase 2: Improve Conversion

- Add optional contact form.
- Add CTA event tracking.
- Improve copy based on recruiter/client feedback.
- Add stronger case study summaries if needed.
- Test CTA placement and wording.

### Phase 3: Expand Content

- Add Medium/blog section.
- Add Carré Mobility case study if desired.
- Add Piggyvest case study if desired.
- Add structured data.
- Add dark mode if strategically useful.

---

## 23. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Mobile nav remains incomplete | Mobile users cannot navigate easily | Prioritize hamburger drawer implementation |
| External links break | Users cannot access case studies/CV/booking | Test all links before launch |
| Page feels too animated | Reduced clarity or performance | Keep animations subtle and transform-based |
| No analytics | Cannot measure performance | Add GTM before launch |
| Missing profile image | Lower personal trust | Replace placeholder with professional photo |
| Contact options too limited | Some visitors may not book Calendly | Add optional contact form |

---

## 24. Dependencies

- Hameed’s professional photo.
- Final deployment URL.
- Final OpenGraph image.
- Favicon asset.
- Google Tag Manager container confirmation.
- Contact form provider decision, if form is added.
- Confirmation of all external case study, CV, LinkedIn, Medium, and Calendly links.

---

## 25. Open Questions

1. Should the site use Calendly as the only contact method, or should a contact form be added?
2. Should the placeholder profile visual be replaced before launch?
3. Should Carré Mobility and Piggyvest be added to the Work section now or later?
4. Should the website remain one page long-term, or should case studies eventually become internal pages?
5. What is the final deployment platform and domain?
6. Should analytics use GTM only, or should privacy-focused analytics such as Plausible be considered?
7. Should a dark mode toggle be added, or should the site remain light-first?

---

## 26. Prioritized Backlog

### Must Have

- Functional mobile navigation.
- Correct external links.
- Responsive layout QA.
- Favicon.
- OpenGraph image.
- Analytics setup.
- Deployment configuration.

### Should Have

- Professional profile photo.
- Contact form.
- CTA click tracking.
- SEO polish.
- Reduced-motion support.

### Could Have

- Blog/Medium section.
- Additional case study cards.
- Dark mode.
- Structured data.
- Internal case study pages.

### Won’t Have for MVP

- CMS.
- Authentication.
- Payment features.
- Admin dashboard.
- Multi-page application routing.

---

## 27. Definition of Done

A requirement is complete when:

- It is implemented in the single-file HTML structure or approved project structure.
- It follows the existing design system.
- It does not break existing links or content.
- It works across desktop, tablet, and mobile.
- It passes manual QA.
- It supports accessibility basics.
- It does not introduce unnecessary dependencies.
- It is ready for static deployment.

---

## 28. Final Recommendation

The next best development priority is to finalize the MVP by implementing mobile navigation, adding SEO/social assets, setting up analytics, and replacing the profile placeholder with a professional image. These improvements will make the site more complete, measurable, and conversion-ready without changing the strong existing brand direction or single-file architecture.

