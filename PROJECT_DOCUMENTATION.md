# SkinTrix360 Marketing Website — Project Documentation

> Scope: this document describes the code in this repository as of commit `cb059d8`
> ("Serve media from the media.skintrix360.ai R2 subdomain"). Everything below is
> taken from the source. Where something is *not* implemented, it says so.

---

## 1. Project overview

This repository is the public marketing website for **SkinTrix360**, an AI-powered
skin-analysis mobile app for iOS and Android. The site's canonical URL is
`https://skintrix360.com/`.

The site's job is to explain the app and send visitors to the app stores. It is a
**static, client-side-rendered single-page application** built with React, TypeScript and Vite.
It has:

- **No backend** of its own: no server code, database, API routes or serverless functions.
- **No authentication, user accounts or sessions** on the website. Accounts exist only in the
  mobile app, which is not part of this repository.
- **No forms and no data submission.** The only "contact" mechanism is `mailto:` links on the
  legal pages.
- **No runtime network requests made by application code** (no `fetch`, XHR or axios). The browser
  loads static assets, fonts, videos from the media CDN and a few third-party images (see §7).

The site serves three routes:

| Path              | Content                                           |
| ----------------- | ------------------------------------------------- |
| `/`               | The landing page (all marketing sections)         |
| `/privacy-policy` | Privacy Policy (14 numbered sections)             |
| `/delete-account` | Instructions for deleting a SkinTrix360 account   |

Any other path renders the landing page.

---

## 2. Technology stack

| Area               | Technology                                                      | Version (from `package.json`) |
| ------------------ | --------------------------------------------------------------- | ----------------------------- |
| Language           | TypeScript (strict mode)                                        | `~6.0.2`                      |
| UI library         | React + React DOM                                               | `^19.2.8`                     |
| Build tool / dev   | Vite with `@vitejs/plugin-react`                                | `^8.2.0` / `^6.0.4`           |
| Styling            | Tailwind CSS v4 (via `@tailwindcss/vite`) + a large custom CSS file | `^4.3.3`                  |
| Animation          | Framer Motion (`m` components inside `LazyMotion`)              | `^13.0.0`                     |
| Scroll animation   | GSAP + ScrollTrigger                                            | `^3.15.0`                     |
| Icons              | `react-icons`, `lucide-react`                                   | `^5.7.0`, `^1.33.0`           |
| UI primitives      | `@radix-ui/react-avatar`, `class-variance-authority`            | `^1.2.6`, `^0.7.1`            |
| Font               | Nunito Variable, self-hosted via `@fontsource-variable/nunito`  | `^5.3.0`                      |
| Linting            | Oxlint (`react`, `typescript`, `oxc` plugins)                   | `^1.75.0`                     |
| Production server  | `serve` (static file server with SPA fallback)                  | `^14.2.6`                     |
| Dev-only utilities | `playwright-core` (screenshot/QA scripts), `qrcode`             | `^1.62.1`, `^1.5.4`           |
| Runtime            | Node.js `>=22.12.0` (`engines`), `.node-version` pins `22`      | —                             |

There is **no test framework** in the project.

---

## 3. Project structure

