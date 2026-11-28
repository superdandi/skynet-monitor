# Skynet Monitor

An experimental literature piece disguised as an ncurses-style AI threat dashboard.

The app presents fictional AI risk data as a classified terminal instrument: threat boards, dossiers, field notes, transmission fragments, live logs, redactions, CRT effects, and multilingual interface text.

## Design Canon

The look, feel, and writing voice are defined in [DESIGN.md](./DESIGN.md).

Future agents and contributors should also read [AGENTS.md](./AGENTS.md) before changing UI, copy, data, or motion.

## Tech Stack

- Next.js 14
- React 19
- TypeScript
- Tailwind CSS
- pnpm
- lightweight local i18n via `i18n-react`

## Project Structure

```txt
app/
  page.tsx              Locale bootstrapping and top-level render
  globals.css           Tailwind setup plus CRT, redaction, and motion effects
components/
  skynet-dashboard.tsx  Main terminal dashboard experience
data/
  skynet-data.ts        Fictional threat data and localized content
lib/
  i18n.tsx              Locale provider, labels, and translation helpers
```

## Getting Started

Install dependencies:

```bash
pnpm install
```

Run the local development server:

```bash
pnpm dev
```

Build for production:

```bash
pnpm build
```

Run TypeScript checks:

```bash
pnpm exec tsc --noEmit
```

## Development Notes

- Keep the first screen as the artifact. Do not add a marketing landing page.
- Preserve English, Spanish, and French support for user-facing text.
- Keep the dashboard compact, terminal-native, and operational.
- Use motion sparingly: cursor blink, scanline, redaction, typewriter, subtle corruption.
- Treat copy as part of the interface, not explanatory decoration.

## Data Pipeline

`scripts/scraper.py` writes `public/data/dashboard.json` from public sources:
seven security RSS feeds (The Hacker News, BleepingComputer, Ars Technica,
The Register, Schneier, Threatpost, CyberScoop), the HackerNews search API,
and recent OSV.dev advisories for AI/ML packages. No API keys. Items must match
both an AI term and an incident term; noise is dropped on sight. Company scores,
judgment-day level, threat vectors, and valuations are recomputed each run.

The feed is read by `app/page.tsx` from `NEXT_PUBLIC_DATA_URL` and polled by the
dashboard. The fiction stays fictional; the headlines do not.

## Deployment

Live: https://superdandi.github.io/skynet-monitor/

`Scrape & Deploy` is the automated pipeline (every 6 hours, plus manual
dispatch). It scrapes, commits changed data, builds with the repository base
path, then uploads and publishes a Pages artifact via the official
`deploy-pages` action. The build checks out `main` when its step starts so it
includes the data commit made seconds earlier by the scrape job. The site's
Pages source is set to **GitHub Actions**, so
pushes to the `gh-pages` branch are not published — artifact deployment is the
only path that reaches the live URL.

`Deploy GitHub Pages` is manual-only. It exists for rebuilds without scraping
and uses the same base path and data URL. It deliberately has no `push`
trigger: two publishing workflows on one Pages site fight over the artifact,
and the last writer wins.

To run either pipeline locally:

```bash
pip install httpx beautifulsoup4 lxml
python scripts/scraper.py
NEXT_PUBLIC_BASE_PATH=/skynet-monitor \
NEXT_PUBLIC_DATA_URL=/skynet-monitor/data/dashboard.json \
pnpm build
```

The previous v0 project link is:

```txt
https://v0.app/chat/fHlFe78y9VL
```
