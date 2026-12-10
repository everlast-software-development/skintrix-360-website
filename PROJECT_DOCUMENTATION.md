# SkinTrix360 Website: Project Documentation

This is the complete guide to the **SkinTrix360 marketing website** (`https://skintrix360.com/`).
It is written for a developer who has never seen this project. After reading it you should be able
to understand, run, change and deploy the site without asking the original developers.

Everything here was checked against the source code. If something is described as missing ("there
is no backend", "there are no forms"), it was checked to be missing, not left out. Code references
are given as `path/to/file.tsx` so you can open the file alongside this document.

---

## Contents

1. [At a glance](#1-at-a-glance)
2. [Glossary](#2-glossary)
3. [Technology stack](#3-technology-stack)
4. [Repository layout](#4-repository-layout)
5. [What happens when someone opens the site](#5-what-happens-when-someone-opens-the-site)
6. [Pages and routing](#6-pages-and-routing)
7. [Shared layout (on every page)](#7-shared-layout-on-every-page)
8. [The landing page, section by section](#8-the-landing-page-section-by-section)
9. [The legal pages](#9-the-legal-pages)
10. [Every link and button](#10-every-link-and-button)
11. [Forms, email, APIs and backend](#11-forms-email-apis-and-backend)
12. [External services and integrations](#12-external-services-and-integrations)
13. [Where to change things (content map)](#13-where-to-change-things-content-map)
14. [Styling and design system](#14-styling-and-design-system)
15. [Animation and scrolling system](#15-animation-and-scrolling-system)
16. [Configuration and environment variables](#16-configuration-and-environment-variables)
17. [Local setup and commands](#17-local-setup-and-commands)
18. [Build and deployment](#18-build-and-deployment)
19. [Debugging aids and dev-only files](#19-debugging-aids-and-dev-only-files)
20. [Security and privacy](#20-security-and-privacy)
21. [Troubleshooting](#21-troubleshooting)
22. [Known issues and pending tasks](#22-known-issues-and-pending-tasks)

---

## 1. At a glance

| Question | Answer |
| --- | --- |
| What is it? | A marketing site for **SkinTrix360**, an AI skin-analysis **mobile app** (iOS and Android). It explains the app and sends visitors to the App Store or Google Play. |
| Who runs the product? | The legal pages name **Alfa Line Digital** (Abu Dhabi, UAE) as the data controller and copyright holder. |
| What kind of website? | A **static single-page application (SPA)**: React 19 + TypeScript, built with Vite 8, styled with Tailwind CSS v4. |
| Pages | `/` (landing page), `/privacy-policy`, `/delete-account`. |
| Backend / API / database | **None in this repository.** The site never calls an API. |
| Forms / sign-in / email sending | **None.** The only "contact" method is email (`mailto:`) links on the two legal pages. |
| Data shown on the page | All hard-coded in the source: prices, FAQ, sample UV reading, sample calendar. Nothing is fetched live. |
| Hosting | **Railway**, running `npm start` (the `serve` static file server). |
| Large videos | Served from `https://media.skintrix360.ai` (Cloudflare R2 storage), not from this repo. |
| Repository | `github.com/manarmostafaeverlast/skintrix360.com`. GitHub reports that it has **moved to** `github.com/everlast-software-development/skintrix-360-website`. Pushes to the old address are still redirected. |

**The site is not the app.** Sign-in, skin scans, payments (the page mentions Stripe),
consultations and account deletion all happen inside the mobile app. That app and its server
(`app.skintrix360.com`, which the Privacy Policy mentions) are **not** in this repository. This
website only describes them.

---

## 2. Glossary

| Term | Meaning |
| --- | --- |
| **Section** | One full-width block of the landing page (for example "Pricing"). Each is a React component in `src/components/sections/`. |
| **Anchor / hash link** | A link such as `#download` that scrolls to the element with `id="download"`. |
| **Token** | The app's in-app currency. Each app action costs tokens, and plans give a monthly allowance. The website only *displays* this. |
| **Pin / pinned** | A GSAP ScrollTrigger effect: the hero section stays fixed on screen while you scroll, and the scroll moves it through "stages" instead of moving the page. |
| **Stage** | One state of the pinned hero (0 = intro, 1–3 = groups of feature cards, 4 = closing message). |
| **Lazy section** | A section whose JavaScript is a separate file ("chunk") downloaded in parallel with the first paint, instead of being part of the main bundle. |
| **Footer reveal** | The visual effect where the last section slides up and uncovers the footer, which looks as if it was sitting underneath the page. |
| **R2** | Cloudflare's object storage. It serves the large `.mp4` films at `media.skintrix360.ai`. |
| **svh** | "Small viewport height": a CSS unit that does not change when a phone's address bar hides or shows. Used to keep scroll animations stable on phones. |

---

## 3. Technology stack

| Area | Technology | Version (from `package.json`) | Used for |
| --- | --- | --- | --- |
| Language | TypeScript, strict mode | `~6.0.2` | All source code |
| UI | React + React DOM | `^19.2.8` | Components and rendering |
| Build / dev server | Vite + `@vitejs/plugin-react` | `^8.2.0` / `^6.0.4` | Dev server with hot reload, production bundling |
| CSS | Tailwind CSS v4 via `@tailwindcss/vite`, plus a ~3,000-line custom stylesheet | `^4.3.3` | Layout, design tokens, section styles |
| Animation | Framer Motion (`m.*` components inside `LazyMotion`) | `^13.0.0` | Fade/slide reveals, pricing number swap, scroll-linked effects |
| Scroll animation | GSAP + ScrollTrigger | `^3.15.0` | Pinned hero, word-by-word heading reveals |
| Icons | `react-icons` (mostly the Lucide `lu` set and Font Awesome `fa`/`fa6`), `lucide-react` | `^5.7.0`, `^1.33.0` | All icons |
| UI helpers | `@radix-ui/react-avatar`, `class-variance-authority` | `^1.2.6`, `^0.7.1` | Avatar stack in Consultation; badge variants |
| Font | Nunito Variable, self-hosted via `@fontsource-variable/nunito` | `^5.3.0` | The only typeface. No Google Fonts request. |
| Lint | Oxlint | `^1.75.0` | `npm run lint` |
| Production server | `serve` | `^14.2.6` | Serves `dist/` on Railway |
| Dev-only | `playwright-core`, `qrcode` | `^1.62.1`, `^1.5.4` | Screenshot/QA scripts. Not used by the site. |
| Runtime | Node.js `>= 22.12.0` | `.node-version` = `22` | Building and serving |

There is **no test framework** and **no CI pipeline** (no GitHub Actions or similar) in the repository.

---

## 4. Repository layout

```
skintrix360.com/
├── index.html                 Main HTML shell: <title>, SEO + social meta tags, JSON-LD, favicons
├── package.json               Scripts and dependencies
├── package-lock.json          Exact dependency versions (Railway's `npm ci` requires it to match)
├── vite.config.ts             Vite: React + Tailwind plugins, "@" alias → ./src, build target es2022
├── tsconfig*.json             TypeScript settings (strict; "@/*" → "src/*")
├── .oxlintrc.json             Lint rules
├── .node-version              "22" (picked up by hosts and version managers)
├── README.md                  The untouched Vite template README (not project-specific)
├── PROJECT_DOCUMENTATION.md   This file
│
├── public/                    Files served as-is from the site root (see table below)
├── src/                       All application code (see below)
│
├── faqchat.html, smartskin.html, src/*-preview.tsx   Dev-only preview pages (§19)
├── faq3.mjs                   One-off Playwright QA script (§19)
├── shots/                     QA screenshots committed during development. Not used by the site.
└── undefined/                 Two stray screenshots committed by accident. Not used by the site.
```

### `src/`

```
src/
├── main.tsx                   Entry point: loads font + CSS, resets scroll, mounts <App/>
├── App.tsx                    Page shell, routing, lazy-loading, hash-link handling
├── styles/index.css           Tailwind import + the whole design system and section styles
├── lib/
│   ├── site.ts                Site-wide constants: store URLs, hero/"what it does" copy
│   ├── media.ts               Video and poster URLs
│   ├── gsap.ts                Creates GSAP once and registers ScrollTrigger
│   ├── scrollRefresh.ts       Safe, debounced "re-measure scroll animations" + svh helper
│   ├── lazySection.tsx        Helper that turns a section into a lazily loaded chunk
│   ├── motion.ts              Shared easing curve and Framer Motion presets
│   └── cn.ts                  Tiny className joiner
├── hooks/
│   ├── useScrollRefresh.ts          Re-measures scroll animations after fonts load / on resize
│   ├── useIdleOffscreenAnimation.ts Pauses CSS animations that are off screen
│   ├── useTextReveal.ts             Word-by-word heading reveal
│   ├── useMediaQuery.ts             Reads a CSS media query on first render
│   ├── useParallax.ts               (unused)
│   └── useMagnetic.ts               (unused)
├── pages/
│   ├── PrivacyPolicy.tsx      /privacy-policy
│   ├── DeleteAccount.tsx      /delete-account
│   └── SmartSkinAI.tsx        A different product's landing page. Not routed (§19).
└── components/
    ├── layout/                Navbar, Footer, Preloader, ScrollProgress (+ unused FixedFooter)
    ├── sections/              Landing-page sections, live and retired (§8, §22)
    │   └── skin-plan/         The "My Skincare Plan & Calendar" section and its data
    ├── ui/                    Reusable building blocks (Button, FeatureTile, cards, grid, …)
    └── app-screens/           Mock app screens (unused)
```

### `public/` (served from the site root, for example `public/mockup.png` → `/mockup.png`)

| File | Used by |
| --- | --- |
| `mockup.png` | Hero phone frame. The Preloader also waits for it to decode. |
| `image.jpg` | "What it does" portrait |
| `image-3.webp` | Face in the "Scan" step card (How it works) |
| `screen-1.webp`, `screen-2.webp`, `screen3.webp` | The three phone screenshots in How it works |
| `skin.webp` | Large photo in the Consultation grid |
| `skintrix-phone-v3.webm`, `skintrix-phone-v3-poster.png` | Fit Score / download section film and its poster |
| `favicon-32.png`, `favicon-512.png`, `apple-touch-icon.png` | Browser and home-screen icons (in `index.html`) |
| `SkinTrix360-logo.webp` | Social-share image (`og:image`, `twitter:image`) |
| `SkinTrix360.webp`, `favicon.svg`, `image-1.webp`, `image-2.webp`, `app scan.jpeg`, `backround .webp` | Not referenced by the live site. They are used by retired components or not at all. Note the spaces in two of the file names. |

---

## 5. What happens when someone opens the site

1. **`index.html` loads.** A tiny inline script sets `history.scrollRestoration = 'manual'`, so a
   reload does not drop the visitor halfway down the page with the animations above already
   played. The `<head>` also holds the title, meta description, canonical URL, Open Graph and
   Twitter tags, favicons, a `preconnect` to `media.skintrix360.ai`, and a JSON-LD
   `SoftwareApplication` block listing both store URLs (for search engines).
2. **`src/main.tsx` runs.** It loads the Nunito font and `index.css`, scrolls to the top (unless
   the URL has a `#hash`), and mounts `<App />`.
3. **`src/App.tsx` decides the page** from the URL path (§6) and renders the shared shell (§7).
4. **The Preloader** covers the screen with the logo until the hero phone image is decoded and
   the font has loaded. It stays at least 0.5 s and at most 5 s, then fades away.
5. **Lazy sections download in parallel.** Every section below "UV Index", and both legal pages,
   are separate JS files that start downloading immediately, while the Preloader is still up.
   They are not "load when scrolled to".
6. **Scroll measurements are refreshed.** As each lazy section appears, a single debounced
   ScrollTrigger re-measure keeps the scroll animations in the right place (§15).
7. **Hash links.** If the URL was something like `/#download`, App re-scrolls to that section
   every time the page height changes (lazy chunks keep growing the page). It stops as soon as
   the visitor touches, scrolls or presses a key, or after 6 seconds.

---

## 6. Pages and routing

There is **no router library**. `App.tsx` reads `window.location.pathname` once, strips a trailing
slash, and looks it up:

```ts
const ROUTES = {
  '/privacy-policy': PrivacyPolicy,
  '/delete-account': DeleteAccount,
} as const
// any other path → the landing page
```

| URL | What renders | Browser tab title |
| --- | --- | --- |
| `/` (and any unknown path, such as `/contact`) | Landing page (§8) | "SkinTrix360 — Skin Intelligence, Simplified" |
| `/privacy-policy` (or `/privacy-policy/`) | Privacy Policy (§9.1) | "Privacy Policy — SkinTrix360" |
| `/delete-account` (or `/delete-account/`) | Delete-account instructions (§9.2) | "Delete your SkinTrix360 account — SkinTrix360" |

How it behaves:

- **Every link is a normal page load.** There is no client-side navigation, so clicking "Privacy
  Policy" reloads the document and `App.tsx` reads the new path.
- **The host must use an SPA fallback.** The server must answer *any* path with `index.html`. If it
  doesn't, opening `/privacy-policy` directly returns 404. `serve -s` (production) and the Vite dev
  server both do this.
- **Adding a page:** create a component in `src/pages/`, add it to `ROUTES` with
  `lazySection(() => import('@/pages/YourPage'), 'YourPage')`, and set `document.title` in an
  effect, as the existing pages do.

---

## 7. Shared layout (on every page)

`App.tsx` renders this shell around every page:

```
<LazyMotion>                       Framer Motion feature provider (required, see §15)
  "Skip to content" link           Hidden until focused with the keyboard → jumps to #main
  <Preloader/>                     Loading curtain (first load only)
  <Navbar/>                        Fixed top bar
  <ScrollProgress/>                2px gradient bar at the very top showing scroll progress
  <div class="flex min-h-[100svh] flex-col">
    <main id="main"> …page… </main>
    <Footer/>
  </div>
</LazyMotion>
```

### 7.1 Navbar (`components/layout/Navbar.tsx`)

- Fixed to the top and 72px tall. It is transparent at the top of the page and turns into a
  blurred glass bar after 16px of scrolling.
- **Logo** (left): goes to the top of the landing page. On `/` it is `href="#"`; on the legal
  pages it is `href="/"`.
- **"Get Started"** button (right): goes to the download section. On `/` it is `#download`; on the
  legal pages it is `/#download`, which loads the landing page and scrolls there.
- There is no menu or other navigation links. (`NAV_LINKS` in `site.ts` exists but is unused.)

### 7.2 Preloader (`components/layout/Preloader.tsx`)

A full-screen curtain with the logo. It waits for whichever finishes **last**: `/mockup.png`
decoded, `document.fonts.ready`, or a 500ms minimum. It **always** lifts after 5 s, so a slow
network can never trap the visitor. While it is up, scrolling is locked. Screen readers hear
"Loading SkinTrix360". With reduced motion it does not pulse or fade.

### 7.3 Scroll progress bar (`components/layout/ScrollProgress.tsx`)

A 2px bar fixed to the top of the window whose width follows page scroll progress. It is
decorative and hidden from screen readers.

### 7.4 Footer (`components/layout/Footer.tsx`)

Contents, top to bottom:

1. **Logo** → `/`.
2. **Tagline:** "AI-powered skin intelligence. No brand affiliation, ever." The letters ripple in a
   wave animation.
3. **Social grid:** five links in a 6-cell grid (2 columns on phones, 3 from 769px). All open in a
   new tab:

   | Label | Link |
   | --- | --- |
   | Instagram | `https://www.instagram.com/skintrix360.ai/` |
   | TikTok | `https://www.tiktok.com/@skintrix360.ai` |
   | Facebook | `https://www.facebook.com/profile.php?id=61590908840476` |
   | Snapchat | `#` (placeholder) |
   | X | `#` (placeholder) |

4. **Bottom line:** "© 2026 SkinTrix360. All rights reserved." (year hard-coded), **Delete account**
   → `/delete-account`, **Privacy Policy** → `/privacy-policy`.
5. **"SKINTRIX 360" wordmark** drawn on a `<canvas>` as a field of flickering dots
   (`components/ui/FlickeringGrid.tsx`).

**How the footer reveal works.** The `<footer>` element reserves space at the end of the page
equal to `--footer-h`. It sets that variable on itself: `min(760px, 88svh)`, rising to 820px from
769px and 880px from 1025px. It clips itself with `clip-path`. Its content is a
`position: fixed` layer anchored to the bottom of the viewport, so the content never moves. As the
last section scrolls away, the clipped window over that fixed layer opens and the footer appears
to be uncovered from underneath. This only works if **no ancestor** of the
footer has `transform`, `filter`, `perspective`, `backdrop-filter`, `will-change`, `contain`,
`overflow: hidden` or `overflow-x: clip`. Any of these makes that ancestor the containing
block instead of the viewport. This is the most fragile rule in the codebase, and comments in
`App.tsx`, `Footer.tsx`, `Preloader.tsx` and `Compatibility.tsx` explain it.

---

## 8. The landing page, section by section

The landing page is the `Landing` component in `App.tsx`. Sections render in this order (the `id`
is what a `#hash` link targets):

| # | Section | `id` | Loaded | File |
| - | --- | --- | --- | --- |
| 1 | Hero | `top` | in main bundle | `sections/Hero.tsx` |
| 2 | What it does | `what` | in main bundle | `sections/WhatItDoes.tsx` |
| 3 | How it works | `how-it-works` | in main bundle | `sections/HowItWorks.tsx` |
| 4 | UV Index | `uv-index` | in main bundle | `sections/UvIndex.tsx` |
| 5 | My Skincare Plan & Calendar | `skin-plan` | lazy | `sections/skin-plan/` |
| 6 | Professional consultation | `consultation` | lazy | `sections/Consultation.tsx` |
| 7 | Product compatibility | `compatibility` | lazy | `sections/Compatibility.tsx` + `ui/compatibility-verdicts.tsx` |
| 8 | Pricing | `pricing` | lazy | `sections/Pricing.tsx` |
| 9 | FAQ | `faq` | lazy | `sections/Faq.tsx` |
| 10 | Fit Score / Download | `download` | lazy | `sections/FitScoreSection.tsx` |

Most section headings use the word-by-word reveal (`useTextReveal`). Many sections open with a
small coloured "feature tile" label (`ui/FeatureTile.tsx`), whose colour shows the feature group:
teal = analysis, sky blue = tracking, indigo = planning.

### 8.1 Hero (`#top`)

**Purpose.** Introduces the app and tells a short story while the visitor scrolls.

**What the visitor sees.**

- **Headline:** "AI-powered skin intelligence, / Built around your skin"
- **Lead:** "See your skin in more detail, understand what is changing, and turn every scan into
  meaningful insights."
- **Buttons:** "Download the App" → `#download`, and "Scan your skin" → `#how-it-works`. "Scan your
  skin" only scrolls the page. It does not start a scan.
- A phone (`/mockup.png`) in front of a faint, masked background film (`HERO_FILM`, i.e.
  `https://media.skintrix360.ai/Model_02.mp4`).

**The five stages.** On screens 601px and wider, the hero **pins** and scrolling steps through 5
stages. Each stage takes about half a screen height of scrolling, and stages cross-fade in 0.4 s:

| Stage | Label | Cards shown (title — subtitle) |
| --- | --- | --- |
| 0 | — | Headline, lead, the two buttons, the phone |
| 1 | Skin Analysis | Skin Type — Oily · Skin Concerns — Pigmentation · Skin Condition — Healthy · Skin Analysis — AI-powered insights |
| 2 | My Skincare Plan | Morning Routine — Cleanser · Moisturizer · SPF · Evening Routine — Treatment · Moisturizer · Recommended — Personalized products · Your Progress — Skin improvement tracking |
| 3 | Consultation | AI Skin Insights — Review your results · Doctor Consultation — Connect with a specialist · Your Skin Report — Share your analysis · Treatment Guidance — Professional advice |
| 4 | — | Closing: "Your Skin. Your Progress." + "Track changes over time and understand how your skin evolves with personalized insights." + **"Download the App"** → `#download` |

Scrolling back up reverses the stages.

**Which layout is used** (`Hero` component):

| Viewport | Component | Behaviour |
| --- | --- | --- |
| ≥ 1025px wide **and** landscape | `ScrollHero` (`fullCanvas`) | Desktop: a fixed 1840×1430 design canvas scaled to fit, with cards in the four corners and connector lines to the face |
| 601px and up, other cases (portrait tablets, narrow windows) | `ScrollHero` (tablet fit) | Same composition, scaled to fit the content width |
| ≤ 600px | `SimpleHero` | Phone layout: the stages run with a 2×2 card grid under the phone |
| Reduced motion (any width) | Same component as above | Held on stage 0. No pin is created. |

The source file also contains `TabletHero`, an exported tablet variant that nothing currently uses.

**Files and data.** The copy for stage 0 and stage 4 is in `src/lib/site.ts` (`HERO`, `HERO_CLOSE`).
The card titles and subtitles are `GROUP_LABELS` and `CARD_GROUPS` near the top of `Hero.tsx`.
The film URL is in `src/lib/media.ts`.

**Debug badge.** Add `?hero-debug` to the URL to see an on-screen readout of the width,
orientation, reduced-motion setting, which hero variant mounted, and the scale it chose (§19).

### 8.2 What it does (`#what`)

- **Left:** a close-up portrait (`/image.jpg`) with two labelled "read-out" pins, **Texture** and
  **Hydration**, which fade in as you scroll. The image zooms out slightly as it scrolls past.
- **Right:** the heading "Your skin tells / a story." and the lead "SkinTrix helps you read it. A
  single photograph reveals patterns the eye cannot track — and turns them into a clear picture
  of your skin health." Below them, a vertical rule grows and a "SkinTrix**360**" wordmark fades in.
- **Below:** three numbered points:
  - **01 Analyze**: "Understand your skin with AI-powered analysis and get a clearer picture of
    your skin health."
  - **02 Track**: "Monitor how your skin changes over time, and keep your progress in clear,
    meaningful view."
  - **03 Understand**: "Turn your skin data into clear insights that inform better, more
    confident skincare decisions."
- On phones (≤ 768px) the photo moves under the text, and the pin positions are recalculated for
  the different crop.
- **Copy** is in `site.ts` (`WHAT`). The pin positions are `READS` in `WhatItDoes.tsx`.
- No buttons or links.

### 8.3 How it works (`#how-it-works`)

- **Header:** label "How it works", heading "From one photo to a plan you can follow.", and the
  lead "From a quick skin scan to personalized insights, get a clearer understanding of your skin
  and what it needs."
- **Phone fan:** three app screenshots (`/screen-1.webp`, `/screen-2.webp`, `/screen3.webp`) fan
  out from the centre when scrolled into view.
- **Three step cards**, each with its own animated illustration:
  - **01 Scan**: "Start with a simple skin scan and capture a clear snapshot of your skin." Shows a
    face (`/image-3.webp`) inside an oval, with a sweeping scan line and nine scan points popping in.
  - **02 Analyze**: "Explore your skin insights and discover what your skin is telling you." Shows
    two endlessly drifting rows of 12 concern chips: Acne, Pigmentation, Redness, Wrinkles, Pores,
    Skin texture, Hydration, Skin type, Sebum, UV-related damage, Skin aging, Elasticity.
  - **03 Follow Your Progress**: "Keep track of your skin over time and see how your skin changes
    through personalized insights." Shows a small SVG line chart of **sample** scores (5 Apr → 6 Aug)
    that draws itself in.
- All copy and sample data are local constants in `HowItWorks.tsx` (`STEPS`, `CONCERNS`,
  `PROGRESS_SCORES`). The `STEPS` export in `site.ts` is a different, unused list.
- No buttons or links.

### 8.4 UV Index (`#uv-index`)

- **Header:** label "UV Index · In the app", heading "Your skin does not live in a lab. Neither
  should your advice.", and the lead "The app reads the UV where you are and turns it into one clear
  instruction — what SPF to wear today, and when to stay out of the sun."
- **Left card:** a sample reading for **Cairo**: UV **4.4 "Moderate"**, "Max today: 9.5", a
  green-to-violet scale bar with an animated marker, and the advice "SPF 30+ recommended. Seek
  shade during midday." Below it: "Live UV data in the app. Cairo shown as an example."
- **Right list:** "What the app tells you to wear". The row matching the current reading is
  highlighted (`aria-current`).

  | Range | Level | Advice |
  | --- | --- | --- |
  | 0–2 | Low | No SPF needed |
  | 3–5 | Moderate | SPF 30+, reapply midday |
  | 6–7 | High | SPF 50, hat, shade 11–3 |
  | 8–10 | Very high | SPF 50+, avoid midday sun |
  | 11+ | Extreme | Stay indoors 11–4 |

- **The data is static.** The website does **not** ask for location, fetch UV data or read the
  clock. All values are the `UV` and `BANDS` constants in `UvIndex.tsx`. The component accepts a
  `data` prop, but the page doesn't pass one.
- No buttons or links.

### 8.5 My Skincare Plan & Calendar (`#skin-plan`)

**Purpose.** Shows what a week in the app's generated skincare plan looks like.

- **Header:** label "My Skincare Plan & Calendar", heading "One scan becomes your whole week.", and
  the lead "SkinTrix reads your skin, writes a plan from it, then places every step on your
  calendar — routines, supplements, treatments and daily habits."
- **Flow strip:** "You scan your skin (One photo)" → "We write your plan (Routines, supplements,
  habits)" → "It lands on your calendar (Every day, at the right time)".
- **Week strip:** the visitor's **real current week** (Sunday to Saturday), with the month label
  (for example "December '26"), the selected weekday, and up to 5 coloured dots per day.
  - **‹ / ›** buttons: previous / next week.
  - **Today** button: jumps back to the current week and today.
  - **Day buttons:** select a day. Arrow keys, Home and End move focus between days.
- **Agenda:** the selected day's heading (for example "Wednesday, December 10"), "N events", and
  the list of events with type, time and "Daily"/"Weekly".
- **Footer note:** "Every day is different. Tap any step in the app to see **what's in it and why
  it's there**." and "Example week. Yours is generated from your own scan. Not medical advice."

**How the data works** (`skin-plan/calendar-data.ts`). The events are keyed by **weekday**
(`date.getDay()`), not by date, so every Monday shows the same Monday plan and the calendar never
runs out of data. Every day has:

- Morning Skincare Routine at 7:00 AM and Evening Skincare Routine at 9:00 PM.
- One supplement: collagen, lutein, or omega-3.
- One lifestyle reminder: hydration, sun, nutrition, eye care, or sleep.
- On Sun, Tue, Thu and Fri, one treatment: eye mask, salicylic acid, retinaldehyde, or PHA mask.

The five event types have fixed colours and icons (`TYPES`). Date helpers are in `skin-plan/week.ts`.
State is held only in React. Nothing is saved, and reloading resets to today.

### 8.6 Professional consultation (`#consultation`)

- **Header:** label "Professional consultation", heading "The AI reads your skin. A professional
  helps you act on it.", and the lead "Most skin apps hand you a score and stop there. SkinTrix 360
  also connects you with qualified professionals — so what the analysis finds turns into something
  you can do."
- **Bento grid** (`ui/bento-grid.tsx`) of six cards:
  - "Consultation inside the app": "Ask a qualified professional about your results without leaving
    SkinTrix 360."
  - A large photo card (`/skin.webp`): "More than AI. Professional care when you need it." It has
    three small avatar photos (loaded from **images.unsplash.com**, with initials as fallback) and
    the text "Qualified professionals, reachable in-app".
  - "What you get" with the badges AI-powered · Professional consultation · Unbiased reading.
  - "Small changes, big impact on your skin."
  - "**35+** skin parameters in a single scan", followed by 8 parameter chips.
  - "Explained in plain language".
- **Footnote:** "Available to SkinTrix 360 users."
- No buttons or links.

### 8.7 Product compatibility (`#compatibility`)

- **Left column** (sticky on screens 1024px and wider): label "Product Compatibility · In the app",
  heading "The same product. Three different answers.", and an explanation that the app checks a
  product against *your* skin analysis. It lists three input methods: 01 Scan the barcode, 02 Upload
  from your library, 03 Type the product name.
- **Right column:** three example verdict cards, each labelled "Example product · brand not shown":

  | Verdict | Product | Fit | Chips |
  | --- | --- | --- | --- |
  | Good match | Niacinamide 10% + Zinc 1% Serum | 92% | Oil control, Pigmentation, Enlarged pores |
  | Use with care | Retinol 0.5% Night Cream | 54% | Start twice weekly, Pair with moisturiser, Avoid with acids |
  | Not for you | Denatured Alcohol Toner | 11% | Strips the barrier, Increases redness |

- The data is `VERDICTS` and `INPUTS` in `ui/compatibility-verdicts.tsx`. `Compatibility.tsx` is
  only the section wrapper.
- No buttons or links. The section uses `overflow: clip` (not `hidden`) on purpose, so the sticky
  column keeps working.

### 8.8 Pricing (`#pricing`)

- **Header:** label "Subscriptions", heading "AI-Powered Skin Intelligence Platform.", and "Every
  plan unlocks all features. The only difference is how many tokens you get per month."
- **Monthly / Yearly switch:** a button with `role="switch"`. It is labelled "Save up to 17%".
  Toggling swaps the prices with a short fade.
- **Token costs** (the same in every plan): AI Skin Analysis = 2 tokens · Skincare Plan = 4 tokens ·
  Compatibility Check = 4 tokens · Expert Consultation = 3 tokens. Below them: "Bonus tokens from
  referrals and promo codes are permanent — they never expire or reset."
- **Plans** (USD, hard-coded in `PRICING`/`PLANS`):

  | Plan | Monthly | Yearly (per month) | Billed yearly | Tokens | Button |
  | --- | --- | --- | --- | --- | --- |
  | Free | $0 | $0 | — | 5 / month | Get started free |
  | Plus | $15.00 | $12.42 | $149.00 | 20 / month | Get Plus |
  | **Pro** ("Most popular") | $49.00 | $41.58 | $499.00 | 65 / month | Get Pro |
  | Unlimited | $199.00 | $166.58 | $1,999.00 | Unlimited | Get Unlimited |

  Every card lists the same 7 features: AI skin analysis with scored concerns · Personalized
  skincare plan generator · Product ingredient compatibility checker · Expert consultation booking ·
  PDF report export + shareable link · Progress tracking across scans · Calendar reminders for your
  routine.
- **All four plan buttons open the Apple App Store** (`SITE.appStoreUrl`) in a new tab. There is
  no Google Play option here and no checkout on the website.
- **Trust row:** Secure payment ("Powered by Stripe. We never see your card details.") · Cancel
  anytime · Instant access · Earn free tokens. These describe the **app's** billing. The website
  has no Stripe code.
- Yearly prices are stored as written, not calculated. When prices change, update `monthly`,
  `yearlyPerMonth` and `billedYearly` together.

### 8.9 FAQ (`#faq`)

- **Heading:** "FAQ", followed by "Everything you need to know about AI-powered skin intelligence."
- **Accordion** of 5 questions. Clicking a question opens it and closes any other. The `+` icon
  rotates into a `×`.
  1. What is SkinTrix 360?
  2. How does SkinTrix work?
  3. What can SkinTrix analyze? (answer says "15+ skin parameters")
  4. Can I track my skin over time?
  5. Is SkinTrix designed for clinics? (answer: yes, for dermatologists, aesthetic clinics and other professionals)
- The questions and answers are `DEFAULT_ITEMS` in `Faq.tsx`. The component also accepts an
  `items` prop.
- Accessibility: each question is a `<button aria-expanded aria-controls>`, and each answer is a
  `role="region"` that is `inert` while closed.

### 8.10 Fit Score / Download (`#download`)

This is the target of every "Download" and "Get Started" button on the page.

- **Film:** a phone video that plays only while the section is on screen, and stays paused with
  reduced motion. Browsers that support transparent video play `/skintrix-phone-v3.webm`. Others
  fall back to the MP4 from `media.skintrix360.ai`, which has a white background. Poster image:
  `/skintrix-phone-v3-poster.png`.
- **Behind the film:** two rows of skin-concern cards drifting in opposite directions.
- **Heading:** "Check cosmetics' fit with no brand affiliation".
- **Store buttons** (new tab):
  - App Store → `https://apps.apple.com/tr/app/skintrix-360/id6761331748`
  - Google Play → `https://play.google.com/store/apps/details?id=com.skintrix`

  Each button first tries to load a badge image (`/badges/app-store.svg`, `/badges/google-play.svg`).
  **These files don't exist** in `public/`, so the image fails and the button falls back to an
  icon plus text ("Download on the App Store" / "GET IT ON Google Play"). See §22.

---

## 9. The legal pages

Both pages share the site's navbar and footer. They use the `.legal-doc` styles: left-aligned
text, 760px wide, and larger body text than the landing page. The wording is supplied legal copy,
and the code comments ask that it be reproduced exactly. Each page defines a `CONTACT_EMAIL`
constant at the top of its file and uses it in `mailto:` links. Change the address there.

### 9.1 Privacy Policy (`/privacy-policy`, `src/pages/PrivacyPolicy.tsx`)

Effective date **11 May 2026** (`EFFECTIVE_DATE` constant). It describes how **Alfa Line Digital**
handles data in the **mobile app**. Its 14 sections:

1. Who this applies to
2. Data controller & contact
3. Information we collect: account/sign-in data (phone codes, Google/Apple sign-in, Firebase
   Authentication), profile data, facial images, analysis results, optional location for UV,
   consultation and care-plan data, notifications, device/technical data, and API traffic to
   `app.skintrix360.com`
4. Face Data & AI Processing: images are sent to **OpenAI** for analysis and kept until the user
   deletes the analysis or the account. They are not used for training or advertising.
5. How we use your information
6. Legal bases (EEA/UK/Switzerland)
7. How we share information. It states that personal information is not sold.
8. Retention
9. Your rights & choices
10. U.S. state privacy rights
11. International transfers
12. Security
13. Changes to this policy
14. Contact

None of the processing described here happens on the website. This document records what the
policy says, for context only.

### 9.2 Delete account (`/delete-account`, `src/pages/DeleteAccount.tsx`)

"Last updated: 28 April 2026". The page has **no form and no delete button**. It explains:

- **A 15-day grace period** after requesting deletion, which can be cancelled from the
  confirmation email or by signing in again.
- **In-app steps:** open the app → Profile → Delete account → confirm by typing your display name
  or email → check the confirmation email.
- **No access to the app?** Email support (the `mailto:` link) from the registered address.
  Alfa Line Digital verifies identity first.
- **What gets deleted:** account and profile data, after the grace period. Some data may be kept
  where the law requires it. Uninstalling the app does not delete the account.
- A link to the Privacy Policy.

---

## 10. Every link and button

| Where | Label | Goes to | Opens |
| --- | --- | --- | --- |
| Navbar | Logo | `#` on `/`, `/` elsewhere | same tab |
| Navbar | Get Started | `#download` on `/`, `/#download` elsewhere | same tab |
| Keyboard only | Skip to content | `#main` | same tab |
| Hero (stage 0) | Download the App | `#download` | same tab |
| Hero (stage 0) | Scan your skin | `#how-it-works` | same tab |
| Hero (stage 4) | Download the App | `#download` | same tab |
| Skin plan | ‹ / › / Today / day buttons | In-page state only | — |
| Pricing | Monthly ⇄ Yearly switch | In-page state only | — |
| Pricing | Get started free / Get Plus / Get Pro / Get Unlimited | App Store URL | new tab |
| FAQ | Each question | Opens/closes its answer | — |
| Download section | App Store | App Store URL | new tab |
| Download section | Google Play | Google Play URL | new tab |
| Footer | Logo | `/` | same tab |
| Footer | Instagram / TikTok / Facebook | Social profiles (§7.4) | new tab |
| Footer | Snapchat / X | `#` (placeholder) | new tab (opens the same page again) |
| Footer | Delete account | `/delete-account` | same tab |
| Footer | Privacy Policy | `/privacy-policy` | same tab |
| Legal pages | Support email | `mailto:` the page's `CONTACT_EMAIL` | email client |
| Delete account page | Privacy Policy | `/privacy-policy` | same tab |

The store URLs are defined once, in `src/lib/site.ts` → `SITE.appStoreUrl` / `SITE.playStoreUrl`.
They also appear in the JSON-LD block in `index.html`. Update both if they change.

---

## 11. Forms, email, APIs and backend

All of the following was checked in the code. Every item is **absent**:

| Capability | Status | What exists instead |
| --- | --- | --- |
| Backend / server code | None | `serve` only sends the static files in `dist/` |
| API endpoints (exposed) | None | — |
| API calls (consumed) | None. There is no `fetch`, XMLHttpRequest or axios anywhere in `src/`. | Static assets, videos, Unsplash images |
| Database / storage | None. No `localStorage` or `sessionStorage` either. | Hard-coded constants in the source |
| Forms / user input | None. The only inputs are buttons that change on-page state. | — |
| Email sending / workflows | None | `mailto:` links on the legal pages open the visitor's own email app |
| Sign-in / accounts / sessions | None | Done in the mobile app |
| Payments | None | Pricing buttons link to the App Store. Billing happens in the app. |
| Cookies | None set by the site's code | See the GTM note in §12 |

To add any of these (for example a contact form), you would need a backend or a third-party form
service. Nothing for it exists yet.

---

## 12. External services and integrations

| Service | Used by | Purpose | If it is down |
| --- | --- | --- | --- |
| `media.skintrix360.ai` (Cloudflare R2) | `src/lib/media.ts`, `index.html` preconnect | Hero background film `Model_02.mp4`, download-section MP4 fallback `skintrix-phone-v3.mp4` | Hero shows no film. Download section shows the poster or the WebM only. |
| `images.unsplash.com` | `sections/Consultation.tsx` | Three 96×96 avatar photos | Avatars show initials (SK, AM, LR) |
| Apple App Store / Google Play | `site.ts`, `index.html` | Outbound download links | — |
| Instagram, TikTok, Facebook | `Footer.tsx` | Outbound social links | — |
| Nunito font | bundled from npm | Typeface. No external font CDN. | — |

**Analytics.** The committed code has **no analytics or tag manager**. When this document was
written, the local working copy of `index.html` had an **uncommitted** Google Tag Manager snippet
(a `<head>` script plus a `<noscript>` iframe). If that change is committed and deployed, GTM can
load third-party tags such as analytics, which may need cookie consent (§20).

`src/lib/media.ts` also defines `DETAIL_FILM` (`Model_03.mp4`), but only the retired `DetailsVideo`
section uses it. Its `APP_FILM` slots are all empty. While a slot is empty, the device in that
spot shows a mock screen instead of a video.

---

## 13. Where to change things (content map)

| To change… | Edit |
| --- | --- |
| Page `<title>`, description, social preview, canonical URL, structured data, favicons | `index.html` |
| App Store / Google Play URLs | `src/lib/site.ts` (`SITE`) **and** the JSON-LD in `index.html` |
| Hero headline, lead, button labels, closing message | `src/lib/site.ts` (`HERO`, `HERO_CLOSE`) |
| Hero stage labels and cards | `src/components/sections/Hero.tsx` (`GROUP_LABELS`, `CARD_GROUPS`) |
| Hero background film / download film | `src/lib/media.ts` |
| "What it does" copy | `src/lib/site.ts` (`WHAT`) |
| How it works copy, concern chips, sample chart | `src/components/sections/HowItWorks.tsx` |
| UV sample reading and advice table | `src/components/sections/UvIndex.tsx` (`UV`, `BANDS`) |
| Calendar text and events | `src/components/sections/skin-plan/calendar-data.ts` (`COPY`, `ALLOCATION`, …) |
| Consultation cards | `src/components/sections/Consultation.tsx` |
| Compatibility examples | `src/components/ui/compatibility-verdicts.tsx` |
| Prices, plans, token costs, features, trust row | `src/components/sections/Pricing.tsx` |
| FAQ | `src/components/sections/Faq.tsx` (`DEFAULT_ITEMS`) |
| Download heading / drifting concern cards | `src/components/sections/FitScoreSection.tsx` |
| Social links, footer tagline, copyright, legal links | `src/components/layout/Footer.tsx` |
| Navbar button | `src/components/layout/Navbar.tsx` |
| Privacy Policy text, effective date, contact email | `src/pages/PrivacyPolicy.tsx` |
| Delete-account text, contact email | `src/pages/DeleteAccount.tsx` |
| Section order / adding or removing a section | `Landing` in `src/App.tsx` |
| Colours, type sizes, spacing, keyframes | `src/styles/index.css` |
| Images | `public/` (referenced as `/filename`) |

`site.ts` also exports `NAV_LINKS`, `STEPS`, `JOURNEY`, `PRODUCT`, `REASONS`, `FINAL_CTA` and
`SITE.contactUrl`. **None of these are shown on the live site.** Editing them changes nothing
visible.

---

## 14. Styling and design system

- **Tailwind CSS v4** is imported at the top of `src/styles/index.css` (`@import 'tailwindcss'`),
  and there is no `tailwind.config.js`. Theme values and custom keyframes (`drift-left`,
  `drift-right`, scan animations, …) are declared in CSS with `@theme`. Custom utilities such as
  `shell`, `section-y`, `text-section` and `text-eyebrow` are declared with `@utility`.
- **Design tokens** are CSS variables in `index.css`: text colours (`--text-heading`, `--text-body`,
  `--text-muted`, `--text-accent`), page ground (`--page`, `#F5F6FD`), accent teal, and others.
  Some sections declare their own scoped tokens. For example, `.compat-scope` holds the
  compatibility verdict colours, and the pricing and skin-plan classes are prefixed `pr-` and `sp-`.
- **Type roles** are classes rather than ad-hoc sizes: `.type-h2` (40px section titles), `.type-h3`,
  `.type-card-title`, `.type-body`, `.type-lead`, `.type-small`, `.type-legal`, `.text-section`,
  `.text-statement`, `.text-eyebrow`.
- **Layout helpers:** `.shell` is the page container (max-width 76rem, side padding of 24px rising to
  40px from 768px), `.section-y` sets vertical section padding, and `.section-head` is the centred
  section intro.
- **Breakpoints:** much of the code uses explicit `min-[769px]` / `min-[1025px]` / `max-[768px]`
  variants instead of Tailwind's `md:` / `lg:` (768/1024), so that the "≤ 768" and "≤ 1024" tiers are
  exact.
- **Buttons:** `ui/Button.tsx` renders links (`<a>`) styled as "glossy" buttons, with `primary`,
  `secondary` and `quiet` variants and `md`/`lg` sizes.
- **Accessibility conventions:** sections are `<section aria-labelledby>`, decorative graphics are
  `aria-hidden`, and colour is never the only signal (for example, UV severity also uses words).
  Reduced motion is respected throughout.

---

## 15. Animation and scrolling system

The page scrolls **natively**. There is no smooth-scroll library and no `scroll-behavior: smooth`.
These pieces cooperate:

| Piece | Where | What it does |
| --- | --- | --- |
| Framer Motion `LazyMotion` | `App.tsx` | Must wrap the whole app, or every `whileInView` reveal stays invisible (opacity 0). The code uses the lightweight `m.*` components, and `strict` mode makes it an error to use `motion.*`. |
| Motion presets | `lib/motion.ts` | One easing curve (`EASE`) and one viewport trigger (`VIEWPORT`) for consistent reveals |
| GSAP + ScrollTrigger | `lib/gsap.ts` | The single GSAP instance. `ignoreMobileResize: true` stops phone address-bar changes from re-measuring. Loaded with dynamic `import()`. |
| Hero pin | `Hero.tsx` (`createHeroPin`) | Pins the hero and maps scroll progress to stages 0–4 |
| `requestScrollRefresh()` | `lib/scrollRefresh.ts` | **The only approved way** to re-measure ScrollTrigger. It merges repeated requests and waits until scrolling has been still for 220ms, so the page never changes length under the visitor's finger. |
| `readSvh()` | `lib/scrollRefresh.ts` | Measures `100svh` in pixels, a height that doesn't jump when the address bar hides |
| `useScrollRefresh` | `hooks/useScrollRefresh.ts`, used in `App` | Requests a re-measure after fonts load, after a real resize (width or svh changed), and when the page width changes (for example when a scrollbar appears) |
| `lazySection` | `lib/lazySection.tsx` | Loads a section chunk and requests a re-measure once it mounts |
| `useTextReveal` | `hooks/useTextReveal.ts` | Splits a heading into words and reveals them one by one (hand-written; GSAP SplitText is not installed) |
| `useIdleOffscreenAnimation` | `hooks/useIdleOffscreenAnimation.ts`, used in `App` | Pauses CSS animations in sections that are off screen, to save battery and CPU on phones |

**Rule of thumb:** after anything that changes page height (adding a section, loading content),
call `requestScrollRefresh()`. Never call `ScrollTrigger.refresh()` directly.

---

## 16. Configuration and environment variables

The application reads **no environment variables**: there is no `import.meta.env` or `process.env`
in `src/`, and there are no `.env` files. All configuration is in code (`src/lib/site.ts`,
`src/lib/media.ts`, `index.html`).

| Variable | Used by | Purpose |
| --- | --- | --- |
| `PORT` | `npm start` | Port for the production server. Defaults to `8080`. Railway sets it automatically. |

Build configuration:

- `vite.config.ts`: React and Tailwind plugins, `@` → `src` alias, `build.target: 'es2022'`.
  Only `index.html` is a build entry, so the preview HTML files are not built.
- `tsconfig.app.json`: strict mode, `noUnusedLocals`, `noUnusedParameters`, `@/*` path alias.
- `.oxlintrc.json`: `react/rules-of-hooks` = error, `react/only-export-components` = warn.

If you ever add `VITE_*` variables, Vite copies them **into the public JavaScript** at build time.
Never put secrets in them.

---

## 17. Local setup and commands

**You need** Node.js **22.12.0 or newer** and npm. No accounts, keys or other services are needed.

```bash
git clone https://github.com/everlast-software-development/skintrix-360-website.git
cd skintrix-360-website
npm ci              # install exact versions from package-lock.json
npm run dev         # http://localhost:5173 (Vite's default port)
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server with hot reload. Also serves `/faqchat.html` and `/smartskin.html` (§19). |
| `npm run build` | Type-checks (`tsc -b`), then bundles to `dist/` |
| `npm run preview` | Serves the built `dist/` locally with Vite, to check a production build |
| `npm start` | Production server: `serve -s dist -l tcp://0.0.0.0:${PORT:-8080}` (run `build` first) |
| `npm run lint` | Oxlint |

When this document was written, `npm run build` succeeded and `npm run lint` reported only two
`react/only-export-components` warnings (`lib/lazySection.tsx`, `components/ui/badge.tsx`).

To test the legal pages locally, open `http://localhost:5173/privacy-policy` and `/delete-account`.

---

## 18. Build and deployment

**Build output.** `npm run build` produces `dist/`:

- `dist/index.html`
- `dist/assets/` with hashed JS and CSS chunks: one main bundle, one GSAP chunk, one chunk per lazy
  section and legal page, and the Nunito font files
- everything from `public/`, copied to the root

**Hosting on Railway** (set up in commit `6ffa849`):

1. Railway installs with `npm ci`, so `package-lock.json` must match `package.json`.
2. It builds with `npm run build`.
3. It starts with `npm start` → `serve -s dist -l tcp://0.0.0.0:$PORT`.
   - `-s` sends `index.html` for unknown paths, which makes `/privacy-policy` and
     `/delete-account` work on direct load.
   - `-l tcp://0.0.0.0:…` makes the server reachable from outside the container. Without it,
     `serve` listens only on localhost.
4. Node 22 is pinned with `engines.node` and `.node-version`, because Vite 8 needs Node ≥ 22.12.

`serve` is a normal dependency rather than a dev-dependency because the start command needs it at
runtime.

**Other hosts** (Cloudflare Pages, Netlify, Nginx, …) also work. Publish `dist/` and add a rewrite
of all paths to `/index.html`.

**Media files** are deployed separately. The `.mp4` films live in the `media.skintrix360.ai` R2
bucket and must be uploaded there. Only the WebM film and its poster ship from `public/`.

**Deployment checklist**

1. `npm ci && npm run build` succeeds locally.
2. `npm start`, then check `/`, `/privacy-policy`, `/delete-account` and `/#download`.
3. If you added media, confirm it is reachable on `media.skintrix360.ai`.
4. Push to `main`. Deploys are configured in the Railway dashboard, not in this repo, so confirm
   there which branch Railway deploys.

---

## 19. Debugging aids and dev-only files

| Item | How to use it | Notes |
| --- | --- | --- |
| `?hero-debug` | Open `https://skintrix360.com/?hero-debug` (or the local equivalent) | Shows a badge with width, orientation, reduced-motion state, the hero variant mounted and its scale. Useful on real phones and tablets. |
| `/faqchat.html` | Dev server only | Preview of `FaqChatAnimated`, an older chat-style FAQ that is no longer on the page |
| `/smartskin.html` | Dev server only | Preview of `src/pages/SmartSkinAI.tsx`, a landing page for a **different product** ("SmartSkin AI"). Its own comment says it is unrouted, and its figures are placeholders. |
| `faq3.mjs` | `node faq3.mjs <output-dir>`, with the dev server on port **5175** and Chrome installed | One-off Playwright check of the FAQ section that saves screenshots |
| `shots/` | — | Screenshots from earlier visual checks. Not part of the site. |

---

## 20. Security and privacy

- **Small attack surface.** The site is static: no server code, user input, accounts, cookies or
  stored data.
- **No secrets.** There are no API keys, tokens or `.env` files, and none are needed. Keep it that
  way.
- **Outbound links** that open a new tab use `rel="noopener noreferrer"`.
- **Third parties.** Unsplash images are hot-linked. If the pending Google Tag Manager change
  ships, whoever controls the GTM container can run any script on the site. Before enabling
  tag-based analytics, add a cookie-consent mechanism, given that the Privacy Policy covers
  EEA/UK users.
- **No security headers are configured** in this repo. `serve` sends only its defaults: there is no
  Content-Security-Policy, HSTS or Referrer-Policy. Add them at the host or CDN if needed.
- **`.claude/settings.local.json`** exists locally but is not committed. Keep local tool files out of Git.

---

## 21. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `/privacy-policy` or `/delete-account` returns 404 in production | The host has no SPA fallback. Use `serve -s` or add a rewrite of all paths to `/index.html`. |
| Build fails on the host | Node is older than 22.12. Set Node 22. |
| `npm ci` fails with a lockfile mismatch | `package.json` changed without updating the lockfile. Run `npm install` and commit both files. |
| Server starts but can't be reached in a container | `serve` is listening on localhost. Keep the `-l tcp://0.0.0.0:${PORT}` flag. |
| Sections stay invisible (opacity 0) | `LazyMotion` was removed, or a component uses `motion.*` instead of `m.*`. |
| Footer scrolls normally / reveal effect gone | An ancestor of the footer got `transform`, `filter`, `overflow: hidden`, `will-change`, `contain`, etc. See §7.4. |
| Animations trigger at the wrong scroll position | ScrollTrigger measurements are stale. Call `requestScrollRefresh()` after layout changes. |
| Hero jumps between stages on phones | Something is calling `ScrollTrigger.refresh()` directly or changing page height mid-scroll. Route all refreshes through `requestScrollRefresh()`. |
| Hero film missing | Check that `https://media.skintrix360.ai/Model_02.mp4` loads. |
| White box around the phone in the download section | The browser fell back to the MP4, which has a white background. This is expected. Don't add borders or shadows to the video. |
| `/#section` link lands in the wrong place | The page keeps re-aligning for up to 6 s. Check that the `id` exists (§8 table). |
| Hero shows the wrong layout on a specific device | Open the site with `?hero-debug` on that device (§19). |

---

## 22. Known issues and pending tasks

**Bugs and broken content**

- **Store badge images are missing.** `FitScoreSection` requests `/badges/app-store.svg` and
  `/badges/google-play.svg`, which have never existed in `public/`. Every visit makes two failed
  requests, and the buttons show the icon-and-text fallback instead.
- **Placeholder social links.** Snapchat and X point to `#` and open the current page in a new tab.
- **Drafting notes are visible on the legal pages.** `/delete-account` ends with "This page is
  informational, not legal advice. Have counsel review alongside your Privacy Policy.", and
  `/privacy-policy` ends with "This document is provided as a template … Have qualified counsel
  review the final text …". Both are shown to visitors.
- **The skin-parameter count is inconsistent:** FAQ "15+", Consultation "35+", Privacy Policy "up to
  14 skin indicators", How it works shows 12 chips. Product owners should decide the correct figure.
- **The legal support email** (`CONTACT_EMAIL` in both legal pages) is on a different domain from the
  product. Confirm this is intended.

**Pending or unfinished**

- **Uncommitted Google Tag Manager change** in the local `index.html` (§12).
- **`APP_FILM` video slots are empty** (`lib/media.ts`), so the devices show DOM mock screens.
- **The MP4 fallback film is still on R2**, while the WebM and poster are in `public/`.
- **The repository has moved** on GitHub (§1). Local clones should update their remote with
  `git remote set-url origin <new URL>`.
- **The copyright year** ("© 2026") is hard-coded in `Footer.tsx`.
- **The Pricing buttons only lead to the App Store.** Android visitors have to use the download
  section instead.

**Code health**

- **Unused code.** 36 retired source files remain in `src/` and are not bundled:
  - sections: `GetStarted` (commented out in `App.tsx`), `Audiences`, `Closing`, `Details`,
    `DetailsVideo`, `FaceExplorer`, `Features`, `FinalBanner`, `FinalCta`, `ImageToData`,
    `Parameters`, `Process`, `Proof`, `SkinStory`, `Story`, `Tracking`, `WhySkinTrix`
  - layout: `FixedFooter`
  - UI components: `animated-video-on-scroll`, `container-scroll-context`, `DeviceScreen`,
    `FaqChatAnimated`, `faq-chat-conversation`, `FeatureSpotlight`, `PhoneMockup`,
    `ScrollHighlightText`, `SkinAnalysisPanel`, `SkinVisionStage`, `StoreButton`
  - hooks: `useMagnetic`, `useParallax`
  - all five files in `components/app-screens/`

  Also unused: `sections/_Hero.scrollstage.tsx.bak`, the exported `TabletHero` in `Hero.tsx`, the
  unused `site.ts` exports (§13) and several images in `public/` (§4).
- **Repository clutter:** `shots/` (QA screenshots) and `undefined/` (stray files) are committed.
- **`README.md`** is still the Vite template.
- **No automated tests or CI.** Checks are manual: `npm run build`, `npm run lint` and visual review.
- **Two lint warnings** (`react/only-export-components`).
- **No security headers or Content-Security-Policy** (§20).