```
skintrix360.com/
├── index.html                 # Main HTML entry: SEO/Open Graph/Twitter meta, JSON-LD, favicons
├── faqchat.html               # Dev-only preview entry for the (retired) animated FAQ chat
├── smartskin.html             # Dev-only preview entry for the standalone SmartSkinAI page
├── faq3.mjs                   # Ad-hoc Playwright QA script for the FAQ section (dev only)
├── package.json / package-lock.json
├── vite.config.ts             # React + Tailwind plugins, "@" → ./src alias, es2022 build target
├── tsconfig.json              # Project references → tsconfig.app.json + tsconfig.node.json
├── tsconfig.app.json          # App compiler options (strict, bundler resolution, "@/*" paths)
├── tsconfig.node.json         # Options for vite.config.ts
├── .oxlintrc.json             # Lint rules
├── .node-version              # "22"
├── README.md                  # Unmodified Vite template README (not project-specific)
├── public/                    # Static assets copied as-is to dist/ (images, favicons, Fit Score film)
├── shots/                     # Committed QA screenshots and JSON measurements (not used by the site)
├── undefined/                 # Two stray screenshots committed by accident (not used by the site)
└── src/
    ├── main.tsx               # App bootstrap (font + CSS import, scroll reset, React root)
    ├── App.tsx                # Shell, routing, lazy sections, hash-link alignment
    ├── styles/index.css       # Tailwind import, design tokens, keyframes, section styles (~3,000 lines)
    ├── lib/
    │   ├── site.ts            # Site constants: URLs, store links, nav links, marketing copy
    │   ├── media.ts           # Video/poster URLs (R2 media CDN + /public)
    │   ├── gsap.ts            # Single GSAP instance; registers ScrollTrigger
    │   ├── scrollRefresh.ts   # Debounced ScrollTrigger.refresh() + 100svh measurement
    │   ├── lazySection.tsx    # React.lazy wrapper for named-export sections
    │   ├── motion.ts          # Shared easing, viewport and Framer Motion variants
    │   └── cn.ts              # Minimal className joiner
    ├── hooks/                 # useScrollRefresh, useIdleOffscreenAnimation, useTextReveal,
    │                          # useMediaQuery, useParallax*, useMagnetic*   (* = currently unused)
    ├── pages/
    │   ├── PrivacyPolicy.tsx  # /privacy-policy
    │   ├── DeleteAccount.tsx  # /delete-account
    │   └── SmartSkinAI.tsx    # Standalone page, only reachable via smartskin.html (dev preview)
    ├── components/
    │   ├── layout/            # Navbar, Footer, Preloader, ScrollProgress (+ unused FixedFooter)
    │   ├── sections/          # Landing-page sections (live and retired, see §4.4)
    │   │   └── skin-plan/     # "My Skincare Plan & Calendar" section and its data
    │   ├── ui/                # Reusable pieces (Button, FeatureTile, bento grid, card, badge, …)
    │   └── app-screens/       # In-device app screen mock-ups (currently unused)
    ├── faqchat-preview.tsx    # Entry for faqchat.html
    └── smartskin-preview.tsx  # Entry for smartskin.html
```

Ignored by Git (`.gitignore`): `node_modules`, `dist`, `dist-ssr`, `*.local`, log files,
editor folders and several local screenshot folders under `shots/`.

---

## 4. Frontend architecture

### 4.1 Boot sequence

1. **`index.html`** sets `history.scrollRestoration = 'manual'` in an inline `<head>` script, so a
   reload does not drop the visitor mid-page. It also holds all SEO metadata, the canonical link,
   a `preconnect` to `https://media.skintrix360.ai`, and a `SoftwareApplication` JSON-LD block with
   both store URLs.
2. **`src/main.tsx`** imports the Nunito font and `index.css`, scrolls to `(0, 0)` unless the URL has
   a hash, and mounts `<App />` inside `StrictMode`.
3. **`src/App.tsx`** renders the shared shell: skip link → `Preloader` → `Navbar` →
   `ScrollProgress` → `<main>` (the routed page) → `Footer`, all inside Framer Motion's
   `<LazyMotion features={domAnimation} strict>`.

### 4.2 Routing

There is **no router library**. `App.tsx` reads `window.location.pathname` once at module load,
strips a trailing slash, and looks it up in a `ROUTES` map:

```ts
const ROUTES = {
  '/privacy-policy': PrivacyPolicy,
  '/delete-account': DeleteAccount,
} as const
// anything else → Landing
```

Every link is a full document navigation, so there is no client-side history handling. Each legal
page sets `document.title` in an effect.

