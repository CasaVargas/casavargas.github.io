# AGENTS.md — casavargas.app

## Project

Astro 5 static site, plain CSS (no framework). Deployed to GitHub Pages at
casavargas.app on every push to `main` (`.github/workflows/deploy.yml`) —
**merging to `main` is a production deploy**. `origin` is GitHub and is what
deploys; `gitea` is a mirror.

`PLAN.md` holds the design spec. Its first section (plain, product-first,
2026-11) is the current look; the 2026-09 editorial catalogue below it still
governs routes, facts, claims and screenshots. Read it before changing layout, art direction or product claims.

## Commands

- `npm run dev` — local dev server
- `npm run build` — production build to `dist/`
- `npm run preview` — serve the production build
- `node scripts/og-cards.mjs` — re-render the Open Graph cards in `public/og/`
  (needs Google Chrome). Run it after changing a product name or tagline.
- `BEZELS_DIR=… node scripts/bezel-shots.mjs` — set the iPhone screenshots in
  Apple's official bezel (`*-bezel.webp` beside each original; import those).
  Needs Apple's Bezel-iPhone-18.dmg unpacked locally (default
  `/Volumes/DATA/Apple-Bezels-2026-10`). Apple's license forbids committing the
  bezels themselves; only flattened shots ship, with nothing drawn around them.

**Verify against `npm run preview`, not `npm run dev`.** The dev server
generates image transforms on demand, so lazy images below the fold read as
broken when they are fine.

## Architecture

```
src/
  data/work.ts              single source of truth: every product, its facts,
                            homepage plate, index row, footer link, JSON-LD
  layouts/
    Layout.astro            <head>, SEO tags, fonts (+ LCP font preloads)
    CaseStudy.astro         the whole /work/<slug>/ page, driven by props + slots
  pages/
    index.astro             homepage
    work/index.astro        the full index
    work/<slug>.astro       one thin content file per case study
    blog/                   notes (Markdown in src/content/blog/)
    404.astro
  components/
    home/                   Lead (the launch product), Apps, About, LatestNotes
    WorkIndex.astro         the index table on /work/
    figures/                typographic diagrams for products without screenshots
    ui/Frame, Phone, Shot   screenshot wells; Composition lays out a plate
    ui/Facts                the spec table used everywhere instead of "a · b · c"
  assets/<slug>/            ALL screenshots — imported, never referenced by URL
public/og/                  Open Graph cards (generated), llms.txt, favicons
public/nimbus/              the Nimbus product page: a standalone static page copied
                            from the Nimbus repo's site/ folder (PLAN.md §8). Not Astro.
public/stumper/, public/sofa-showdown/
                            coming soon pages: standalone static pages with their own
                            look, fonts (OFL, self-hosted) and art. Not Astro.
```

`/stumper/` and `/sofa-showdown/` are announced in `comingSoon` in `work.ts`
(homepage, index). There is no sign-up service: their buttons open an email to
hello@casavargas.app until each page's `BETA` constant holds the app's
TestFlight public link, and then they offer the beta. TestFlight keeps the
tester limit, so never write that a sign-up or a seat was saved. No dates or
prices. The TV captures' join codes were replaced with the page's own address;
do the same to any new capture. `/stumper/turn` is a link the Stumper app
shares, so leave that path free. Neither repo may enable GitHub Pages, or it
could claim the path. When either app ships, follow "Adding a product".

Redirects for the old app URLs (`/streamline`, `/onescribe`,
`/debrid-downloader` → `/work/…/`) live in `astro.config.mjs`. Streamline was
renamed Cathode TV on 2026-09-26; `/streamline` and `/work/streamline` both
redirect to `/work/cathode-tv/`.

**`/beltr` cannot be a route on this site.** GitHub Pages redirects it to
beltr.app because the Beltr repo's Pages custom domain claims that path. Before
adding any top-level route, check that `curl -sI https://casavargas.app/<route>`
does not 301 off-site.

## Art direction (PLAN.md §P3)

- Plain and product-first: say what each app is and where to get it. No
  conceit, no company tagline, no "studio" or "case study" in visible copy.
- Colour follows the system (`prefers-color-scheme`), no toggle. Neutral
  grounds, no gradients or glows. Tokens are CSS custom properties in
  `src/styles/global.css`, each with a light and a dark value. Use them; don't
  hardcode colours. `--color-ink-3` is the weakest text value that clears WCAG
  AA on both grounds in both schemes.
- The system face only (`--font-sans`), weights 400 and 600/650. No web fonts,
  no serif, no all-caps labels, no eyebrows. Monospace only for commands a
  reader copies.
- `.button` only where there is something to get (a download, a store, the
  source). Everything else is an underlined `.textlink`.
- No motion on load. Hover changes colour, nothing moves.
- The homepage leads with one product: `lead` in `src/data/work.ts`. Change it
  there when the next launch comes.
- `/nimbus/` is a static page in `public/nimbus/` with its own stylesheet, in
  the same system face. Leave it self-contained.

## Adding a product

1. Add an entry to `src/data/work.ts`: `slug`, `name`, `what` (≤10 words),
   `tagline`, `group` (`available` / `open-source` / `workshop`), `runsOn`,
   `builtWith`, `price` (omit while in development), `links`, optional `icon`,
   optional `plate` (only if it has honest, publishable screenshots), optional
   `highlight` (workshop band), `parent` for companion apps.
