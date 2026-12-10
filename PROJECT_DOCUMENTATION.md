# SkinTrix360 Website: Project Documentation

**The single reference for the `skintrix360.com` marketing website.** It covers what the site is,
how it is built, what every part does, where data goes, and how to run, change and deploy it.

| | |
| --- | --- |
| Repository | `github.com/everlast-software-development/skintrix-360-website` (GitHub redirects the old address `github.com/manarmostafaeverlast/skintrix360.com` here) |
| Live URL | `https://skintrix360.com/` (canonical URL in `index.html`) |
| Documented state | Branch `main`, code as of commit `cb059d8` (the last code change). Later commits only change documentation. |
| Method | Every statement was traced to a file in this repository. Anything that couldn't be verified says **"Not identified in the source code"**. |

---

## Table of contents

- [A. Project Overview](#a-project-overview)
- [B. Project Structure](#b-project-structure)
- [C. Pages & Sections](#c-pages--sections)
- [D. Features & Functionality](#d-features--functionality)
- [E. Forms & Email Configuration](#e-forms--email-configuration)
- [F. Backend & API](#f-backend--api)
- [G. Environment Variables & Configuration](#g-environment-variables--configuration)
- [H. SEO & Performance](#h-seo--performance)
- [I. Security](#i-security)
- [J. Dependencies](#j-dependencies)
- [K. Deployment & Hosting](#k-deployment--hosting)
- [L. Maintenance & Troubleshooting](#l-maintenance--troubleshooting)
- [M. External Services & Integrations](#m-external-services--integrations)
- [N. Implementation Status Summary](#n-implementation-status-summary)

---

## A. Project Overview

### A.1 What the website is

| Item | Details |
| --- | --- |
| Name | **SkinTrix360** (also written "SkinTrix 360" in the copy) |
| Purpose | A marketing and landing site for the SkinTrix360 **mobile app**. It explains the app and sends visitors to the Apple App Store or Google Play. |
| Business type / industry | Consumer health and beauty technology: AI skin analysis (`index.html` JSON-LD: `"applicationCategory": "HealthApplication"`, `"operatingSystem": "iOS, Android"`) |
| Operator | **Alfa Line Digital**, Abu Dhabi, UAE. It is named as data controller and copyright holder in `src/pages/PrivacyPolicy.tsx` and `src/pages/DeleteAccount.tsx`. |
| Target audience | Consumers who want to understand and track their skin. The FAQ also targets dermatologists, aesthetic clinics and other professionals (`src/components/sections/Faq.tsx`), and the Unlimited plan is described as "for power users and clinics" (`Pricing.tsx`). |
| Main objective | App downloads. Every call to action leads to `#download` or straight to an app store. |

### A.2 The website and the app are separate

This repository contains **only the website**. Sign-in, skin scans, payments (the Pricing section
says "Powered by Stripe"), consultations and account deletion all happen **inside the mobile app**.
The app and its server (`app.skintrix360.com`, mentioned in the Privacy Policy text) are not in
this repository. Where the site describes those features, this document records the text only.

### A.3 Feature summary

- A one-page marketing landing page with 10 sections, scroll-driven animation and separate
  phone, tablet and desktop layouts.
- Two legal pages: `/privacy-policy` and `/delete-account`.
- Interactive but **client-only** widgets: a pricing monthly/yearly toggle, an FAQ accordion, and a
  week-calendar day picker.
- Links to the App Store, Google Play and social media profiles, plus `mailto:` links for support.
- **No** forms, backend, API calls, sign-in, analytics (in committed code) or data storage.

### A.4 Technologies (resolved versions from `package-lock.json`)

| Technology | Declared (`package.json`) | Resolved (lock file) |
| --- | --- | --- |
| React / React DOM | `^19.2.8` | 19.2.8 |
| TypeScript | `~6.0.2` | 6.0.3 |
| Vite | `^8.2.0` | 8.2.1 |
| `@vitejs/plugin-react` | `^6.0.4` | 6.0.5 |
| Tailwind CSS / `@tailwindcss/vite` | `^4.3.3` | 4.3.3 |
| Framer Motion | `^13.0.0` | 13.0.0 |
| GSAP (with ScrollTrigger) | `^3.15.0` | 3.15.0 |
| `react-icons` | `^5.7.0` | 5.7.0 |
| `lucide-react` | `^1.33.0` | 1.33.0 |
| `@radix-ui/react-avatar` | `^1.2.6` | 1.2.6 |
| `class-variance-authority` | `^0.7.1` | 0.7.1 |
| `@fontsource-variable/nunito` | `^5.3.0` | 5.3.0 |
| `serve` | `^14.2.6` | 14.2.6 |
| Oxlint | `^1.75.0` | 1.77.0 |
| Node.js | `engines.node: ">=22.12.0"`, `.node-version: 22` | — |

---

## B. Project Structure

### B.1 Folder tree

```
skintrix360.com/
├── index.html                  HTML entry: <title>, meta/OG/Twitter tags, JSON-LD, favicons, scroll-restoration script
├── package.json                Scripts (dev/build/lint/preview/start), dependencies, engines.node
├── package-lock.json           Resolved dependency tree (Railway's `npm ci` requires it to match package.json)
├── vite.config.ts              Vite: React + Tailwind plugins, "@" → ./src alias, build.target es2022
├── tsconfig.json               Project references → tsconfig.app.json, tsconfig.node.json
├── tsconfig.app.json           Compiler options for src/ (strict, bundler resolution, "@/*" paths)
├── tsconfig.node.json          Compiler options for vite.config.ts
├── .oxlintrc.json              Oxlint plugins (react, typescript, oxc) and two rules
├── .node-version               "22", read by hosts and Node version managers
├── .gitignore                  Ignores node_modules, dist, *.local, logs, editor dirs, some shots/ subfolders
├── README.md                   Unmodified Vite template text. Contains nothing project-specific.
├── PROJECT_DOCUMENTATION.md    This document
├── faqchat.html                Dev-only HTML entry → src/faqchat-preview.tsx
├── smartskin.html              Dev-only HTML entry → src/smartskin-preview.tsx
├── faq3.mjs                    One-off Playwright QA script for the FAQ section
├── public/                     Static files copied unchanged to the site root (see B.2)
├── shots/                      Committed QA screenshots and JSON measurements. Not used by the site.
├── undefined/                  Two stray screenshots committed by accident. Not used by the site.
└── src/
    ├── main.tsx                Browser entry: font + CSS import, scroll reset, React root
    ├── App.tsx                 App shell, path-based routing, lazy sections, hash-link alignment
    ├── faqchat-preview.tsx     Dev preview of FaqChatAnimated
    ├── smartskin-preview.tsx   Dev preview of pages/SmartSkinAI
    ├── styles/index.css        Tailwind import, @theme tokens, @utility classes, keyframes, section CSS (~3,000 lines)
    ├── lib/
    │   ├── site.ts             SITE constants (URLs, store links) + hero and "what it does" copy
    │   ├── media.ts            Video/poster URLs (R2 media host + /public)
    │   ├── gsap.ts             Single GSAP instance; registers ScrollTrigger; ignoreMobileResize
    │   ├── scrollRefresh.ts    requestScrollRefresh() (debounced ScrollTrigger.refresh) + readSvh()
    │   ├── lazySection.tsx     React.lazy wrapper for named exports + post-mount re-measure
    │   ├── motion.ts           EASE curve, VIEWPORT, fadeUp/scaleIn/stagger variants
    │   └── cn.ts               className joiner
    ├── hooks/
    │   ├── useScrollRefresh.ts          ScrollTrigger re-measure on fonts/resize/width change
    │   ├── useIdleOffscreenAnimation.ts Pauses CSS animations in off-screen sections
    │   ├── useTextReveal.ts             Word-by-word heading reveal (GSAP)
    │   ├── useMediaQuery.ts             matchMedia hook, correct on first render
    │   ├── useMagnetic.ts               Cursor "magnet" effect (used only by retired code)
    │   └── useParallax.ts               Scroll parallax (unused)
    ├── pages/
    │   ├── PrivacyPolicy.tsx   /privacy-policy
    │   ├── DeleteAccount.tsx   /delete-account
    │   └── SmartSkinAI.tsx     A page for a different product ("SmartSkin AI"). Not routed.
    └── components/
        ├── layout/             Navbar, Footer, Preloader, ScrollProgress, FixedFooter (unused)
        ├── sections/           Landing sections (10 live, 17 retired) + skin-plan/ subfolder
        ├── ui/                 Reusable components (see B.5)
        └── app-screens/        Mock in-phone app screens (unused)
```

### B.2 `public/` assets

| File | Used by (live site) |
| --- | --- |
| `mockup.png` | Hero phone frame (`Hero.tsx`). The Preloader waits for it to decode. |
| `image.jpg` | "What it does" portrait (`WhatItDoes.tsx`) |
| `image-3.webp` | Face in the "Scan" card (`HowItWorks.tsx`) |
| `screen-1.webp`, `screen-2.webp`, `screen3.webp` | Phone fan (`HowItWorks.tsx`) |
| `skin.webp` | Consultation photo card (`Consultation.tsx`) |
| `skintrix-phone-v3.webm`, `skintrix-phone-v3-poster.png` | Download-section film and poster (`lib/media.ts` → `FitScoreSection.tsx`) |
| `favicon-32.png`, `favicon-512.png`, `apple-touch-icon.png` | `index.html` icons |
| `SkinTrix360-logo.webp` | `og:image` / `twitter:image` in `index.html` |
| `SkinTrix360.webp`, `favicon.svg`, `image-1.webp`, `image-2.webp`, `app scan.jpeg`, `backround .webp` | Not referenced by the live site (only by retired code or not at all) |

### B.3 Entry points

| Entry | File | Notes |
| --- | --- | --- |
| Frontend (production) | `index.html` → `src/main.tsx` → `src/App.tsx` | The only Vite build input (no `build.rollupOptions.input` in `vite.config.ts`) |
| Frontend (dev previews) | `faqchat.html`, `smartskin.html` | Served by `npm run dev` only. Not built. |
| Backend | **None.** Production runs the static file server `serve` (`package.json` → `start`). | See F |

### B.4 Routing structure

There is no router library. `src/App.tsx` reads `window.location.pathname` once when the module
loads and strips a trailing slash:

```ts
const ROUTES = {
  '/privacy-policy': PrivacyPolicy,
  '/delete-account': DeleteAccount,
} as const
const Page = ROUTES[path] ?? Landing   // every other path renders the landing page
```

- Every link triggers a full page load. There is no client-side history handling.
- **Server fallback is required:** the host must serve `index.html` for every path. Production uses
  `serve -s` (SPA mode), and the Vite dev server does it automatically.
- Redirects: **none** configured. Unknown paths (for example `/contact`) render the landing page
  with HTTP 200.

### B.5 Component tree (live site)

```
main.tsx
└── App                                   src/App.tsx
    └── LazyMotion (framer-motion)
        ├── <a> Skip to content
        ├── Preloader                     layout/Preloader.tsx → ui/Logo, lib/gsap
        ├── Navbar                        layout/Navbar.tsx → ui/Logo, ui/Button
        ├── ScrollProgress                layout/ScrollProgress.tsx
        ├── <main id="main">
        │   ├── Landing (path "/" or unknown)
        │   │   ├── Hero                  sections/Hero.tsx → ui/Button, hooks/useMediaQuery, lib/media, lib/scrollRefresh, lib/gsap
        │   │   │   └── ScrollHero (≥601px) | SimpleHero (≤600px)
        │   │   ├── WhatItDoes            sections/WhatItDoes.tsx → ui/Reveal
        │   │   ├── HowItWorks            sections/HowItWorks.tsx → ui/Reveal, ui/FeatureTile
        │   │   ├── UvIndex               sections/UvIndex.tsx → ui/FeatureTile
        │   │   ├── SkinPlan  (lazy)      sections/skin-plan/ → PlanFlow, WeekStrip, Agenda
        │   │   ├── Consultation (lazy)   sections/Consultation.tsx → ui/bento-grid, ui/card, ui/badge, ui/avatar, ui/FeatureTile
        │   │   ├── Compatibility (lazy)  sections/Compatibility.tsx → ui/compatibility-verdicts → ui/FeatureTile
        │   │   ├── Pricing (lazy)        sections/Pricing.tsx → ui/FeatureTile
        │   │   ├── Faq (lazy)            sections/Faq.tsx
        │   │   └── FitScoreSection (lazy) sections/FitScoreSection.tsx (StoreBadge defined inside)
        │   ├── PrivacyPolicy (lazy, "/privacy-policy")
        │   └── DeleteAccount (lazy, "/delete-account")
        └── Footer                        layout/Footer.tsx → ui/Logo, ui/FlickeringGrid, hooks/useMediaQuery
```

Most section headings use `hooks/useTextReveal`. `ui/Reveal` and `lib/motion` provide the
Framer Motion fade-ups.

### B.6 Where each component, hook and helper is used

| Module | Used by | Status |
| --- | --- | --- |
| `ui/Button.tsx` | Navbar, Hero (FeatureSpotlight is retired) | Live |
| `ui/Logo.tsx` | Navbar, Footer, Preloader | Live |
| `ui/FeatureTile.tsx` | HowItWorks, UvIndex, Consultation, Pricing, compatibility-verdicts | Live |
| `ui/Reveal.tsx` | WhatItDoes, HowItWorks (plus retired sections) | Live |
| `ui/FlickeringGrid.tsx` | Footer | Live |
| `ui/compatibility-verdicts.tsx` | Compatibility | Live |
| `ui/bento-grid.tsx`, `ui/card.tsx`, `ui/badge.tsx`, `ui/avatar.tsx` | Consultation | Live |
| `ui/FaqChatAnimated.tsx` | `faqchat-preview.tsx` only | Dev preview |
| `ui/FeatureSpotlight.tsx`, `ui/SkinAnalysisPanel.tsx`, `ui/StoreButton.tsx` | Retired sections only | Unused |
| `ui/animated-video-on-scroll.tsx`, `ui/container-scroll-context.ts`, `ui/DeviceScreen.tsx`, `ui/faq-chat-conversation.tsx`, `ui/PhoneMockup.tsx`, `ui/ScrollHighlightText.tsx`, `ui/SkinVisionStage.tsx` | Nothing live | Unused |
| `layout/FixedFooter.tsx` | Nothing | Unused |
| `hooks/useScrollRefresh.ts`, `hooks/useIdleOffscreenAnimation.ts` | App | Live |
| `hooks/useTextReveal.ts` | WhatItDoes, HowItWorks, UvIndex, SkinPlan, Consultation, Pricing, Faq, FitScoreSection | Live |
| `hooks/useMediaQuery.ts` | Hero, Footer | Live |
| `hooks/useMagnetic.ts` | FinalBanner, StoreButton (both retired) | Unused |
| `hooks/useParallax.ts` | Nothing | Unused |
| `lib/site.ts` | Footer, FitScoreSection, Pricing (`SITE`); Hero (`HERO`, `HERO_CLOSE`); WhatItDoes (`WHAT`) | Live (partly; see L.4) |
| `lib/media.ts` | Hero, FitScoreSection | Live |
| `lib/gsap.ts` | Hero, Preloader, useTextReveal, useScrollRefresh, scrollRefresh | Live |
| `lib/scrollRefresh.ts`, `lib/lazySection.tsx`, `lib/motion.ts`, `lib/cn.ts` | Throughout | Live |
| Retired sections (17 files, see L.4) and `components/app-screens/*` | Not imported by `App.tsx` | Unused |

### B.7 State management

There is no global state library and no React context of our own. (`LazyMotion` is a
Framer Motion provider.) All state is local `useState` that resets on reload:

| State | Where |
| --- | --- |
| Navbar "condensed" after 16px of scroll | `Navbar.tsx` |
| Preloader visible / done | `Preloader.tsx` |
| Hero stage (0–4), canvas scale | `Hero.tsx` |
| Selected day and visible week | `skin-plan/SkinPlan.tsx` |
| Monthly vs yearly | `Pricing.tsx` |
| Open FAQ item | `Faq.tsx` |
| UV card "seen" (animation trigger) | `UvIndex.tsx` |
| Footer band height (wordmark size) | `Footer.tsx` |
| Store badge image failed | `FitScoreSection.tsx` (`StoreBadge`) |

Nothing is persisted. There is no `localStorage`, `sessionStorage`, cookies or IndexedDB in `src/`.

---

## C. Pages & Sections

### C.1 Pages

| Route | Component | Purpose | Tab title |
| --- | --- | --- | --- |
| `/` and any unknown path | `Landing` in `src/App.tsx` | Marketing landing page | "SkinTrix360 — Skin Intelligence, Simplified" (`index.html`) |
| `/privacy-policy` (+ trailing slash) | `src/pages/PrivacyPolicy.tsx` | App privacy policy | "Privacy Policy — SkinTrix360" (set in a `useEffect`) |
| `/delete-account` (+ trailing slash) | `src/pages/DeleteAccount.tsx` | How to delete an app account | "Delete your SkinTrix360 account — SkinTrix360" |
| `/faqchat.html` (dev only) | `src/faqchat-preview.tsx` | Preview of an old chat-style FAQ | "SkinTrix 360 — animated FAQ chat" |
| `/smartskin.html` (dev only) | `src/smartskin-preview.tsx` | Preview of an unrelated "SmartSkin AI" page | "SmartSkin AI — preview" |

### C.2 Landing page sections (display order)

| # | Section | Anchor `id` | Loading | File |
| - | --- | --- | --- | --- |
| 1 | Hero | `top` | main bundle | `src/components/sections/Hero.tsx` |
| 2 | What it does | `what` | main bundle | `src/components/sections/WhatItDoes.tsx` |
| 3 | How it works | `how-it-works` | main bundle | `src/components/sections/HowItWorks.tsx` |
| 4 | UV Index | `uv-index` | main bundle | `src/components/sections/UvIndex.tsx` |
| 5 | My Skincare Plan & Calendar | `skin-plan` | lazy chunk | `src/components/sections/skin-plan/` |
| 6 | Professional consultation | `consultation` | lazy chunk | `src/components/sections/Consultation.tsx` |
| 7 | Product compatibility | `compatibility` | lazy chunk | `src/components/sections/Compatibility.tsx` + `src/components/ui/compatibility-verdicts.tsx` |
| 8 | Pricing | `pricing` | lazy chunk | `src/components/sections/Pricing.tsx` |
| 9 | FAQ | `faq` | lazy chunk | `src/components/sections/Faq.tsx` |
| 10 | Fit Score / Download | `download` | lazy chunk | `src/components/sections/FitScoreSection.tsx` |

**All content is hard-coded** in the files listed. No section fetches data.

#### 1. Hero (`#top`)

- **Content.** Headline "AI-powered skin intelligence, / Built around your skin". Lead "See your
  skin in more detail, understand what is changing, and turn every scan into meaningful
  insights." Buttons **Download the App** → `#download` and **Scan your skin** → `#how-it-works`
  ("Scan your skin" only scrolls the page). A phone image (`/mockup.png`) in front of a faint,
  masked background film (`HERO_FILM`).
- **Behaviour.** On screens 601px and wider the section **pins** (GSAP ScrollTrigger), and
  scrolling steps through 5 stages. Each stage takes about half a viewport height of scrolling,
  stages cross-fade in 0.4 s, and scrolling up reverses them:

  | Stage | Label | Cards (title — subtitle) |
  | --- | --- | --- |
  | 0 | — | Headline, lead, two buttons |
  | 1 | Skin Analysis | Skin Type — Oily · Skin Concerns — Pigmentation · Skin Condition — Healthy · Skin Analysis — AI-powered insights |
  | 2 | My Skincare Plan | Morning Routine — Cleanser · Moisturizer · SPF · Evening Routine — Treatment · Moisturizer · Recommended — Personalized products · Your Progress — Skin improvement tracking |
  | 3 | Consultation | AI Skin Insights — Review your results · Doctor Consultation — Connect with a specialist · Your Skin Report — Share your analysis · Treatment Guidance — Professional advice |
  | 4 | — | "Your Skin. Your Progress." + "Track changes over time and understand how your skin evolves with personalized insights." + **Download the App** → `#download` |

- **Layout selection** (`Hero()`):

  | Viewport | Rendered |
  | --- | --- |
  | ≥ 1025px and landscape | `ScrollHero` with the full 1840×1430 design canvas: cards in four corners, connector lines |
  | ≥ 601px, otherwise | `ScrollHero` scaled to fit the content width (portrait tablets, narrow windows) |
  | ≤ 600px | `SimpleHero`: phone layout with a 2×2 card grid under the phone |
  | `prefers-reduced-motion` | Same layout as above, held on stage 0, with no pin |

- **Data source.** `HERO`, `HERO_CLOSE` in `src/lib/site.ts`; `GROUP_LABELS`, `CARD_GROUPS` in
  `Hero.tsx`; `HERO_FILM` in `src/lib/media.ts` (`https://media.skintrix360.ai/Model_02.mp4`).
- `TabletHero` is exported from `Hero.tsx` but nothing uses it.

#### 2. What it does (`#what`)

- **Content.** Portrait `/image.jpg` with two pins, **Texture** and **Hydration**. Heading "Your skin
  tells / a story." Lead "SkinTrix helps you read it. A single photograph reveals patterns the
  eye cannot track — and turns them into a clear picture of your skin health." A
  "SkinTrix**360**" wordmark. Three points: **01 Analyze**, **02 Track**, **03 Understand**, each
  with one sentence.
- **Behaviour.** The image zooms out slightly and the pins fade in as it scrolls through. The
  rule and wordmark animate as the panel arrives. On screens 768px and narrower the photo goes
  under the text, with the pin positions recalculated.
- **Data source.** `WHAT` in `src/lib/site.ts`; `READS` (pin positions) in `WhatItDoes.tsx`.

#### 3. How it works (`#how-it-works`)

- **Content.** Label "How it works". Heading "From one photo to a plan you can follow." Lead "From a
  quick skin scan to personalized insights, get a clearer understanding of your skin and what it
  needs." Three phone screenshots in a fan. Three cards:
  - **01 Scan**: an animated scan of a face (`/image-3.webp`) in an oval, with a sweep line and
    9 scan points.
  - **02 Analyze**: two drifting rows of 12 concern chips (Acne, Pigmentation, Redness, Wrinkles,
    Pores, Skin texture, Hydration, Skin type, Sebum, UV-related damage, Skin aging, Elasticity).
  - **03 Follow Your Progress**: an SVG line chart of **sample** scores (5 Apr → 6 Aug) that draws
    itself.
- **Data source.** `STEPS`, `CONCERNS`, `SCAN_POINTS`, `PROGRESS_SCORES`, local to `HowItWorks.tsx`.

#### 4. UV Index (`#uv-index`)

- **Content.** Label "UV Index · In the app". Heading "Your skin does not live in a lab. Neither
  should your advice." A sample card for **Cairo**: UV **4.4 Moderate**, "Max today: 9.5", a scale
  bar, the advice "SPF 30+ recommended. Seek shade during midday." and the note "Live UV data in
  the app. Cairo shown as an example." A five-row "What the app tells you to wear" list: 0–2 Low
  (No SPF needed) · 3–5 Moderate (SPF 30+, reapply midday) · 6–7 High (SPF 50, hat, shade 11–3) ·
  8–10 Very high (SPF 50+, avoid midday sun) · 11+ Extreme (Stay indoors 11–4). The current band
  is highlighted.
- **Behaviour.** The number fades in and the marker slides to its position once 35% of the card is
  visible (IntersectionObserver).
- **Data source.** The constants `UV` and `BANDS` in `UvIndex.tsx`. The code comment confirms: no
  geolocation, no network request, no clock.

#### 5. My Skincare Plan & Calendar (`#skin-plan`)

- **Content.** Label "My Skincare Plan & Calendar". Heading "One scan becomes your whole week."
  A three-step flow (scan → plan → calendar). A week strip for the **visitor's real current
  week**, with an agenda for the selected day, a hint line, and the note "Example week. Yours is
  generated from your own scan. Not medical advice."
- **Behaviour.** **‹ / ›** change the week. **Today** returns to the current week. Day buttons
  select a day (`aria-pressed`), and ArrowLeft/ArrowRight/Home/End move focus between days. Each
  day shows up to 5 coloured event dots. The agenda shows "N events" plus each event's name, type,
  time and recurrence.
- **Data source.** `src/components/sections/skin-plan/calendar-data.ts`. Events are keyed by
  **weekday** (`getDay()`): every day has a 7:00 AM morning routine and a 9:00 PM evening routine,
  one supplement and one lifestyle reminder. Sun, Tue, Thu and Fri also get one treatment. Date
  formatting is in `skin-plan/week.ts`.

#### 6. Professional consultation (`#consultation`)

- **Content.** Label "Professional consultation". Heading "The AI reads your skin. A professional
  helps you act on it." A bento grid of six cards: "Consultation inside the app"; a photo card
  (`/skin.webp`) "More than AI. Professional care when you need it." with three avatar photos;
  "What you get" (badges: AI-powered, Professional consultation, Unbiased reading); "Small
  changes, big impact on your skin."; "**35+** skin parameters in a single scan" with 8 chips;
  "Explained in plain language". Footnote: "Available to SkinTrix 360 users."
- **Data source.** Local to `Consultation.tsx`. The avatars load from `images.unsplash.com`, with
  initials SK / AM / LR as fallback.

#### 7. Product compatibility (`#compatibility`)

- **Content.** Label "Product Compatibility · In the app". Heading "The same product. Three
  different answers." An explanation. Three input methods (01 Scan the barcode, 02 Upload from
  your library, 03 Type the product name). Three example verdict cards ("Example product · brand
  not shown"):

  | Verdict | Product | Fit | Chips |
  | --- | --- | --- | --- |
  | Good match | Niacinamide 10% + Zinc 1% Serum | 92% fit | Oil control · Pigmentation · Enlarged pores |
  | Use with care | Retinol 0.5% Night Cream | 54% fit | Start twice weekly · Pair with moisturiser · Avoid with acids |
  | Not for you | Denatured Alcohol Toner | 11% fit | Strips the barrier · Increases redness |

- **Behaviour.** The left column is `position: sticky` (top 96px) on screens 1024px and wider.
- **Data source.** `INPUTS`, `VERDICTS` in `src/components/ui/compatibility-verdicts.tsx`.

#### 8. Pricing (`#pricing`)

- **Content.** Label "Subscriptions". Heading "AI-Powered Skin Intelligence Platform." Then
  "Every plan unlocks all features. The only difference is how many tokens you get per month."
  - **Toggle:** Monthly ⇄ Yearly ("Save up to 17%").
  - **Token costs:** AI Skin Analysis 2 · Skincare Plan 4 · Compatibility Check 4 · Expert
    Consultation 3. Note: "Bonus tokens from referrals and promo codes are permanent — they never
    expire or reset."
  - **Plans:**

    | Plan | Monthly | Yearly per month | Billed yearly | Tokens | Button |
    | --- | --- | --- | --- | --- | --- |
    | Free | $0 | $0 | — | 5 tokens / month | Get started free |
    | Plus | $15.00 | $12.42 | $149.00 | 20 tokens / month | Get Plus |
    | Pro ("Most popular") | $49.00 | $41.58 | $499.00 | 65 tokens / month | Get Pro |
    | Unlimited | $199.00 | $166.58 | $1,999.00 | Unlimited tokens | Get Unlimited |

  - **Features on every card:** AI skin analysis with scored concerns · Personalized skincare plan
    generator · Product ingredient compatibility checker · Expert consultation booking · PDF report
    export + shareable link · Progress tracking across scans · Calendar reminders for your
    routine.
  - **Trust row:** Secure payment ("Powered by Stripe. We never see your card details.") · Cancel
    anytime · Instant access · Earn free tokens.
- **Behaviour.** The toggle (`role="switch"`) swaps the prices with a fade. **All four plan
  buttons open the App Store URL in a new tab.** There is no checkout on the website.
- **Data source.** `PRICING`, `PLANS`, `TOKEN_COSTS`, `FEATURES`, `TRUST` in `Pricing.tsx`. Yearly
  figures are stored as written, not calculated.

#### 9. FAQ (`#faq`)

- **Content.** "FAQ" and "Everything you need to know about AI-powered skin intelligence." Five
  questions: What is SkinTrix 360? · How does SkinTrix work? · What can SkinTrix analyze? ("15+
  skin parameters …") · Can I track my skin over time? · Is SkinTrix designed for clinics?
- **Behaviour.** An accordion: one item open at a time, the `+` icon rotates to `×`, and the panel
  animates `grid-template-rows`.
- **Data source.** `DEFAULT_ITEMS` in `Faq.tsx`. The component also accepts an `items` prop.

#### 10. Fit Score / Download (`#download`)

- **Content.** A phone film, two rows of drifting concern cards, the heading "Check cosmetics' fit
  with no brand affiliation", and **App Store** and **Google Play** buttons.
- **Behaviour.** The video plays only while 15% or more of the section is visible, and stays
  paused with reduced motion. It plays the WebM, which has a transparent background, or falls back
  to an MP4 hosted on R2, which has a white background. The store buttons try `/badges/*.svg`
  images; **those files do not exist**, so they show an icon-and-text fallback (see L.4).
- **Data source.** `DEFAULT_ITEMS` in `FitScoreSection.tsx`; `FIT_FILM_WEBM`, `FIT_FILM_MP4`,
  `FIT_POSTER` in `lib/media.ts`; store URLs from `SITE`.

### C.3 Legal pages

**`/privacy-policy`** (`src/pages/PrivacyPolicy.tsx`). Effective date "11 May 2026" (`EFFECTIVE_DATE`).
It has 14 numbered sections: Who this applies to · Data controller & contact · Information we
collect · Face Data & AI Processing · How we use your information · Legal bases (EEA/UK/Switzerland) ·
How we share information · Retention · Your rights & choices · U.S. state privacy rights ·
International transfers · Security · Changes to this policy · Contact. It describes the **app's**
processing: Firebase/Google/Apple sign-in, facial images sent to OpenAI, optional location, and
the API at `app.skintrix360.com`. None of this runs on the website.

**`/delete-account`** (`src/pages/DeleteAccount.tsx`). "Last updated: 28 April 2026". It is
instructions only, with **no form or button that deletes anything**. It covers a 15-day grace
period, the in-app steps (Profile → Delete account → confirm with display name or email → email
confirmation), an email-support fallback with identity verification, what is deleted or kept, and
a link to the Privacy Policy.

Both pages use the `.legal-doc` styles in `index.css`: left-aligned text, a 760px measure, and the
same navbar and footer as the landing page.

### C.4 Shared components

| Component | File | Used on | Description |
| --- | --- | --- | --- |
| Skip link | `App.tsx` | All pages | "Skip to content" → `#main`, visible on keyboard focus |
| Preloader | `layout/Preloader.tsx` | All pages (first paint) | Logo curtain. It waits for `/mockup.png`, fonts and a 500ms minimum, and always lifts after 5 s. Locks scroll and announces "Loading SkinTrix360". |
| Navbar | `layout/Navbar.tsx` | All pages | Fixed, 72px tall, turns into blurred glass after 16px of scroll. Logo (`#` on `/`, `/` elsewhere) and a **Get Started** button (`#download` on `/`, `/#download` elsewhere). No menu: the same bar is used at every screen size. |
| ScrollProgress | `layout/ScrollProgress.tsx` | All pages | A 2px gradient bar at the top that follows scroll progress |
| Footer | `layout/Footer.tsx` | All pages | Logo, a wave-animated tagline "AI-powered skin intelligence. No brand affiliation, ever.", 5 social links, "© 2026 SkinTrix360. All rights reserved.", Delete account and Privacy Policy links, and a canvas "SKINTRIX 360" flickering wordmark |
| Modals / dialogs | — | — | **Not identified in the source code** (none exist) |

**How the footer reveal works.** `<footer>` reserves `--footer-h` of space, set on itself as
`min(760px, 88svh)`, or 820px from 769px wide and 880px from 1025px. It clips itself with
`clip-path`, and its content is a `position: fixed` layer at the bottom of the viewport. As the
last section scrolls away, the footer appears to be uncovered. This breaks if **any ancestor**
gets `transform`, `filter`, `perspective`, `backdrop-filter`, `will-change`, `contain`,
`overflow: hidden` or `overflow-x: clip` (documented in `App.tsx`).

---

## D. Features & Functionality

| Feature | Status | How it works / where |
| --- | --- | --- |
| Path routing (3 routes + fallback to landing) | Implemented | `App.tsx` `ROUTES` |
| Anchor navigation (`#download`, `#how-it-works`) | Implemented | Native fragments. On load, `App.tsx` re-aligns to the hash whenever page height changes, for up to 6 s or until the user interacts. Navbar and legal pages use `/#download`. |
| Desktop / tablet / mobile navigation | Implemented (minimal) | The same Logo + Get Started bar at every screen size. A mobile menu or hamburger is **not implemented** because there are no other nav items. |
| Responsive layouts | Implemented | Breakpoints 601 / 769 / 1025 / 1281px. The hero has separate desktop, tablet-fit and phone compositions. |
| Forms / input validation | Not implemented | No `<form>`, `<textarea>` or `<select>` in `src/`. The only `<input>` is a range slider in the retired, unrendered `Tracking.tsx`. |
| Search / filters | Not implemented | — |
| Pricing monthly/yearly toggle | Implemented | `Pricing.tsx` local state |
| FAQ accordion | Implemented | `Faq.tsx` |
| Calendar week browsing / day selection | Implemented | `skin-plan/` |
| Authentication / user management | Not implemented (website) | Exists only in the mobile app, per the legal copy |
| API integrations | Not implemented | No `fetch`, XHR, axios or WebSocket in `src/` |
| Payments | Not implemented (website) | Pricing buttons link to the App Store |
| App download links | Implemented | `SITE.appStoreUrl`, `SITE.playStoreUrl` |
| Store badge images | Partially implemented | The images are missing, and a text fallback renders (`FitScoreSection.tsx`) |
| Social links | Partially implemented | Instagram, TikTok and Facebook are live. Snapchat and X are `#`. |
| App-capture videos in devices | Not implemented | `APP_FILM` entries in `lib/media.ts` are empty strings |
| Scroll-pinned hero storytelling | Implemented | GSAP ScrollTrigger, `Hero.tsx` |
| Word-by-word heading reveals | Implemented | `hooks/useTextReveal.ts` |
| Fade/slide reveals, phone fan, chart drawing | Implemented | Framer Motion (`lib/motion.ts`, `ui/Reveal.tsx`) |
| Marquees, scan sweep, wave tagline, flickering wordmark | Implemented | CSS keyframes in `index.css`; canvas in `ui/FlickeringGrid.tsx` |
| Footer reveal | Implemented | `layout/Footer.tsx` |
| Off-screen animation pausing | Implemented | `hooks/useIdleOffscreenAnimation.ts` |
| Reduced-motion support | Implemented | `prefers-reduced-motion` checks in Hero, Preloader, Pricing, HowItWorks, UvIndex, FitScoreSection, ScrollProgress, WhatItDoes; `motion-reduce:` classes |
| Accessibility | Implemented | Skip link, `<section aria-labelledby>`, real `<button>`s with `aria-expanded` / `aria-pressed` / `role="switch"`, `inert` closed FAQ panels, keyboard navigation in the week strip, `aria-live` agenda and preloader, decorative elements `aria-hidden`, information never conveyed by colour alone |
| `?hero-debug` on-device readout | Implemented | `Hero.tsx` (`HERO_DEBUG`) |
| Analytics / tracking | Not implemented (committed) | See H.5 for the uncommitted GTM change |
| Cookie consent | Not implemented | — |
| Internationalisation | Not implemented | English only (`<html lang="en">`) |

---

## E. Forms & Email Configuration

### E.1 Result of the form audit

**The website has no forms.** These searches over `src/`, `index.html` and the preview HTML files
found nothing:

| Searched for | Found |
| --- | --- |
| `<form`, `onSubmit`, `<textarea`, `<select` | 0 |
| `<input` | 1. It is a `type="range"` comparison slider in the **retired** `src/components/sections/Tracking.tsx`, which is not rendered and submits nothing. |
| `fetch(`, `XMLHttpRequest`, `axios`, `navigator.sendBeacon` | 0 |
| `import.meta.env`, `process.env` | 0 |
| Email/SMTP libraries (nodemailer, EmailJS, SendGrid, Resend, Formspree, …) in `package.json` | 0 |
| CAPTCHA or honeypot code | 0 |

So for every item this specification asks about (fields, client/server validation, endpoint,
storage, SMTP provider, From/To/Reply-To/CC/BCC, subject, template, confirmation email, spam
protection, status codes, env vars), the answer is the same: **Not identified in the source code,
because no form exists.**

- **Backend endpoints not used by any form:** none. There are no backend endpoints (see F).
- **Forms that do not reach a backend:** none, because there are no forms.

### E.2 Email contact (the only "email" feature)

The two legal pages each contain `mailto:` links built from a constant at the top of the file:

| File | Constant | Recipient | Where it appears |
| --- | --- | --- | --- |
| `src/pages/PrivacyPolicy.tsx` | `CONTACT_EMAIL` | `info@alfalinedigital.com` | "Data controller & contact", "Your rights & choices", "U.S. state privacy rights", "Contact" |
| `src/pages/DeleteAccount.tsx` | `CONTACT_EMAIL` | `info@alfalinedigital.com` | "If you cannot access the App" |

No subject, body, CC or BCC is pre-filled (the link is a bare `mailto:<address>`).

**Flow:**

```
Visitor clicks the address
   │
   ▼
Browser handles the mailto: URL ──► Opens the visitor's default email app with To = CONTACT_EMAIL
   │                                (if no email app is configured, the OS shows its own prompt or nothing happens)
   ▼
Visitor writes and sends the email from their own account
   │
   ▼
Delivered by the visitor's mail provider. The website and its server are not involved and log nothing.
```

### E.3 Account deletion (not a form)

`/delete-account` only **describes** the in-app deletion flow and the email fallback. The website
submits nothing.

---

## F. Backend & API

**This project is frontend-only.**

| Item | Finding |
| --- | --- |
| Server code | **None.** No `server.js`, Express/Fastify/Next API routes or serverless functions. The Railway commit (`6ffa849`) says so explicitly: "a static Vite SPA with no server.js". |
| Production process | `serve -s dist -l tcp://0.0.0.0:${PORT:-8080}`, a third-party static file server (`serve` 14.2.6) with SPA fallback |
| Middleware | Only `serve`'s built-in behaviour. There is no project middleware. |
| Endpoints | **None.** Every path returns a static file, or `index.html` via the SPA fallback. |
| Database / models | **None** |
| Email / notification services | **None** |
| External APIs called | **None** |

The app's own backend (`app.skintrix360.com`, which the Privacy Policy mentions) is **not part of
this repository**.

---

## G. Environment Variables & Configuration

### G.1 Environment variables

| Variable | Used in | Purpose | Required | Default | Example |
| --- | --- | --- | --- | --- | --- |
| `PORT` | `package.json` → `start` script (shell expansion `${PORT:-8080}`) | Port for the production static server | No | `8080` | `PORT=8080` |

That is the only variable. `src/` contains no `import.meta.env` or `process.env`, and the
repository has no `.env` files or config loader. **No variables end up in the frontend bundle.**
If you add any in the future, note that Vite inlines every `VITE_*` variable into public
JavaScript, so they must never contain secrets.

### G.2 Hard-coded configuration (edit in code)

| Setting | File |
| --- | --- |
| Site name, canonical URL, App Store / Google Play URLs, privacy route, `contactUrl` (unused) | `src/lib/site.ts` (`SITE`) |
| Video URLs (hero film, download film, poster) | `src/lib/media.ts` |
| Support email | `CONTACT_EMAIL` in `src/pages/PrivacyPolicy.tsx` and `src/pages/DeleteAccount.tsx` |
| Social URLs | `SOCIALS` in `src/components/layout/Footer.tsx` |
| SEO tags, JSON-LD, favicons | `index.html` |

### G.3 Configuration files

| File | Controls |
| --- | --- |
| `package.json` | Scripts, dependencies, `engines.node >= 22.12.0`, `"type": "module"` |
| `package-lock.json` | Exact versions used by `npm ci` |
| `vite.config.ts` | Plugins `react()` and `tailwindcss()`; alias `@` → `./src`; `build.target: 'es2022'` |
| `tsconfig.json` | Project references only |
| `tsconfig.app.json` | `src/` compile: ES2023, strict, `noUnusedLocals/Parameters`, `erasableSyntaxOnly`, bundler resolution, `@/*` paths, `noEmit` |
| `tsconfig.node.json` | Type-checks `vite.config.ts` |
| `.oxlintrc.json` | Plugins `react`, `typescript`, `oxc`; `react/rules-of-hooks: error`; `react/only-export-components: warn` |
| `.node-version` | `22` |
| `.gitignore` | Ignored paths (it does **not** list `.env`; see I) |
| `src/styles/index.css` | Tailwind v4 configuration (`@theme`, `@utility`); there is no `tailwind.config.js` |

---

## H. SEO & Performance

### H.1 Titles and descriptions

| Page | `<title>` | Meta description |
| --- | --- | --- |
| `/` | SkinTrix360 — Skin Intelligence, Simplified | "AI-powered skin analysis that helps you understand your skin and track its changes over time. Scan with your phone and see how your skin changes." |
| `/privacy-policy` | Privacy Policy — SkinTrix360 (set by JavaScript) | Same as `/` (not changed per page) |
| `/delete-account` | Delete your SkinTrix360 account — SkinTrix360 (set by JavaScript) | Same as `/` (not changed per page) |

The HTML is the same for every route, so crawlers that don't run JavaScript see the landing title
and description, and the canonical `https://skintrix360.com/`, on the legal pages too.

### H.2 Open Graph and social cards (`index.html`)

`og:type=website`, `og:site_name`, `og:url`, `og:title`, `og:description`,
`og:image=https://skintrix360.com/SkinTrix360-logo.webp` (800×237), `og:locale=en`;
`twitter:card=summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image`.

### H.3 Sitemap and robots.txt

**Neither exists.** There is no `sitemap.xml` or `robots.txt` in `public/` or anywhere else in the
repository. Because of the SPA fallback, requesting either file returns `index.html`.

### H.4 Structured data

There is one JSON-LD block in `index.html`: `@type: SoftwareApplication`, with name,
`applicationCategory: HealthApplication`, `operatingSystem: "iOS, Android"`, description, `url`,
and `downloadUrl` (the App Store and Google Play URLs).

### H.5 Analytics and tracking

- **Committed code: none.**
- **Uncommitted local change:** when this document was written, the working copy of `index.html`
  contained a Google Tag Manager container snippet (a `<head>` script plus a `<noscript>` iframe).
  It is not committed and not part of this documentation's commit. If it ships, it will load
  whatever tags the GTM container defines.

### H.6 Performance techniques

| Technique | Where |
| --- | --- |
| Code splitting: six sections plus both legal pages are separate chunks, requested immediately in parallel with the first paint | `lib/lazySection.tsx`, `App.tsx` |
| GSAP loaded with dynamic `import()` (its own chunk) | `lib/scrollRefresh.ts`, `Hero.tsx`, hooks |
| `LazyMotion` with `domAnimation` features only | `App.tsx` |
| Self-hosted variable font (no third-party font request) | `main.tsx` |
| WebP images, `loading="lazy"`, `decoding="async"` | sections |
| Videos: `preload="metadata"`, play only when visible | `FitScoreSection.tsx` |
| `preconnect` to the media host | `index.html` |
| Off-screen CSS animations paused | `hooks/useIdleOffscreenAnimation.ts` |
| Debounced ScrollTrigger re-measure, deferred until scrolling stops | `lib/scrollRefresh.ts` |
| Hashed asset file names (cache-busting) | Vite build |
| Cache-control headers | **Not identified in the source code** (`serve` defaults) |

---

## I. Security

| Area | Finding |
| --- | --- |
| Input validation / sanitisation | Not applicable: there is no user input. No `dangerouslySetInnerHTML` in `src/`. |
| API protection, rate limiting, CORS | Not applicable: there is no API. |
| Authentication / authorization | None on the website |
| Security headers / CSP | **Not identified in the source code.** `serve` sends its defaults, and there is no CSP, HSTS or Referrer-Policy configuration. |
| Secrets | The scan of all tracked files found **no** API keys, passwords, tokens or private keys. There are no `.env` files. |
| Personal data in the repo | None found. `shots/` holds UI screenshots and layout measurements. Untracked local file `.claude/settings.local.json` (tool settings) exists but is not committed. |
| External links | New-tab links use `rel="noopener noreferrer"` |

**Concerns**

1. **`.gitignore` does not exclude `.env`.** It ignores `*.local` but not `.env`. If secrets are ever
   added, add `.env` to `.gitignore` first.
2. **Third-party content:** the Unsplash avatars are hot-linked, and they reveal visitor IPs to
   Unsplash.
3. **Pending GTM change:** this would allow arbitrary third-party scripts. Pair it with a cookie
   consent mechanism, since the Privacy Policy addresses EEA/UK users, and consider a CSP.
4. **No security headers.** Configure them at the host or CDN.

---

## J. Dependencies

### J.1 Runtime dependencies

| Package | Used for in this project |
| --- | --- |
| `react`, `react-dom` | All UI rendering (`main.tsx`) |
| `framer-motion` | `m.*` reveals, `useScroll`/`useSpring`/`useTransform` (WhatItDoes, ScrollProgress, Hero), `AnimatePresence` (pricing numbers) |
| `gsap` | ScrollTrigger hero pin, word reveals, preloader pulse |
| `tailwindcss`, `@tailwindcss/vite` | Utility CSS and the Vite integration |
| `react-icons` | Lucide (`lu`) and Font Awesome (`fa`, `fa6`) icons: store badges, social icons, section icons |
| `lucide-react` | Icons in `Consultation.tsx` (and the unrouted `SmartSkinAI.tsx`) |
| `@radix-ui/react-avatar` | Avatars with fallback (`ui/avatar.tsx`) |
| `class-variance-authority` | Variants in `ui/badge.tsx` |
| `@fontsource-variable/nunito` | Self-hosted Nunito variable font |
| `serve` | Production static server (`npm start`) |

### J.2 Development dependencies

| Package | Used for |
| --- | --- |
| `typescript`, `@types/react`, `@types/react-dom`, `@types/node` | Type checking (`tsc -b` in `build`) |
| `vite`, `@vitejs/plugin-react` | Dev server and bundler |
| `oxlint` | Linter (`npm run lint`) |
| `playwright-core` | `faq3.mjs` and screenshot QA scripts |
| `qrcode` | **Not identified in the source code.** No file imports it. |

There is no formatter configuration (no Prettier or Biome config), **no test framework**, and **no
CI**.

---

## K. Deployment & Hosting

### K.1 Commands

| Command | Runs | Effect |
| --- | --- | --- |
| `npm ci` | — | Installs exact versions from `package-lock.json` |
| `npm run dev` | `vite` | Dev server with HMR (default `http://localhost:5173`) |
| `npm run build` | `tsc -b && vite build` | Type-checks, then writes `dist/` |
| `npm run preview` | `vite preview` | Serves `dist/` locally |
| `npm start` | `serve -s dist -l tcp://0.0.0.0:${PORT:-8080}` | Production static server with SPA fallback, listening on all interfaces |
| `npm run lint` | `oxlint` | Lint |

When this document was written, `npm run build` passed and `npm run lint` reported two
`react/only-export-components` warnings and no errors.

### K.2 Hosting platform

**Railway**, verified from git history. Commit `6ffa849` ("Add a Railway start command and pin the
Node version") added the `start` script and `.node-version` for "a new Railway service". It
explains that `-s` is needed so `/privacy-policy` and `/delete-account` don't return 404, and that
`-l tcp://0.0.0.0` is needed because `serve` otherwise binds to localhost. `.gitignore` also lists
`shots/railway/`. There is no Railway config file (`railway.json` / `nixpacks.toml`), so service
settings live in the Railway dashboard. Which branch auto-deploys is **not identified in the
source code**.

**Media hosting:** `media.skintrix360.ai`, a custom domain for Cloudflare R2 (commit `cb059d8`
switched to it from a public `r2.dev` bucket URL). It serves `Model_02.mp4` and
`skintrix-phone-v3.mp4`. Uploading to R2 is done outside this repository.

### K.3 Production requirements

- Node.js ≥ 22.12.0
- An SPA fallback (every path → `index.html`)
- The media host reachable over HTTPS
- No environment variables are needed beyond an optional `PORT`

### K.4 Deployment checklist

1. `git status`: commit only what you intend to ship.
2. `npm ci && npm run build` succeeds locally.
3. `npm start`, then open `/`, `/privacy-policy`, `/delete-account`, `/#download`, and an unknown
   path.
4. Check the hero on a desktop, a portrait tablet and a phone. Use `?hero-debug` on real devices.
5. New media: upload it to R2 and confirm the URL loads.
6. Push to the branch Railway deploys (check the Railway dashboard).

---

## L. Maintenance & Troubleshooting

### L.1 Common commands

```bash
npm ci                 # install
npm run dev            # develop at http://localhost:5173
npm run lint           # lint
npm run build          # type-check + production build
npm start              # serve dist/ like production (PORT optional)
```

### L.2 Where to make common changes

| Change | File |
| --- | --- |
| Hero headline, lead, button labels, closing text | `src/lib/site.ts` (`HERO`, `HERO_CLOSE`) |
| Hero stage cards | `src/components/sections/Hero.tsx` (`GROUP_LABELS`, `CARD_GROUPS`) |
| "What it does" text | `src/lib/site.ts` (`WHAT`) |
| How it works text / chips / chart | `src/components/sections/HowItWorks.tsx` |
| UV example | `src/components/sections/UvIndex.tsx` (`UV`, `BANDS`) |
| Calendar events and text | `src/components/sections/skin-plan/calendar-data.ts` |
| Consultation text | `src/components/sections/Consultation.tsx` |
| Compatibility examples | `src/components/ui/compatibility-verdicts.tsx` |
| **Prices**, plans, token costs, features | `src/components/sections/Pricing.tsx` (`PRICING`, `PLANS`, `TOKEN_COSTS`, `FEATURES`) |
| FAQ | `src/components/sections/Faq.tsx` (`DEFAULT_ITEMS`) |
| Download heading / drifting cards | `src/components/sections/FitScoreSection.tsx` |
| **Store links** | `src/lib/site.ts` (`SITE`) **and** JSON-LD `downloadUrl` in `index.html` |
| **Contact email** | `CONTACT_EMAIL` in both files in `src/pages/` |
| **Social links**, footer text, copyright year | `src/components/layout/Footer.tsx` |
| Videos | `src/lib/media.ts` (+ upload to R2) |
| Images | `public/` (reference as `/file.ext`) |
| Colours, fonts, spacing, type scale | `src/styles/index.css` |
| SEO / social preview | `index.html` |
| Section order | `Landing` in `src/App.tsx` |

### L.3 How to extend

- **New page:** create `src/pages/NewPage.tsx` exporting `function NewPage()`. Add
  `const NewPage = lazySection(() => import('@/pages/NewPage'), 'NewPage')` and a `ROUTES` entry
  in `App.tsx`. Set `document.title` in a `useEffect`, as `PrivacyPolicy.tsx` does. The host's SPA
  fallback already serves the path.
- **New section:** create `src/components/sections/NewSection.tsx` with a named export and a
  `<section id="…" aria-labelledby="…">`. Add it to `Landing` in `App.tsx`, eagerly or through
  `lazySection`. If it changes page height after mount, call `requestScrollRefresh()`, never
  `ScrollTrigger.refresh()`. Don't add `transform`, `filter`, `overflow: hidden`, etc. to
  ancestors of the footer.
- **New component:** put it in `src/components/ui/`, use the `@/` import alias, and reuse
  `lib/motion.ts` presets and the `.type-*` classes.
- **New API endpoint / form:** there is no backend. You would need a server or a third-party form
  service, plus an `.env` entry in `.gitignore` for any secret, and a CSP / consent review.

### L.4 Known limitations, inconsistencies and unused code

**Defects / content issues**

- **Missing store badge images:** `/badges/app-store.svg` and `/badges/google-play.svg` are
  requested by `FitScoreSection.tsx`, but they have never been in `public/`. This causes 2 failed
  requests per visit, and the text fallback renders.
- **Placeholder social links:** Snapchat and X are `href="#"` with `target="_blank"`, so they open
  the current page in a new tab (commit `3e60557` "for now").
- **Drafting text visible on the legal pages:** `/delete-account` shows "This page is informational,
  not legal advice. Have counsel review alongside your Privacy Policy."; `/privacy-policy` shows
  "This document is provided as a template … Have qualified counsel review the final text …".
- **Inconsistent skin-parameter count:** FAQ "15+", Consultation "35+", Privacy Policy "up to 14
  skin indicators", How it works shows 12 chips.
- **Pricing CTAs are App Store-only.** There is no Google Play option in that section.
- **Legal pages share the landing page's meta description and canonical URL** (see H.1).
- **The support email domain** differs from the product domain. Confirm this is intended.

**Incomplete features**

- `APP_FILM` video slots are empty (`lib/media.ts`).
- The MP4 fallback is still on R2, while the WebM is in `public/`.
- The copyright year is hard-coded.
- No sitemap, robots.txt, analytics (committed), consent, tests or CI.

**Documentation vs code**

- `README.md` is the generic Vite template and describes nothing about this site. Follow the code
  and this document instead.
- `SITE.contactUrl` (`https://skintrix360.com/contact`) is defined, but no page uses it and no
  `/contact` route exists (it would render the landing page).

**Unused code** (not bundled):

- 17 retired sections: `GetStarted` (commented out in `App.tsx`), `Audiences`, `Closing`, `Details`,
  `DetailsVideo`, `FaceExplorer`, `Features`, `FinalBanner`, `FinalCta`, `ImageToData`, `Parameters`,
  `Process`, `Proof`, `SkinStory`, `Story`, `Tracking`, `WhySkinTrix`.
- 11 UI components (B.6), `layout/FixedFooter.tsx`, `hooks/useMagnetic.ts`, `hooks/useParallax.ts`,
  and 5 files in `components/app-screens/`.
- `sections/_Hero.scrollstage.tsx.bak`, the exported `TabletHero`, and `pages/SmartSkinAI.tsx` (a
  different product).
- `site.ts` exports `NAV_LINKS`, `STEPS`, `JOURNEY`, `PRODUCT`, `REASONS`, `FINAL_CTA`, and
  `media.ts` `DETAIL_FILM`. These are only used by retired code or nothing.
- Unused images in `public/` (B.2). The `qrcode` dev-dependency is unused.
- Repository clutter: `shots/`, `undefined/`.

### L.5 Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/privacy-policy` or `/delete-account` returns 404 in production | No SPA fallback | Use `serve -s` or a host rewrite to `/index.html` |
| Build fails on the host | Node < 22.12 | Use Node 22 (`.node-version`) |
| `npm ci` fails | Lockfile doesn't match `package.json` | `npm install`, then commit both files |
| Server unreachable in a container | `serve` bound to localhost | Keep `-l tcp://0.0.0.0:${PORT}` |
| Sections stay invisible | `LazyMotion` removed, or `motion.*` used under `strict` | Keep `LazyMotion` and use `m.*` |
| Footer reveal broken | An ancestor got `transform`, `filter`, `overflow: hidden`, `will-change`, `contain`, … | Remove the property (C.4) |
| Scroll animations fire at the wrong place | Stale ScrollTrigger measurements | Call `requestScrollRefresh()` after layout changes |
| Hero jumps stages on phones | Direct `ScrollTrigger.refresh()` or page height changing mid-scroll | Route refreshes through `requestScrollRefresh()` |
| Hero shows the wrong layout on a device | Width, orientation or reduced-motion setting | Open with `?hero-debug` on that device |
| No hero film | Media host unreachable | Check `https://media.skintrix360.ai/Model_02.mp4` |
| White box around the download film | MP4 fallback (no alpha channel) | Expected. Don't add borders or shadows to the video. |
| `/#section` lands in the wrong place | Page still assembling | It re-aligns for up to 6 s. Check the `id` (C.2). |
| Store buttons show text instead of badges | `/badges/*.svg` missing | Add the SVGs to `public/badges/` |

---

## M. External Services & Integrations

| Service | Purpose | Integrated in | Configuration | Needed for the site to work? |
| --- | --- | --- | --- | --- |
| Cloudflare R2 (`media.skintrix360.ai`) | Hosts the hero film and the MP4 download film | `src/lib/media.ts`; `preconnect` in `index.html` | Upload files to the bucket. URLs are hard-coded. | No. The page works without them, but the hero film and the fallback video are missing. |
| Unsplash (`images.unsplash.com`) | 3 avatar photos | `src/components/sections/Consultation.tsx` (`unsplashFace`) | None | No (initials fallback) |
| Apple App Store | Download link (Pricing, download section, JSON-LD) | `src/lib/site.ts`, `index.html` | URL in `SITE.appStoreUrl` | Yes, for the site's goal |
| Google Play | Download link (download section, JSON-LD) | `src/lib/site.ts`, `index.html` | URL in `SITE.playStoreUrl` | Yes, for the site's goal |
| Instagram, TikTok, Facebook | Social profile links | `src/components/layout/Footer.tsx` | URLs in `SOCIALS` | No |
| Snapchat, X | Placeholders (`#`) | `src/components/layout/Footer.tsx` | URLs not set | No |
| Email (visitor's mail client) | Support contact via `mailto:` | `src/pages/PrivacyPolicy.tsx`, `src/pages/DeleteAccount.tsx` | `CONTACT_EMAIL` | No |
| Railway | Hosting | `package.json` `start`, `.node-version` (commit `6ffa849`) | Railway dashboard | Yes (current host) |
| npm / Fontsource (build time) | Nunito font files bundled into `dist/` | `src/main.tsx` | None | Yes at build time; no runtime request |
| Google Tag Manager | Tag loading | **Uncommitted** local `index.html` change only | GTM container | Not part of the committed site |
| Stripe, OpenAI, Firebase | Mentioned in page **text** only (app features) | `Pricing.tsx`, `PrivacyPolicy.tsx` | — | Not integrated in this website |

---

## N. Implementation Status Summary

| Feature | Status |
| --- | --- |
| Landing page with 10 sections | Implemented |
| Privacy Policy page | Implemented |
| Delete-account information page | Implemented |
| Path routing + SPA fallback in production | Implemented |
| Hash-link alignment on load | Implemented |
| Responsive phone / tablet / desktop layouts | Implemented |
| Scroll-pinned hero (5 stages) | Implemented |
| Reveal, marquee, chart, scan and wordmark animations | Implemented |
| Reduced-motion support | Implemented |
| Accessibility features (skip link, ARIA, keyboard) | Implemented |
| Pricing monthly/yearly toggle | Implemented |
| FAQ accordion | Implemented |
| Skincare calendar (example data, real dates) | Implemented |
| UV index (example data) | Implemented (static sample only) |
| App Store / Google Play links | Implemented |
| Store badge images | Partially implemented (images missing, text fallback) |
| Social links | Partially implemented (Snapchat, X placeholders) |
| In-device app videos (`APP_FILM`) | Not implemented |
| SEO meta, Open Graph, Twitter cards, JSON-LD | Implemented (shared by all routes) |
| Per-page meta descriptions / canonicals | Not implemented |
| Sitemap / robots.txt | Not implemented |
| Analytics / tag manager | Not implemented in committed code (GTM pending locally) |
| Cookie consent | Not implemented |
| Forms, validation, spam protection | Not implemented |
| Email sending | Not implemented (`mailto:` links only) |
| Backend / API / database | Not implemented |
| Authentication / user accounts | Not implemented (app only) |
| Payments | Not implemented (app only) |
| Search / filters | Not implemented |
| Internationalisation | Not implemented |
| Security headers / CSP | Not implemented |
| Automated tests / CI | Not implemented |