**Hosting requirement:** the server must rewrite unknown paths to `index.html` (SPA fallback).
Otherwise a direct load of `/privacy-policy` returns 404. Vite's dev server and the production
`serve -s` command both do this.

**Hash links on load** (for example `/#download` from a legal page's navbar): `App.tsx` re-aligns
the target with `scrollIntoView()` each time the document's height changes, because lazy
sections and the hero's pin spacer keep resizing the page after load. It stops as soon as the
visitor interacts, or after 6 seconds.

### 4.3 Code splitting

`src/lib/lazySection.tsx` wraps `React.lazy` so it can load **named** exports. Sections below the
fold and both legal pages are separate chunks. They are requested as soon as the app renders
(this is a bundle split, not lazy-on-scroll), with a `null` Suspense fallback. Each one requests a
ScrollTrigger re-measure after it mounts.

Eagerly bundled: `Hero`, `WhatItDoes`, `HowItWorks`, `UvIndex`, `Navbar`, `Footer`, `Preloader`, `ScrollProgress`.
Lazy chunks: `SkinPlan`, `Consultation`, `Compatibility`, `Pricing`, `Faq`, `FitScoreSection`,
`PrivacyPolicy`, `DeleteAccount`.

### 4.4 Landing page sections (in render order)

| # | Component (file)                                   | Anchor `id`     | What it shows                                                                                                                           |
| - | -------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | `Hero` (`sections/Hero.tsx`)                       | `top`           | Scroll-pinned, multi-stage hero (GSAP ScrollTrigger) on a fixed 1840×1430 canvas at `md`+. Simplified `SimpleHero` on small screens or with reduced motion. Background film from the media CDN. |
| 2 | `WhatItDoes`                                       | `what`          | "Your skin tells a story": portrait with read-out pins, Analyze / Track / Understand                                                     |
| 3 | `HowItWorks`                                       | `how-it-works`  | Three-phone fan plus Scan → Analyze → Track steps, and a drifting list of skin concerns                                                 |
| 4 | `UvIndex`                                          | `uv-index`      | Sample UV card plus a 5-band SPF "ladder". Uses **static sample data**: no geolocation, network or clock.                               |
| 5 | `SkinPlan` (`sections/skin-plan/`)                 | `skin-plan`     | Week strip and day agenda built from the visitor's **real current week**, with events keyed by weekday (`calendar-data.ts`)              |
| 6 | `Consultation`                                     | `consultation`  | Bento grid presenting in-app expert consultations                                                                                       |
| 7 | `Compatibility` (+ `ui/compatibility-verdicts.tsx`)| `compatibility` | Product skin-compatibility verdict cards with a sticky column                                                                           |
| 8 | `Pricing`                                          | `pricing`       | Monthly/yearly toggle; Free / Plus / Pro / Unlimited plans in USD; token costs per action. All plan CTAs link to the **App Store**.       |
| 9 | `Faq`                                              | `faq`           | Accordion of static questions and answers                                                                                               |
| 10| `FitScoreSection`                                  | `download`      | Closing section: transparent WebM phone film (MP4 fallback) and App Store / Google Play buttons                                         |

The **`Footer`** is a sibling of `<main>`. It shows a "reveal" effect (a `position: fixed` child
revealed as the last section scrolls away), social links and legal links.

**Retired, not deleted.** These files are in `src/` but are **not imported** by the live site:
`GetStarted` (commented out in `App.tsx`), `Audiences`, `Closing`, `Details`, `DetailsVideo`,
`FaceExplorer`, `Features`, `FinalBanner`, `FinalCta`, `ImageToData`, `Parameters`, `Process`,
`Proof`, `SkinStory`, `Story`, `Tracking`, `WhySkinTrix`, `layout/FixedFooter`,
`components/app-screens/*`, the UI components `animated-video-on-scroll`, `DeviceScreen`,
`FaqChatAnimated`, `faq-chat-conversation`, `container-scroll-context`, `FeatureSpotlight`, `PhoneMockup`,
`ScrollHighlightText`, `SkinAnalysisPanel`, `SkinVisionStage` and `StoreButton`, and the hooks
`useMagnetic` and `useParallax`. `sections/_Hero.scrollstage.tsx.bak` is a backup file. Vite
does not bundle any of these.

### 4.5 Content and configuration modules

- **`src/lib/site.ts`** holds the `SITE` constants: site name, URL, App Store URL, Google Play
  URL, `privacyUrl` and `contactUrl`. It also holds `NAV_LINKS` and marketing copy blocks
  (`HERO`, `HERO_CLOSE`, `WHAT`, `STEPS`, `JOURNEY`, `PRODUCT`, `REASONS`, `FINAL_CTA`). Several
  sections also keep their own copy and data locally: Pricing plans, FAQ items, UV bands and
  the calendar events.
- **`src/lib/media.ts`** holds the video URLs:
  - `HERO_FILM`, `DETAIL_FILM`, `FIT_FILM_MP4` are loaded from `https://media.skintrix360.ai/…`.
  - `FIT_FILM_WEBM` and `FIT_POSTER` are served from `/public`.
  - Every `APP_FILM` entry is an empty string. While an entry is empty, the device shows a
    rendered DOM screen instead of a video. `DETAIL_FILM` is only used by the retired
    `DetailsVideo` section.

### 4.6 Styling

- `src/styles/index.css` imports Tailwind v4 and defines the design system: colour and type
  tokens (`--text-*`, `--page`, …), type role classes (`.type-h2`, `.type-body`, …), layout
  helpers (`.shell`, `.section-y`), keyframes (`drift-left`/`drift-right`, …), section-scoped
  token sets (for example `.compat-scope`) and the shared legal-page styles (`.legal-doc`).
- Breakpoints often use explicit `min-[769px]` / `min-[1025px]` variants instead of `md:` / `lg:`.
- **Layout constraint.** No element in the chain from `body` → the shell → `main`/`Footer` may
  have `overflow: hidden`, `transform`, `filter`, `perspective`, `backdrop-filter`, `will-change`
  or `contain`. Any of these breaks the footer reveal, which relies on `position: fixed` resolving
  against the viewport. The reasoning is documented in comments in `App.tsx`, `Footer.tsx`,
  `Preloader.tsx` and `Compatibility.tsx`.

### 4.7 Motion and scroll behaviour

- **Native scrolling only.** No smooth-scroll library and no `scroll-behavior: smooth`.
- **GSAP** is created once in `src/lib/gsap.ts`, with `ScrollTrigger.config({ ignoreMobileResize: true })`.
  It is loaded with dynamic `import()`.
- **`requestScrollRefresh()`** (`lib/scrollRefresh.ts`) is the only way the code asks for a
  `ScrollTrigger.refresh()`. It merges multiple requests into one and waits until scrolling has
  been quiet for 220 ms. `readSvh()` measures `100svh` in pixels, so pins don't jump when a mobile
  browser's address bar collapses.
- **`useScrollRefresh`** (used in `App`) requests a re-measure after `document.fonts.ready`, after
  a debounced window resize (only when the width or `100svh` actually changed), and when the
  document width changes, for example because a scrollbar appeared.
- **`useIdleOffscreenAnimation`** pauses CSS animations in sections that are off screen.
- **`useTextReveal`** splits headings into words by hand and reveals them word by word.
  GSAP SplitText is not installed.
- **Framer Motion** reveals share the variants and viewport settings in `lib/motion.ts`.
  `LazyMotion` must stay at the root, or `whileInView` reveals stay at opacity 0.
- **`Preloader`** shows a curtain until `/mockup.png` has decoded and `document.fonts.ready` has
  resolved. It always stays up for at least 500 ms and always lifts after 5 s at most. It locks
  scrolling while visible.
- `prefers-reduced-motion` is respected in multiple places: the hero falls back to `SimpleHero`,
  and the Preloader, Pricing, How It Works and other sections reduce their motion.

### 4.8 Accessibility

There is a skip-to-content link, landmark `<section>`s with `aria-labelledby` headings, and
the FAQ accordion uses `aria-expanded`/`role="region"`. The Pricing toggle is a button with
`role="switch"`. Decorative graphics are `aria-hidden`. UV severity is conveyed by text, not
by colour alone.

---

## 5. Backend architecture

**There is no backend in this repository.** The production process is a static file server:

```
serve -s dist -l tcp://0.0.0.0:${PORT:-8080}
```

- `-s` rewrites unknown paths to `index.html`, so the SPA routes work.
- `-l tcp://0.0.0.0:…` binds to all interfaces, which container hosts require.

All app functionality that visitors read about (scans, accounts, plans, tokens, payments,
consultations, account deletion) lives in the separate SkinTrix360 mobile app and its own
services. None of that code is here.

---

## 6. Main features and functionality

- Marketing landing page with ten sections (§4.4), scroll-driven animation and responsive layouts
  for phone, tablet and desktop.
- **Download funnel.** The Navbar "Get Started" button and the Hero's primary CTAs scroll to
  `#download`. The Hero's secondary CTA goes to `#how-it-works`. The outbound store links are the
  Pricing plan CTAs (App Store) and the Fit Score section's App Store and Google Play buttons,
  using the URLs in `SITE`. Pricing CTAs open in a new tab with `rel="noreferrer noopener"`.
- **Interactive (client-only) widgets:**
  - Pricing monthly/yearly toggle (React state).
  - FAQ accordion (React state).
  - Skincare calendar: pick a day in the current week (local dates, no persistence).
- **Legal pages:**
  - `/privacy-policy` has an effective date of 11 May 2026 and 14 sections, including Face Data & AI
    Processing, Legal bases (EEA/UK/CH), U.S. state privacy rights and Contact.
  - `/delete-account` has a "last updated" date of 28 April 2026. It explains the in-app deletion
    flow with its 15-day grace period, and gives a support email for users who can't access the app.
- **SEO.** `<title>`, meta description, canonical, Open Graph and Twitter Card tags, and JSON-LD
  `SoftwareApplication` data in `index.html`. Favicons are PNG (32, 512, 180 apple-touch).

**Not implemented on the website:** user sign-up or sign-in, contact or newsletter forms, email
sending, payments or checkout, live UV data, geolocation, cookies or consent management, or any
server-side data storage.

---

## 7. API endpoints, integrations and external services

**API endpoints:** none. The site neither exposes nor calls any API.

**External resources loaded by the browser:**

| Service                       | Where it is used                                    | Purpose                                                        |
| ----------------------------- | --------------------------------------------------- | -------------------------------------------------------------- |
| `media.skintrix360.ai` (Cloudflare R2, per commit `cb059d8`) | `lib/media.ts`, `index.html` preconnect | Hero background film (`Model_02.mp4`), Fit Score MP4 fallback |
| `images.unsplash.com`         | `sections/Consultation.tsx`                         | Small avatar photos in the consultation grid (hot-linked)      |
| Apple App Store / Google Play | `lib/site.ts`, `index.html` JSON-LD                 | Download links (outbound only)                                 |
| Instagram, TikTok, Facebook   | `layout/Footer.tsx`                                 | Social profile links (outbound only)                           |
| Snapchat, X                   | `layout/Footer.tsx`                                 | Placeholders: `href="#"`                                       |
| Email (`mailto:`)             | `pages/PrivacyPolicy.tsx`, `pages/DeleteAccount.tsx`| Contact/support address, set by the `CONTACT_EMAIL` constant in each file |

Fonts are bundled from npm (`@fontsource-variable/nunito`), so no font CDN is used.

**Analytics.** The committed code contains **no** analytics or tag manager. At the time of
writing, the local working copy of `index.html` has an **uncommitted** change that adds a Google
Tag Manager snippet in `<head>` plus a `<noscript>` iframe. Once that is committed and deployed,
GTM can load third-party tags, which has privacy and consent implications (see §11).

---

## 8. Environment variables

The application code reads **no environment variables**: there is no `import.meta.env` or
`process.env` use in `src/`, and there are no `.env` files. All configuration is hard-coded
in `src/lib/site.ts`, `src/lib/media.ts` and `index.html`.

| Variable | Used by                | Purpose                                                        |
| -------- | ---------------------- | -------------------------------------------------------------- |
| `PORT`   | `npm start` (`serve`)  | Port the production static server listens on. Defaults to `8080`. Usually set by the host. |

If you later add `VITE_*` variables, Vite inlines them into the public bundle at build time, so
they must never hold secrets.

---

## 9. Installation and setup

**Prerequisites:** Node.js **22.12.0 or newer** (`engines.node`; `.node-version` says `22`), and
npm (a `package-lock.json` is committed).

```bash
git clone https://github.com/manarmostafaeverlast/skintrix360.com.git
cd skintrix360.com
npm ci            # or: npm install
npm run dev       # start the Vite dev server (default http://localhost:5173)
```

No accounts, keys or local services are required.

---

## 10. Development commands

| Command           | What it does                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `npm run dev`     | Vite dev server with HMR. Also serves `/faqchat.html` and `/smartskin.html` previews.            |
| `npm run build`   | `tsc -b` (type-check both TS projects, no emit) then `vite build` → `dist/`                      |
| `npm run preview` | Serve the built `dist/` locally with Vite                                                        |
| `npm start`       | Production server: `serve -s dist -l tcp://0.0.0.0:${PORT:-8080}` (run `npm run build` first)    |
| `npm run lint`    | Run Oxlint with `.oxlintrc.json`                                                                 |

Verified while writing this document: `npm run build` completes without errors. `npm run lint`
reports warnings only (`react/only-export-components`).

**Path alias:** `@/…` resolves to `src/…`. It is configured in both `vite.config.ts` and
`tsconfig.app.json`.

**QA script:** `faq3.mjs` is a one-off Playwright script. It needs a running dev server on port
**5175** and a locally installed Chrome, and takes an output directory as its first argument:
`node faq3.mjs <out-dir>`. The `shots/` folder holds screenshots from similar earlier checks.

---

## 11. Build and deployment

1. `npm ci`
2. `npm run build`. The output goes to `dist/`, with hashed JS/CSS chunks in `dist/assets/` and
   `public/` copied to the root.
3. Serve `dist/` with an SPA fallback to `index.html`.

**Current deployment target: Railway** (commit `6ffa849`, "Add a Railway start command and pin the
Node version"). Railway runs `npm ci`, builds, and then runs `npm start`. Notes:

- `serve` is a runtime **dependency** (not a devDependency) because the start command needs it.
- `package-lock.json` must match `package.json`, or `npm ci` fails.
- Node must satisfy Vite 8's requirement, which the `engines` field and `.node-version` pin.

**Any other static host** (for example Cloudflare Pages, Netlify or Nginx) also works, as long
as it serves `dist/` and rewrites unknown paths to `/index.html`.

**Media:** large videos are not in the repo build. They are served from the
`media.skintrix360.ai` bucket and have to be uploaded there separately. The exception is
`skintrix-phone-v3.webm` and its poster, which are in `public/`.

There is no CI/CD configuration (for example GitHub Actions) in the repository.

---

## 12. Security considerations

- **Small attack surface.** The site is static: no server code, user input, authentication,
  cookies set by the app, or stored data.
- **No secrets in the repo.** No API keys, tokens or `.env` files are committed or needed.
  Keep it that way. Any future `VITE_*` value is public.
- **Outbound links** that open a new tab use `rel="noreferrer noopener"`.
- **Third-party content:**
  - Unsplash avatars are hot-linked from a third-party domain.
  - The pending GTM change would let tags configured in the GTM container run arbitrary scripts
    on the site.
  - Consider a Content-Security-Policy and a cookie-consent flow before enabling tag-based
    analytics, especially given the Privacy Policy's statements about analytics and EEA/UK
    legal bases.
- **Security headers** (CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`, …) are not
  configured in this repo. `serve` sends only its defaults. Set them at the host or CDN.
- **`.claude/settings.local.json`** exists locally but is not tracked. Keep local tool settings
  out of commits.

---

## 13. Troubleshooting

| Symptom                                                        | Likely cause and fix                                                                                                   |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `/privacy-policy` or `/delete-account` returns 404 in production | Host has no SPA fallback. Use `serve -s` or add a rewrite of all paths to `/index.html`.                               |
| Build fails during install or `vite build` on the host         | Node version too old. Use Node ≥ 22.12.0.                                                                              |
| `npm ci` fails with a lockfile mismatch                        | `package.json` was changed without updating `package-lock.json`. Run `npm install` and commit both.                    |
| Server runs but is unreachable in a container                  | `serve` is bound to localhost. Keep the `-l tcp://0.0.0.0:${PORT}` listen flag.                                       |
| Scroll reveals stay invisible (opacity 0)                      | `LazyMotion` was removed from `App.tsx`, or a component uses `motion.*` instead of `m.*` under `strict`.               |
| Footer reveal stops working / footer scrolls with the page     | An ancestor of the footer got `transform`, `filter`, `overflow: hidden`, `will-change` or `contain`. See §4.6.         |
| Animations fire at the wrong scroll position                   | ScrollTrigger offsets are stale. Call `requestScrollRefresh()` after layout changes; never call `ScrollTrigger.refresh()` directly. |
| Hero or Fit Score video is missing                             | Check that `https://media.skintrix360.ai/…` is reachable and the files exist in the bucket.                            |
| Fit Score phone shows a white box                              | The browser can't play VP9-with-alpha WebM and fell back to the MP4, which has a white background. This is expected. Don't add borders or shadows around the video. |
| `/#section` link lands in the wrong place                      | `App.tsx` keeps re-aligning for up to 6 s. Check the target `id` exists in the sections table (§4.4).                  |

---

## 14. Known limitations and pending tasks

- **Uncommitted GTM change** in `index.html` in the local working copy (see §7).
- **Placeholder social links.** Snapchat and X point to `#` in `Footer.tsx`.
- **`APP_FILM` URLs are empty.** Device screens show DOM mock-ups instead of real app captures.
- **`FIT_FILM_MP4` is still on the media CDN**, while the WebM and poster are in `public/`.
- **Sample data only.** The UV Index and calendar are illustrative and never show live data.
- **Unused `SITE.contactUrl`** (`https://skintrix360.com/contact`). Nothing references it, and
  the site has no `/contact` route. It would fall through to the landing page.
- **Legal page text.** The Delete Account page shows the sentence "This page is informational,
  not legal advice. Have counsel review alongside your Privacy Policy." to visitors. This looks
  like an internal drafting note. Both legal pages give a support email on a different domain
  from the product. Confirm this is intended.
- **Dead code.** 36 retired section, layout, UI, hook and app-screen files, a `.bak` file, and the
  `SmartSkinAI` page and preview entries remain in `src/` (§4.4).
- **Repository clutter.** The committed `shots/` QA screenshots and the stray `undefined/` folder
  (likely produced by a screenshot script with an undefined output path) add weight. They are
  not used by the site.
- **`README.md`** is still the stock Vite template.
- **No automated tests or CI.** Quality checks are the TypeScript build, Oxlint and manual or
  Playwright screenshots.
- **Lint warnings.** `react/only-export-components` is reported in `lib/lazySection.tsx` and
  `components/ui/badge.tsx`.
- **No security headers or CSP** are configured (see §12).
