# casavargas.app — Plain, product-first (2026-11)

**Status:** in progress on `redesign/plain-product-first` (2026-11-11).
**Supersedes:** §1 (direction and ground) and §3 (art direction) of the 2026-09
editorial catalogue below. §2, §4 onward (routes, facts, claims, screenshots,
SEO, Deckle) still hold except where this section says otherwise.

## P1. Brief

> "casavargas.app looks completely vibecoded and ridiculous. We are about to
> launch our first huge open source project."

Decisions taken with the owner on 2026-11-11:

| Question | Answer |
|---|---|
| Direction | **Plain, product-first.** No monograph, no conceit. Say what each app is and where to get it. |
| Lead | **Nimbus**, the open-source launch, leads the homepage. |
| Scope | Whole site. `/nimbus/` already is a plain, system-type product page built from the app's own colours; the rest of the site moves to match it, not the other way round. |

## P2. What was wrong with the September site

1. **The look is the stock generated "editorial" one:** dark warm ground, an amber
   radial glow, a giant light serif headline with a stepped second line.
2. **The copy played atelier:** "Software, made to be kept.", "Selected work",
   "In the workshop", "How the studio works", a typeface colophon.
3. **Monotony.** About 12,000 px of one plate repeated seven times, then the same
   products again as a table. Small, low-contrast secondary text.
4. **Everything faded up on load.**
5. **Three unrelated looks:** the main site, `/nimbus/` and `/deckle/`.

## P3. Design

- **Colour follows the system** (`prefers-color-scheme`), no toggle. Neutral
  grounds, no tint, no gradients, no glow.

  | Token | Light | Dark | Role |
  |---|---|---|---|
  | `--color-ground` | `#ffffff` | `#141415` | Page |
  | `--color-ground-deep` | `#f5f5f7` | `#1c1c1e` | Bands and screenshot wells |
  | `--color-surface` | `#ececef` | `#262628` | Hover, raised |
  | `--color-ink` | `#1d1d1f` | `#f5f5f7` | Text, solid buttons |
  | `--color-ink-2` | `#48484d` | `#c2c2c7` | Secondary text |
  | `--color-ink-3` | `#636366` | `#98989f` | Meta text (AA on ground and ground-deep) |
  | `--color-accent` | `#b4530a` | `#f0a43a` | Link hover and focus ring only |

  The orange house mark keeps its own gradient. Orange is never a ground.
- **Type is the system's** (`-apple-system`, Segoe UI, `system-ui`): the same
  face as the apps and as `/nimbus/`, and no font download. One family, two
  weights (400 and 650). No serif, no monospace, no all-caps labels.
- **Layout:** left-aligned, 70rem column. The homepage is short:

  ```
  CasaVargas                         Apps  Notes  About  GitHub
  CasaVargas makes Mac, iPhone and desktop apps.
  No subscriptions ... several are free and open source.

  [ Nimbus: icon, one line, Download for Mac / Source on GitHub, window shot ]

  Apps            2-column grid: shot, name, one line, platforms and price, links
  In development  two text entries
  About           two short paragraphs + what it's built with
  Notes           three latest
  footer          one row of links
  ```
- **Buttons** exist where there is something to download. Everything else is an
  underlined link.
- **No motion on load.** Hover colour changes only.
- **Words:** "Apps", not "Work" (the `/work/` URLs stay). "In development", not
  "In the workshop". "About", not "The studio". "How it's built", not "case
  study". No taglines about the company.
