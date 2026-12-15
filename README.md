# casavargas.app

The source for [casavargas.app](https://casavargas.app), the site for Casa Vargas LLC:
independent software by Jonathan Vargas, bought once or free, with no subscriptions.

It is an Astro 5 static site with plain CSS, published to GitHub Pages. Every push to
`main` deploys (`.github/workflows/deploy.yml`), so merging is a production release.

## Run it

```bash
npm install
npm run dev       # local dev server
npm run build     # production build to dist/
npm run preview   # serve the production build
```

Check changes against `npm run preview`, not the dev server.

## Where things are

- `src/data/work.ts`: every product and its facts, in one place.
- `src/pages/`: the homepage, the `/work/` index and case studies, and the blog.
- `public/`: static files, including the Nimbus page (`public/nimbus/`) and the share
  cards (`public/og/`, re-rendered with `node scripts/og-cards.mjs`).
- `PLAN.md`: the design spec. `AGENTS.md`: conventions for working in this repo.

## The projects

[Nimbus](https://github.com/CasaVargas/Nimbus) ·
[Deckle](https://github.com/CasaVargas/deckle) ·
[DebridDownloader](https://github.com/CasaVargas/DebridDownloader) ·
[Unanchored](https://github.com/CasaVargas/Unanchored) ·
[Beltr](https://beltr.app) ·
[OneScribe](https://apps.apple.com/us/app/onescribe-ai-note-scanner/id6756506734)