2. Put screenshots in `src/assets/<slug>/` and import them.
3. Create `src/pages/work/<slug>.astro` with the `CaseStudy` layout: `intro`,
   `problem`, `features`, `engineering`, optional `record` (verifiable numbers
   only), `closing`, `schema`, and a `lead` or `figure` slot.
4. Add a card to `scripts/og-cards.mjs` and run it. Update `public/llms.txt`
   and `public/llms-full.txt`.
5. The homepage, index, footer and sitemap pick it up automatically.

## Claims go stale — check them against the product's own site

This site has shipped stale claims three times. The product's public site or
store listing is the source of truth for every claim; repos are a source for
engineering detail only. Each case-study file opens with a comment listing what
it must never say — keep those lists current.

## Screenshots carry claims — open every one before shipping it

Marketing imagery embeds text that goes stale independently of the page, and it
is invisible to grep, diffing and CI. Rejected so far, and why:

- Beltr `cinematic-bigscreen`, `phone-native-sing`, `practice-mode`,
  `ui-word-timing`, `phone-native-playing`: a stale "Demucs… thirty seconds" lyric.
- Beltr `ui-library`, `ui-processing` (the old site's `processing.webp`),
  `Beltr-Dash`: a LAN join URL; `processing` also said "about 5 min left".
- OneScribe shots with real brands (United, H-E-B, CVS/BCBS, Opus One) — use
  the fictional-data captures in the OneScribe repo's `AppStoreAssets/captures/`.
- Cathode TV (formerly Streamline): never use captures of a real provider's lineup; network logos and
  copyrighted shows read as redistributed channels. The shots here come from a
  fictional demo lineup with Big Buck Bunny (CC BY 3.0, credited on the plate).
  Runbook: Tolaria `cathodetv-marketing-screenshots-runbook`; the generator
  lives in the marketing repo at `cathodetv/demo-lineup/`.
- DebridDownloader: the screenshots here are the real UI rendered with mocked
  IPC and neutral data (Linux installers), captured with headless Chrome. Its
  icon is the emerald chevron mark from the DebridDownloader repo
  (`assets/brand/`, 2026-09), not the stock Tauri logo it used to ship.
- Deckle: the real React UI with mocked Tauri IPC, public-domain novels with
  Standard Ebooks' public-domain covers (CC0 compositions of public-domain
  paintings; the 1905 Little Nemo page is from Wikimedia Commons), and a
  plausibly named Kindle. Never the
  repo's `docs/screenshots/`: they show test fixtures and "(fake)"/"(sim)"
  devices. Deckle has no domain, so `/deckle/` is its product page (PLAN.md §13);
  never enable GitHub Pages on `CasaVargas/deckle`, or it claims that path.
  The 0.11 app shots (2026-11-02: welcome, delivery, koreader, books-comic,
  recaps) came from a throwaway Vite entry in the Deckle repo that stubs its
  `api` object and renders the real `<App />` in dark mode at 1440×900, captured
  by headless Chrome at 2×; the puzzle pages are PDF pages from
  `deckle puzzles …` rendered with a PDFKit script. Runbook: Tolaria
  `deckle-release-site-update-runbook`. `/deckle/whats-new/` is the release
  notes page; rewrite it for each version, moving the old one into "Earlier".
  The feature cards in `src/assets/deckle/cards/` (and `/og/deckle-hero.jpg`)
  are the marketing repo's `deckle/feature-cards/*.png`, rendered there from
  their HTML sources; change them there and copy, never edit the PNGs. The
  0.12 product page (2026-11-03) leads with them, fun first (a crossword about
  anything, puzzle books in ink, the back pages, comics, the AI on your Mac),
  then the paper, then the housekeeping; `Card.astro` is their frame.
- Unanchored: the repo's `docs/img/print-dark.png`, `viewer-dark.png` and
  `control-dark.png`, the
  real dashboard against the simulated M5 from the project's lab (the address
  shown is the simulator's). Every placement is captioned as simulated, never
  as a real printer. Its icon is the nozzle anchor from the repo's `docs/brand/` (2026-12):
  `src/assets/icons/unanchored.png` is `icon-orange-256.png`, and the
  `/unanchored/` and `/work/unanchored/` tab icon is `public/unanchored/favicon.svg`,
  the simplified small version. Copy new versions from the repo; don't redraw it. Unanchored has no
  domain, so `/unanchored/` is its product page (PLAN.md §18); never enable
  GitHub Pages on `CasaVargas/Unanchored`, or it claims that path. Print control is
  simulation only: never write that it controls a printer without saying so.

## SEO

Every page has a canonical URL, OG and Twitter tags, and JSON-LD (Organization,
ItemList, SoftwareApplication/MobileApplication per shipped product,
BreadcrumbList, BlogPosting). `public/llms.txt` summarises the site for AI
crawlers and `public/llms-full.txt` carries the fuller per-product facts —
keep `llms.txt` in step with `work.ts`, and `llms-full.txt` in step with the
case studies it is drawn from (prices, platforms, `record` numbers).

## Before saying it works

- `npm run build` clean
- No image over 200 KB on the wire
- No horizontal document overflow at 390 px (`scrollWidth === clientWidth`,
  measured — not hidden)
- Lighthouse accessibility, best practices and SEO 100
- Every screenshot opened and read