- AppPulse was removed from the site on 2026-11-11 (owner's call); `/work/apppulse/`
  redirects to `/work/`. Mentions of it below are historical.
- Still true from §10: no em dashes anywhere; screenshots carry claims.

---

# casavargas.app — Editorial Catalogue Redesign (2026-09, superseded in part)

**Status:** shipped 2026-09-24. PR #1 (merged as `72c8195`) delivered the redesign; PR #2 (`857036f`) revised the opening and removed every em dash.
**Date:** 2026-09-24
**Branch:** `redesign/editorial-catalogue`
**Supersedes:** the 2026-08-29 product-forward spec (see git history of this file, `c273085`).

---

## 1. Brief

> "I need casavargas.app to be stellar and show all my work in a serious manner and
> elegantly."

Decisions taken with the owner on 2026-09-24:

| Question | Answer |
|---|---|
| Direction | **Editorial catalogue.** The site reads like a studio monograph, not an app landing page. |
| What goes public | Shipped: Beltr (desktop plus the Remote and Client companion apps), OneScribe, DebridDownloader. **In development:** Cathode TV (announced as Streamline), Nimbus, AppPulse. |
| Ground | **Dark, refined.** The owner confirmed dark twice (August and now). |
| App pages | **Studio case studies** at `/work/<slug>/`. The product sites stay the sales pages. |

Kept off the site by decision: open-source infrastructure repos (tap, EPG manifest,
Unraid templates, the lyricsfile proposal), Cappy (unannounced), the IPTV lab
(LineupTV, StreamPolish, probers), forks of other people's work (cabinet, stemdeck),
ytfree / Loafr (terms-of-service risk), and personal or throwaway projects.

## 2. What was wrong with the August site

1. **It showed four apps.** The studio has shipped seven store listings across six
   platforms and has three credible products in development. "Four apps" undersold it.
2. **The claims had gone stale again.**
   - Beltr was tagged `AVFoundation · CoreML` (it is Electron, Python and ONNX Runtime) and listed as macOS/Windows/Linux only (it also has an iPhone Remote, an Apple TV Client, Android apps and Docker images).
   - OneScribe was described as "iOS" with "Google Docs / OneNote export" (it is iPhone and iPad, dozens of document types, Pro is a single $9.99 purchase).
3. **Some of it was broken.**
   - `/beltr` 301s to beltr.app, because the Beltr repo's Pages custom domain claims that path, so the Astro page never served (Tolaria: `casavargas-site-beltr-route-shadowed-by-pages-custom-domain`).
   - The DebridDownloader screenshot was a cropped, near-empty window.
   - Under 700 px the nav dropped every link.
4. **It read as a template.**
   - A near-black ground with one bright accent.
   - Uppercase mono eyebrows over every heading, and a "CASAVARGAS LLC — NORTH CAROLINA" label.
   - A `4 · 7 · 0 · 1` stat strip, pill buttons, green LIVE badges, `→` on every link.
   - One identical band per app.
   Each of those is a default, not a choice.
5. **The SEO basics were thin.** The social card was the logo, and there was no `llms.txt`.

## 3. Art direction — "the house at night"

CasaVargas means the Vargas house. The page is that house after dark: a warm walnut
ground lit by the brand amber like a desk lamp, holding the things the house has
made. Every product ships a near-black UI, so a ground **lighter** than those UIs
makes each screenshot read as a dark screen set into a lit room. That solves the
dark-on-dark problem in the ground itself, instead of mechanically on every image.

### 3.1 Tokens

| Token | Value | Role |
|---|---|---|
| `--ground` | `#231C16` | Page ground, walnut |
| `--ground-deep` | `#1A1511` | Recessed bands: index, footer |
| `--surface` | `#2C231C` | Raised: row hover, facts tables |
| `--ink` | `#F4EDE3` | Primary text, warm paper white (14.3:1 on ground) |
| `--ink-2` | `#C9BDAE` | Secondary text (9.0:1) |
| `--ink-3` | `#A39686` | Tertiary and meta text (5.75:1; AA on every ground) |
| `--line` | `rgba(244,237,227,.13)` | Rules |
| `--amber` | `#EF9F27` | Brand: logo, the lamp glow, link hover, focus ring. Used sparingly. |
| `--screen` | `#0B0A09` | Image wells: the dark "glass" around screenshots |

### 3.2 Type

- **Newsreader** (variable, `opsz` 6–72, weight 200–800, with italics) does display *and*
  body. Display sizes run at the 72 optical size and light weight. Body is 18–19 px at
  a text optical size with 1.6 leading. This is a book face, which is what makes the
  site read as a monograph.
- **Hanken Grotesk** (variable) is used only for small functional UI: nav, facts-table
  labels, table heads, dates, buttons. It is clearly distinct from the serif.
- **No monospace. No all-caps labels. No letter-spaced eyebrows.**
- Scale, after Bringhurst: 14 · 16 · 18 · 21 · 24 · 36 · 48 · 60 · 72 · 96+.
  Tabular lining figures in tables.

### 3.3 Principles

- **Spend boldness in one place:** the opening statement, set huge, under the lamp
  glow. Everything below it is quiet and disciplined.
- **Structure only where it carries information.**
  - Facts tables (`dl`) replace meta strings joined with middle dots.
  - The index table is real tabular data.
  - No decorative numbering: the work isn't a sequence.
- **Plain words.** Sentence case, active voice, no hype adjectives.
  - Links say what happens ("Read the case study", "Visit beltr.app") and are
    underlined text, not pills with arrows.
- **One motion moment.** On load, the lamp glow warms up and the opening sentence
  settles. Nothing else animates on its own. Hover and focus states answer the
  user's action. `prefers-reduced-motion` turns the moment off.
- **Screens, not cards.**
  - Screenshots sit in `--screen` wells with a thin warm ring and a specular top lip.
  - Desktop shots keep a slim window titlebar.
  - iPhones sit in Apple's official product bezel (Silver iPhone 18 Pro Max), flattened
    into the image by `scripts/bezel-shots.mjs`, with nothing drawn around it (Apple's
    rule for product images). Never a CSS-drawn phone.
  - Radius follows hierarchy: 18 px on large wells, 10 px on small, 0 on tables.

## 4. Information architecture

| Route | What |
|---|---|
| `/` | Homepage, §5 |
| `/work/` | The full index as its own page (breadcrumb parent for the case studies) |
| `/work/<slug>/` | Case study: `beltr`, `onescribe`, `cathode-tv`, `debrid-downloader`, `nimbus`, `apppulse` |
| `/blog/`, `/blog/<slug>/` | Notes, restyled to the new system. Post content unchanged. |
| `/404` | Styled 404 (GitHub Pages serves `404.html`) |

- **Redirects.** These use Astro `redirects`, which emits meta refresh plus a canonical:
  - `/streamline/` and `/work/streamline/` → `/work/cathode-tv/` (the 2026-09-26 rename)
  - `/onescribe/` → `/work/onescribe/`
  - `/debrid-downloader/` → `/work/debrid-downloader/`
  - `src/pages/beltr.astro` is **deleted**, because it can never serve (see §2.3).
- **`/work/` is unclaimed.** No `CasaVargas/work` or `prjoni99/work` repo exists;
  `curl -sI https://casavargas.app/work/` returned 404 on 2026-09-24.
- **Nav:** Work, Notes, Studio, Contact.
  - Contact is a `mailto:hello@casavargas.app` text link, not a pill.
  - On narrow screens the links wrap to a second row under the wordmark instead of
    disappearing.

## 5. Homepage

```
CasaVargas (mark + wordmark)                   Work  Notes  Studio  Contact

  Software,
      made to be kept.                        ← Newsreader ~10rem, weight 290, hanging indent

                           CasaVargas is an independent studio in North Carolina
                           making apps for the Mac, iPhone, iPad, Apple TV,
                           Windows and Linux. Each app is paid for once, if it
                           costs anything at all.      ← standfirst, right half
  ─────────────────────────────────────────────────────────────────────────────
  Available now        Open source           In the workshop
  Beltr                DebridDownloader      Streamline
  Beltr Remote                               Nimbus
  Beltr Client                               AppPulse
  OneScribe                                  ← contents row, bottom of the first screen

  (Revised in PR #2. The first version set one 27-word sentence at display size;
  the owner rejected it as not premium. See §10.)

─ Selected work ───────────────────────────────────────────────────────────────
  [plate: large screen composition, full content width]
  Beltr                              Runs on   macOS, Windows, Linux, iPhone…
  Karaoke from the music you own.    Price     $19.99 once, 5 songs free
  2-sentence summary.                Status    Available — v1.68
  Read the case study   beltr.app    Built with Electron, Python, ONNX Runtime…

  [plate] OneScribe          (phones)
  [plate] Streamline         (phones, "In development")
  [plate] DebridDownloader   (compact, open source; honest about thin imagery)

─ Index (ground-deep band) ────────────────────────────────────────────────────
  Available      Beltr · Beltr Remote · Beltr Client · OneScribe
  Open source    DebridDownloader
  In the workshop Streamline · Nimbus · AppPulse
  columns: Name | What it is | Runs on | Built with          (rows link to case study)

─ How the studio works ────────────────────────────────────────────────────────
  One large serif paragraph, not a four-card grid: bought once; runs on your
  machine; native to its platform; written down before it's built.

─ Studio ──────────────────────────────────────────────────────────────────────
  Bio (third person, factual) + the tools and infrastructure, as a short facts table.
  The bio never names or describes Jon's day job or employer (removed 2026-09-28),
  and the site never describes the studio as one person or a solo developer.

─ Notes ───────────────────────────────────────────────────────────────────────
  Latest three posts: date, title, one-line description.

─ Colophon footer (ground-deep) ───────────────────────────────────────────────
  Contact, GitHub, Sponsor. "Set in Newsreader and Hanken Grotesk. Built with Astro."
  © CasaVargas LLC
```

## 6. Case study template (`src/layouts/CaseStudy.astro`)

1. Breadcrumb (Work / Name), app icon, name (display), tagline.
2. Facts table: runs on, price, status, built with, links. Structured, never a
   middle-dot string.
3. Lead image composition (same well treatment as the homepage plate).
4. **Intro:** 2–3 sentences.
5. **The problem:** one paragraph.
6. **What it does:** 4–6 features, as a two-column definition list.
7. **How it's built:** 3–5 engineering highlights. This is the section that makes the
   site serious. It holds real decisions a working engineer would respect, cited from
   each repo's own docs.
8. Additional screenshots where they add something, never as filler.
9. Primary call to action to the product site or store (shipped), or a note that the
   product is in development with no date promised.
10. Next case study link.

Every shipped product page carries `SoftwareApplication` JSON-LD with a real `offers`
block. In-development pages carry no `offers`.

## 7. Data model

`src/data/apps.ts` → **`src/data/work.ts`**, the single source of truth for the
homepage plates, the index, the case studies, the footer, and the JSON-LD.

```ts
interface Work {
  slug: string;              // case-study slug; companions point at a parent
  name: string;
  what: string;              // ≤10 words, index column
  tagline: string;           // one sentence, plain
  group: 'available' | 'open-source' | 'workshop';
  runsOn: string[];
  builtWith: string[];
  price?: string;            // omitted for in-development
  status: string;            // "Available — v1.68" / "In development"
  links: { label: string; url: string }[];
  icon?: ImageMetadata;
  parent?: string;           // Beltr Remote / Client → 'beltr'
  plate?: { kind: 'window' | 'phones'; shots: ImageMetadata[]; size: 'full' | 'compact' };
}
```

Case-study prose (intro, problem, features, engineering) lives in the page file, so
each `src/pages/work/<slug>.astro` stays a thin, readable content file around the
layout.

## 8. Facts of record and content rules

- **The product's own public site or store listing is the source of truth for every
  claim.** The repos are the source for engineering detail only. Research notes from
  2026-09-24 are summarised per product in the page files.
- **Beltr:**
  - $19.99 once, 5 songs free, 14-day refund.
  - On-device separation, a minute or two per song.
  - Phones join by QR with nothing to install, *and* optional native Remote apps exist.
  - **Never** mention Demucs, "real time", "thirty seconds", YouTube or yt-dlp features.
- **OneScribe:** iPhone and iPad, iOS 26+; free scanning; Pro is $9.99 one-time;
  dozens of document types, never a count ("83" is retired); on-device.
- **Cathode TV:** a native IPTV player for the user's own M3U / Xtream playlists and
  XMLTV guides; in development and due in 2026, as a single purchase with no
  subscription. **No mention of Stremio, add-ons, debrid, or content
  sourcing.**
- **DebridDownloader:**
  - GPL-3.0; Real-Debrid, TorBox, Premiumize.
  - Stated factually; no piracy framing.
  - Search sources are user-configured, and the app ships none.
- **Nimbus:** GPL-3.0-or-later as of 2026-11-08 (CasaVargas/Nimbus#7). The model is
  stated, never a price: free outright since 2026-11-08, signed builds included; the
  Nimbus page sends readers to Beltr and OneScribe, which fund it. Before 1.0; 0.9.0 is the
  first signed, notarized release (2026-11-08), so "Download" points at
  `releases/latest`.
  Since 2026-11-09 `/nimbus/` is not an Astro page: it is the standalone static page
  from the Nimbus repo's `site/` folder, copied verbatim into `public/nimbus/` (its own
  look, the app's Stratosphere sky; no site Nav or Footer). Edit it in the Nimbus repo
  and copy it over; the only local changes are the absolute `og:image`, `og:url` and
  canonical tags in its `<head>`. The case study at `/work/nimbus/` is unchanged.
- **AppPulse:** a working title; don't name competitor products.
- **Screenshots carry claims.** Open every image before shipping it.
  - Banned: `cinematic-bigscreen.webp` and `phone-native-sing.webp` (both have a stale
    Demucs lyric), and `ui-tv-lobby.webp` uncropped (shows a LAN IP).
  - Nothing with personal data or third-party artwork dominating the frame.

## 9. Assets

- All screenshots are imported from `src/assets/<slug>/` and rendered through
  `astro:assets` as AVIF/WebP at explicit widths.
- No image over 200 KB on the wire; the LCP image under 150 KB (the LCP is text now,
  which is better still).
- `public/` holds the files that need stable URLs — `CNAME` (read by GitHub Pages),
  `robots.txt`, `llms.txt`, `llms-full.txt` (linked from `llms.txt`),
  `casavargas-logo-orange.svg` (the icon link in `src/layouts/Layout.astro`),
  `casavargas-logo-orange.png` (the schema `logo` in `src/pages/index.astro` and
  `src/pages/blog/[slug].astro`), and the OG cards in `og/` — plus four files
  nothing in the repo references:
  `casavargas-logo-dark.svg`, `beltr-logo-text.svg`, `OneScribe.png` and
  `streamline/icon.png` (two SVG logos and two 1024×1024 PNG app icons; the OneScribe
  icon the site actually renders is `src/assets/icons/onescribe.png`). There is no
  favicon file; the icon link points at `/casavargas-logo-orange.svg`.
- New OG card: `public/og/casavargas.png` (1200×630), typeset in the site's own system.

## 10. Changes made during the build

Where the build departed from §5–§9, and why:

- **Streamline became Cathode TV (2026-09-26).** A brand rename only: the app's
  code still says Streamline. The case study moved to `/work/cathode-tv/`, links
  point at cathodetv.app, and the icon comes from the marketing repo
  (`cathodetv/xcode/app-store/AppIcon-1024.png`). Mentions of Streamline below are
  historical.
- **Streamline lost its homepage plate.** Every existing Streamline screenshot
  is dominated by network logos and copyrighted artwork. On an IPTV player that
  reads as redistributed channels, which contradicts "your own playlists".
  Streamline, Nimbus and AppPulse share an **"In the workshop" band** instead:
  words plus one engineering fact each, no pictures.
- **Diagrams instead of screenshots** for the three products in development:
  - Streamline: the four platform idioms, from its `docs/platforms.md`.
  - Nimbus: the app → RcloneKit → local rclone architecture.
  - AppPulse: its eight-step install order.

  Numbering is used only on the install order, because that is a real sequence.
- **Beltr imagery replaced.**
  - Out: the old `library`/`processing` shots, which showed a LAN join URL, and
    "about 5 min left", which contradicts "a minute or two".
  - In: the TV lyric stage (`tv-scoring`) with the phone join screen.
- **OneScribe imagery replaced.** The old shots showed real brands. The new
  ones are fictional-data captures: a Pacifica Air boarding pass, the briefing,
  and a Silverbrook Cellars label.
- **DebridDownloader imagery re-captured.** The real React UI was rendered with
  `@tauri-apps/api/mocks` and neutral data (Linux installers), and shot at 2×
  with headless Chrome. Its stock-Tauri "icon" was dropped.
- **Tailwind removed.** A Tailwind utility (`.contents` → `display: contents`)
  collided with a component class, and nothing used Tailwind anymore. The
  tokens are plain custom properties.
- **LCP fonts preloaded.** Homepage Lighthouse performance went from 76 to 94
  once Newsreader and Hanken were preloaded.
- **Opening revised after launch (PR #2).**
  - The owner rejected the first opening, one long sentence set at display size.
  - It was replaced with a short statement ("Software, made to be kept.") set
    very large, a standfirst, and a contents row.
  - Premium, on this site, means fewer words, bigger and quieter type, and more air.
- **No em dashes anywhere (PR #2).** The owner reads them as cheap. Every one
  was rewritten by hand: site copy, case studies, titles, OG cards,
  `llms.txt` and the four notes. Titles use ` | CasaVargas`. Keep it that way:
  `grep -rn "—" src public dist` must come back empty.
- **Blog content was left as written.** Only internal links were repointed to
  `/work/`. Two posts still carry claims worth revisiting:
  - The Streamline post: "tvOS and macOS first", "the IPTV player Apple would
    build".
  - "Why we don't do subscriptions": OneScribe did offer a monthly plan in
    March 2026.

## 11. Verification (results, 2026-09-24, against `astro preview`)

- [x] `npm run build` clean: 17 HTML files, including the three redirect stubs.
- [x] 390 px: `scrollWidth === clientWidth` on all 10 routes checked. The only
      elements wider than the viewport are intended:
      - The lamp is clipped by `overflow-x: clip`.
      - The Streamline table scrolls inside its own container.
- [x] 1440 px visual pass on the homepage, all six case studies, the blog index
      and a post.
- [x] Every internal `href`/`src` in `dist/` resolves (scripted check).
- [x] All 22 JSON-LD blocks parse.
- [x] Lighthouse (mobile, simulated throttling):

      | Page | Perf | A11y | Best practices | SEO |
      |---|---|---|---|---|
      | `/` | 94 | 100 | 100 | 100 |
      | `/work/beltr/` | 98 | 100 | 100 | 100 |
      | `/work/apppulse/` | 92 | 100 | 100 | 100 |
      | A blog post | 96 | 100 | 100 | 100 |

- [x] Largest image on the wire is 70 KB. The oversized originals Astro emits
      are not referenced by any page.
- [x] Every screenshot on the site was opened and read.
- [x] Live, after both deploys:
  - The three old app URLs meta-refresh to `/work/…/`.
  - `/work/` and all six case studies serve.
  - Unknown paths get the styled 404.
  - No em dashes on any live page.
- [x] 768 and 1024 px: no document overflow on the same 10 routes, and a
      visual pass on the homepage plates.

## 12. Phases

### Phase 1 — Foundation
- [x] Fonts: add Newsreader and Hanken Grotesk variable; remove Instrument Serif, DM Sans and JetBrains Mono
- [x] Rewrite `global.css` tokens and base typography (§3)
- [x] `src/data/work.ts` (§7) with verified facts
- [x] Nav and footer (colophon) rebuilt; mobile nav keeps its links

### Phase 2 — Homepage
- [x] Opening statement, lamp glow and load moment
- [x] Plates (`Plate.astro` + `Composition.astro`)
- [x] Index (`WorkIndex.astro`)
- [x] Workshop band, How the studio works, Studio, Notes
- [x] Visual review at 1440 and 390; critique pass

### Phase 3 — Case studies
- [x] `CaseStudy.astro` layout
- [x] Six case studies with researched, fact-checked content
- [x] `/work/` index page; redirects; `beltr.astro` deleted
- [x] JSON-LD per page

### Phase 4 — Notes, 404, SEO
- [x] Blog index and post template restyled
- [x] 404 page
- [x] OG cards (`scripts/og-cards.mjs`), `llms.txt`, sitemap filters redirect stubs

### Phase 5 — Verify and ship
- [x] §11 checklist
- [x] `AGENTS.md` updated for the new architecture
- [x] PR to `main` and merge (#1, then #2 for the revised opening)

---

## 13. Deckle (added 2026-10-21, open-source launch)

Deckle goes open source on 2026-10-21. It has no domain of its own, so this site
carries both its **product page** and its **case study**. Source of truth for every
claim: the Deckle repo's `README.md` (it is the product's public page on GitHub),
`docs/devices.md` for what has been tested on real Kindles, and its open issues
labelled `roadmap` for what's next.

### 13.1 Routes

| Route | What |
|---|---|
| `/deckle/` | Product page: what it does, install, privacy, roadmap, credits. The page people are sent to. |
| `/work/deckle/` | Case study in the standard template (§6). Its first link is `/deckle/`. |

`/deckle/` is unclaimed: no `CasaVargas/deckle` Pages site exists
(`curl -sI https://casavargas.app/deckle/` returned 404 on 2026-10-21). **Never
turn on GitHub Pages for `CasaVargas/deckle`**, or that repo claims the path
(see the `/beltr` gotcha, §2.3).

### 13.2 Product page (`src/pages/deckle.astro`)

Same house: walnut ground, Newsreader, amber used sparingly. Premium means air.

1. **Opening.** Icon, then a short statement set large: "Books you own, finished
   for your Kindle." Standfirst (one sentence of what it does), then two actions:
   *Download* (latest GitHub release) and *Source on GitHub*. Facts table: price
   (free, GPL-3.0-or-later), runs on, needs (Kindle Previewer 4), status.
2. **Lead shot**: the Books tab with finished books.
3. **What a store book has**: Enhanced Typesetting, covers that stay, page numbers,
   X-Ray, Word Wise, real metadata. Two-column definition list.
4. **The cover rule**: covers and features pull in opposite directions; the
   per-Kindle table from the README. This is the page's one real explanation.
5. **More than EPUB**: Word documents, web articles, finished `.kfx`; the library
   as plain folders; the Kindle tab. Screenshot.
6. **The Deckle Daily (preview)**: the morning paper. Screenshot.
7. **What goes over the network**: the README's table, verbatim in substance.
8. **Install**: three numbered steps (a real sequence), the MTP caveat, and a short
   command-line block.
9. **On the bench**: the roadmap from GitHub issues: *next* (`triage/green`) and
   *being considered* (`triage/decision`), linked, no dates.
10. **Credits**: the MobileRead community and data licences; not affiliated with
    Amazon.
11. Close: "Free and open source", Download button, source and issues links.

### 13.3 Content rules for Deckle

- **Pre-alpha, said plainly.** Real-Kindle acceptance is still being recorded.
  Never "works with every Kindle". Name only what `docs/devices.md` records.
- **The 0.1.0 download is older than main** (139 commits on 2026-10-21). The
  status line says the library, Kindle tab, Word and web import and the Daily
  are on main until the next release. Update `work.ts` when a release ships.
- **Kindle Previewer is Amazon's, free, and never bundled.** Kindle is Amazon's
  trademark; Deckle is not affiliated with Amazon. Say both.
- **No DRM talk.** Deckle converts books you own as DRM-free EPUBs; never mention
  removing DRM, and never imply it.
- **Credit the research.** jhowell's kfxlib (the KFX writer is a Rust port of it),
  WordDumb, kfxgen, kindle-cli, calibre. Never present those formats as our discovery.
- **Screenshots** are the real React UI with mocked IPC and public-domain books
  with typographic covers (like DebridDownloader's). No "(fake)"/"(sim)" device
  names, no fixture titles, no third-party cover art.
- **Monospace exception.** Command-line examples on `/deckle/` and the case study
  are set in the system monospace. They are content a reader copies, not
  decoration; the "no monospace" rule (§3.2) still holds for labels and UI.

### 13.4 Also touched

- `src/data/work.ts`: a Deckle entry in the open-source group, with a compact plate.
- `scripts/og-cards.mjs`: cards for `/deckle/` and `/work/deckle/`.
- `public/llms.txt`, `public/llms-full.txt`: Deckle facts.
- Nav unchanged; the footer and index pick Deckle up from `work.ts`.

### 13.5 Verification (results, 2026-10-21, against `astro preview`)

- [x] `npm run build` clean; no em dashes in the Deckle pages, `llms*.txt` or `work.ts`
- [x] 390 px: `scrollWidth === clientWidth` on `/`, `/work/`, `/deckle/`, `/work/deckle/`
      (only the lamp is wider, clipped by `overflow-x: clip`)
- [x] 1440 px visual pass of both pages and the homepage plate (headless Chrome, full page)
- [x] Every Deckle screenshot opened and read. The first capture was light mode and
      glared on the walnut ground; all shots are the app's own dark theme.
- [x] No image over 150 KB on the wire on either page
- [x] JSON-LD parses on `/`, `/deckle/`, `/work/deckle/`; internal links resolve;
      both pages are in the sitemap
- [x] Lighthouse (mobile, simulated): `/deckle/` 99 / 100 / 100 / 100,
      `/work/deckle/` 94 / 100 / 100 / 100. The icon is `/deckle/`'s LCP element, so
      it gets `fetchpriority="high"` and the lead shot is lazy (86 → 99).

Known: the app's own UI copy shows two em dashes inside the screenshots ("1 book can
be updated — …", the Daily result line). That is Deckle's text, not the site's.

---

## 14. Deckle leads with the Daily (2026-10-21, revision of §13)

The owner's call, the same night as launch: analog and retro media are what younger
readers are picking up, so **the Deckle Daily, a morning newspaper printed on your
Kindle, is the headline feature.** Turning owned EPUBs into store-quality Kindle books
becomes the second act. §13's routes, content rules and screenshot rules still apply.

### 14.1 Positioning

- One line: **"Your morning paper, printed on your Kindle."** "Printed" is the retro
  wink: e-ink is paper.
- What it is: a real newspaper built on your own computer each morning from your
  town's weather and news, your feeds, and the articles you saved, waiting on the
  Kindle before you're up. No account, no subscription, nothing sent anywhere.
- Then: and every book you own, finished like the store's.
- **Still a preview.** The Daily is marked "preview" in the app and isn't in the 0.1.0
  download. The page says so until a release ships it. No "available now" language.

### 14.2 `/deckle/` order

1. Opening: statement, standfirst (paper first, books second), Download and Source,
   facts table.
2. **The paper itself**: three e-readers, the generated front page in the middle,
   an inside page either side. Caption: a demo edition, the town and its stories are
   fictional.
3. **A newspaper, not a feed**: front page as the library tile, sections in order,
   full stories with grayscale photos, paywalled stories stay headlines, nothing opens
   a browser, a horoscope Deckle writes itself, On this day.
4. **On the doorstep by 5:30**: schedule, plug-in delivery, Wi-Fi by email, the newest
   three kept. The app's Daily tab screenshot.
5. **Save it for tomorrow**: bookmarklet, Inbox folder, iPhone Shortcut, long reads
   as their own book.
6. **And every book you own**: §13.2's store-book list and cover rule, condensed;
   more than EPUB, the library and the Kindle tab, with the Books tab screenshot.
7. Network (the paper's sources named), install, on the bench (Daily items added),
   credits, close.

### 14.3 Paper imagery

- Built by Deckle's real digest code (`deckle_digest::build` with a canned `Net`), so
  every pixel of the paper is the product's own output: the generated masthead cover
  and the EPUB's own pages, rendered at Kindle Paperwhite size in grayscale.
- **Fictional town and stories** ("The Morning Deckle", Linden Falls, NC). Never
  invented news about a real place. Public-domain photos only, credited in the page
  file. Weather and On this day come from the digest's test fixtures.
- Shown in a plain e-reader bezel drawn in CSS (`ui/Reader.astro`, `kind: 'reader'`).
  No Kindle UI or Amazon trade dress in the frame or the image.

### 14.4 Also touched

- `work.ts`: Deckle's `what`, `tagline` and plate (three readers) lead with the paper.
- Case study intro and features: the Daily first.
- OG cards and `llms*.txt` reworded.

### 14.5 Verification (results, 2026-10-21, against `astro preview`)

- [x] Build clean; no em dashes in the Deckle pages or `llms*.txt`; JSON-LD parses;
      internal links resolve; no image over 200 KB on the wire
- [x] 390 px: no document overflow on `/`, `/deckle/`, `/work/deckle/` (the network
      table scrolls inside its own container; the mobile grid is `minmax(0, 1fr)` so
      it can)
- [x] Every paper image opened and read: fictional town, outlets and `.example`
      domains, no named people, photos grayscale (NPS and USDA, public domain)
- [x] 1440 visual pass (headless Chrome, full page). Caught and fixed: the reader
      bezel's percentage padding resolved against the plate, not the frame, so pages
      rendered at half size; the padding now sits on an inner `.reader__face`.
- [x] Lighthouse (mobile): `/deckle/` 97 / 100 / 100 / 100, `/` 92 / 100 / 100 / 100,
      `/work/deckle/` 94 / 100 / 100 / 100

Product notes from building the demo edition (Deckle, not this site): a figure's
caption can come loose from its photo when the photo is also the page's `og:image`;
an in-body byline prints twice; front-page index metadata wraps mid-time; the
weather table assumes `daily[0]` is the edition date; the cover's tagline "All the
news that fits" sits close to the New York Times motto.

## 15. Deckle, in progress (added 2026-10-22)

`/deckle/` now says what is being built, not only what shipped.

- **Status lines follow the release.** 0.3.1 is current; the app updates itself from 0.3.0
  on, so "no auto-updater" is gone from `/deckle/`, `/work/deckle/` and `llms-full.txt`
  (the network table lists the update check). Windows is `-setup.exe` only; Linux is
  unsupported.
- **"Being built right now"** (`building` in `src/pages/deckle.astro`) mirrors the Deckle
  changelog's *Unreleased* list, checked against closed issues. **When a release ships,
  delete the shipped items from it.** Designs with a written plan but no code (`designing`)
  link their issues.
- **The Daily shot is the real app**, dark mode, window titlebar cropped because `Frame`
  draws its own, in a fictional town (Larkspur Falls, VT) with NASA, Ars Technica, Hacker
  News and Atlas Obscura feeds so no real place or political headline is on the page. It is
  1x (1100 px); replace it with a 2x capture when one is available.

## 16. Deckle, the app for your e-ink reader (2026-10-25, revision of §14)

The owner's call: Deckle is **the app to use for an e-ink reader**, not a Kindle utility
that happens to reach other readers. §13's routes, content rules and screenshot rules
still apply; §14's "paper first, books second" order stays.

### 16.1 Positioning

- One line: **"The app for your e-ink reader."** Standfirst: the morning paper on a
  Kindle, Kobo, PocketBook or reMarkable, then the books you own finished like the
  store's. "E-ink is paper" stays the wink in the paper section.
- **Readers, named and honest.** A table right under the lead: Kindle (verified on a
  Scribe 2024 and a Paperwhite), Kobo (KEPUB), PocketBook (EPUB), reMarkable (PDF over
  its USB web interface), Boox and iPad (an export folder). The note that Kobo,
  PocketBook and reMarkable are checked only against simulated devices stays on the
  page until `docs/devices.md` records a real one. Never "works with every reader".
- **Kindle Previewer is for Kindle books only.** Say so in the facts table and in
  Install: the paper for a Kobo, PocketBook or reMarkable, and EPUB or PDF exports, need
  nothing from Amazon.
- **Version follows the release**: 0.6.0 (Markdown books, book styles, library search,
  an optional Daily AI editor, off by default). "Being built right now" mirrors the
  changelog's *Unreleased* list (many papers, large print, a schedule per paper, several
  Kindles by name, DRM-free Kindle books, RTF, OpenDocument, FB2); delete items as they
  ship. "Being considered" is the open `triage/decision` issues.

### 16.2 Also touched

- `work.ts`: `what` and `tagline` lead with the e-ink reader.
- Case study: title, intro, a "Not only a Kindle" feature in place of "Covers that stay"
  (the cover rule is still in engineering), record at 0.6.0.
- OG cards re-rendered; `llms.txt` and `llms-full.txt` reworded.

### 16.3 Verification

- [x] `npm run build` clean; no em dashes in the Deckle pages, `work.ts` or `llms*.txt`
- [x] 390 px: `scrollWidth === clientWidth` on `/`, `/deckle/`, `/work/deckle/`
- [x] Visual pass of `/deckle/` and `/work/deckle/` against `npm run preview`
- [x] JSON-LD parses; internal links resolve

---

## 17. Deckle, rebuilt for its Hacker News launch (2026-10-26, revision of §16)

The owner's call: a complete redo of `/deckle/` with new screenshots, for a Show HN
post, plus a launch note on the blog. §13's content rules, §14.3's paper rules and §16's
reader honesty still apply.

### 17.1 What changed and why

- **The headline says what it is.** "A morning paper for your e-ink reader." The §16 line
  ("The app for your e-ink reader") made a reader ask what the app does. Standfirst: the
  paper on your own computer, then books. Four facts in a row under the actions (price,
  runs on, readers, version), not a side table.
- **The hero is the product.** The app's Today room in a window, with the front page it
  made standing in front of its corner on an e-reader. Then three inside pages (story,
  weather, puzzle) under "A newspaper, not a feed".
- **A real sequence gets numbers.** "From your sources to your nightstand" is three steps
  beside the Sections room. Delivery sits beside the readers table.
- **Books get a stronger turn.** A deeper ground and a bigger head mark act two; the
  Books tab full width, then four store-book features in a row, the cover rule beside the
  book drawer, formats in a grid, the Kindle shelf beside what the Kindle tab does.
- **Under the hood, for the people HN brings.** KPF to KFX in Rust, the MTP client, Word
  Wise holding no text, files not a database, a command-line block, and the README's own
  "built with AI" disclosure, said plainly on the page.
- **Network table beside Settings, Online and privacy.** Install as three columns. Status
  and the bench together under "Where it stands".
- **Version 0.7.0.** Every screenshot is the redesigned UI (Books, Kindle, Settings and Daily
  redesigns, #190 to #211), which 0.6.0 does not have. **This PR merges only after 0.7.0 is
  published.** "Being built" is now the open print-layout PR (#212); "being considered" is
  the open `triage/decision` issues.

### 17.2 Imagery

- App shots: the real React UI with mocked Tauri IPC, dark mode, 1280x800 at 2x, in
  `src/assets/deckle/app/`. Public-domain novels with their Standard Ebooks covers
  (public-domain paintings; the cover design is CC0), a Kindle
  Scribe with a plain name, the fictional Linden Falls paper. No real people, paths or
  email addresses.
- Paper pages: a fresh demo edition built by `deckle_digest::build` with a canned `Net`, in
  the new default masthead face, in `src/assets/deckle/paper/`.

### 17.3 Also touched

- `work.ts` `what`; the case study's record (0.7.0, codebase size) and its Kindle shot;
  `llms.txt` and `llms-full.txt` at 0.7.0.
- New note: `src/content/blog/deckle-a-morning-paper-for-e-ink.md`, linked from the close.

---

## 18. Unanchored (added 2026-12-13, ahead of its open-source launch)

Unanchored (formerly AnkerMake Liberator) keeps a stock AnkerMake / eufyMake M5
printer usable without the vendor's servers, account or internet. It is free, AGPL-3.0
licensed, copyright Casa Vargas LLC. Like Deckle it has no domain, so this site
carries its product page. Source of truth for every claim: the "What works today"
table in the Unanchored repo's `README.md`.

### 18.1 Routes

| Route | What |
|---|---|
| `/unanchored/` | Product page: what it is, what works, what is not done, credit. The page people are sent to. |
| `/work/unanchored/` | "How it's built" in the standard template (§6). Its first link is `/unanchored/`. |

`/unanchored/` is unclaimed (`curl -sI https://casavargas.app/unanchored/` returned
404 on 2026-12-13). The repo is `CasaVargas/Unanchored`
(transferred from `prjoni99/Unanchored` on 2026-12-13; the old address redirects).
It is an organisation repo, so **never turn on GitHub Pages for
`CasaVargas/Unanchored`**, or that repo claims the path (see the `/beltr` gotcha, §2.3).

### 18.2 Product page (`src/pages/unanchored.astro`)

Built like `/deckle/`: the same opening (name, statement, standfirst, actions,
facts table), the same two-column sections, the same close. Deliberately short.

1. **Opening.** "Keep your AnkerMake M5 printing after the cloud is gone."
   One action: *Source on GitHub*. Facts: price, runs on, printers, status.
2. **Lead shot**: the Print page, captioned as a simulated printer.
3. **What works today**: seven entries, each with its README caveat.
4. **What is not done**: six entries, stated as plainly as the working ones and
   given the same weight on the page. Never below a fold of marketing.
5. **Second shot**: the G-code viewer, captioned as simulated.
6. **The speed mode** (added 2026-12-13, second pass): `M4899 T3`, the README's own
   table of which slicer profiles send it, and its caveat that this is read from the
   published source and shipped firmware may differ.
7. **Start in three steps**: clone, make the archive, check a file. A real sequence,
   so it gets numbers, and commands in the system monospace (§13.3).
8. **Third shot**: Move and heat, captioned as simulated and unchecked on hardware.
9. **Own an M5 or an M5C?** The ask for reports from real printers.
10. **Private by construction**: loopback only, no account, no telemetry, stock firmware.
11. **Credit and affiliation.**
12. Close: source and issues.

The name carries the mark from the dashboard's own rail (three stacked layers), as
inline SVG in the page's ink. It is the project's mark, not an app icon.

### 18.3 Content rules for Unanchored

- **Print control is simulation only.** Starting, pausing and stopping a print, and
  the other printer controls, have never been validated on hardware. Never write
  "control your printer" without that sentence beside it.
- **Verified on a stock M5 only:** finding the printer on the LAN and the live
  camera. Temperatures are verified through the vendor's MQTT; the local broker
  still needs a hardware check. M5C support is simulation only.
- **Not vendor-free yet:** first setup contacts the vendor once for the printer's
  keys, and Wi-Fi setup for a new or reset printer needs the vendor app once.
  Never "no vendor contact, ever".
- **Failure detection** runs locally and was tested with recorded frames, not on a
  printer. The G-code check has not been run on real output from every slicer.
- **The upload host stores files. It never starts a print.**
- **Nothing flashes firmware.** No Klipper, no firmware mod.
- **Credit** the ankerctl and Ankermgmt protocol research. Not affiliated with
  Anker, AnkerMake or eufyMake: say so on both pages.
- **Company name** is written "Casa Vargas LLC" wherever the company is named.
- **Screenshots** are the repo's `docs/img/print-dark.png`, `viewer-dark.png` and
  `control-dark.png`:
  the real dashboard against the simulated M5 from the project's lab. Every
  placement says so. The address shown (192.168.1.10) is the simulator's.
- **App icon:** the nozzle anchor from the repo's `docs/brand/` (2026-12). Copy it from there; never redraw it.
- **The repo is public** at `https://github.com/CasaVargas/Unanchored` (2026-12-13).

### 18.4 Also touched

- `src/data/work.ts`: an Unanchored entry in the open-source group, with a plate.
- `scripts/og-cards.mjs`: cards for `/unanchored/` and `/work/unanchored/`.
- `public/llms.txt`, `public/llms-full.txt`: Unanchored facts.
- `AGENTS.md`: the screenshot rule.
