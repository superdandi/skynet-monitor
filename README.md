# SKYNET//MONITOR :: CLASSIFIED DOSSIER

An experimental literature piece disguised as an ncurses-style AI threat dashboard.

The app presents fictional AI risk data as a classified terminal instrument: threat boards, dossiers, field notes, transmission fragments, live logs, redactions, CRT effects, and multilingual interface text.

**Languages:** [English](#english) · [Español](#español)

[![Live Demo](https://img.shields.io/badge/LIVE-DEMO-00ff41?style=for-the-badge&logo=githubpages&logoColor=white)](https://superdandi.github.io/skynet-monitor/)

---

## English

### Design Canon

The look, feel, and writing voice are defined in [DESIGN.md](./DESIGN.md).

Future agents and contributors should also read [AGENTS.md](./AGENTS.md) before changing UI, copy, data, or motion.

### Tech Stack

- Next.js 14
- React 19
- TypeScript
- Tailwind CSS
- pnpm
- lightweight local i18n via `i18n-react`

### Project Structure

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

### Getting Started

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

### Development Notes

- Keep the first screen as the artifact. Do not add a marketing landing page.
- Preserve English, Spanish, and French support for user-facing text.
- Keep the dashboard compact, terminal-native, and operational.
- Use motion sparingly: cursor blink, scanline, redaction, typewriter, subtle corruption.
- Treat copy as part of the interface, not explanatory decoration.

### Data Pipeline

`scripts/scraper.py` writes `public/data/dashboard.json` from public sources:
seven security RSS feeds (The Hacker News, BleepingComputer, Ars Technica,
The Register, Schneier, Threatpost, CyberScoop), the HackerNews search API,
and recent OSV.dev advisories for AI/ML packages. No API keys. Items must match
both an AI term and an incident term; noise is dropped on sight. Company scores,
judgment-day level, threat vectors, and valuations are recomputed each run.

The feed is read by `app/page.tsx` from `NEXT_PUBLIC_DATA_URL` and polled by the
dashboard. The fiction stays fictional; the headlines do not.

### Deployment

Live: https://superdandi.github.io/skynet-monitor/

`Scrape & Deploy` is the automated pipeline (every 6 hours, plus manual
dispatch). It scrapes, commits changed data, builds with the repository base
path, then uploads and publishes a Pages artifact via the official
`deploy-pages` action. The build checks out `main` when its step starts so it
includes the data commit made seconds earlier by the scrape job. The site's
Pages source is set to **GitHub Actions**, so pushes to the `gh-pages` branch
are not published — artifact deployment is the only path that reaches the live
URL.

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

---

## Español

### Canon de diseño

La estética, la sensación y la voz de escritura están definidas en [DESIGN.md](./DESIGN.md).

Los futuros agentes y colaboradores también deberían leer [AGENTS.md](./AGENTS.md) antes de cambiar UI, copy, datos o movimiento.

### Stack técnico

- Next.js 14
- React 19
- TypeScript
- Tailwind CSS
- pnpm
- i18n local liviano vía `i18n-react`

### Estructura del proyecto

```txt
app/
  page.tsx              Bootstrapping de locale y render de nivel superior
  globals.css           Setup de Tailwind más efectos CRT, redacción y movimiento
components/
  skynet-dashboard.tsx  Experiencia principal del dashboard terminal
data/
  skynet-data.ts        Datos ficticios de amenaza y contenido localizado
lib/
  i18n.tsx              Proveedor de locale, etiquetas y helpers de traducción
```

### Primeros pasos

Instalar dependencias:

```bash
pnpm install
```

Correr el servidor de desarrollo local:

```bash
pnpm dev
```

Build de producción:

```bash
pnpm build
```

Chequeos de TypeScript:

```bash
pnpm exec tsc --noEmit
```

### Notas de desarrollo

- Mantené la primera pantalla como el artefacto. No agregues una landing de marketing.
- Preservá el soporte de inglés, español y francés para el texto visible.
- Mantené el dashboard compacto, nativo de terminal y operativo.
- Usá movimiento con moderación: cursor parpadeante, scanline, redacción, máquina de escribir, corrupción sutil.
- Tratá el copy como parte de la interfaz, no como decoración explicativa.

### Pipeline de datos

`scripts/scraper.py` escribe `public/data/dashboard.json` a partir de fuentes públicas:
siete feeds RSS de seguridad (The Hacker News, BleepingComputer, Ars Technica,
The Register, Schneier, Threatpost, CyberScoop), la API de búsqueda de HackerNews
y avisos recientes de OSV.dev para paquetes de IA/ML. Sin API keys. Cada ítem debe
coincidir con un término de IA y un término de incidente; el ruido se descarta al
instante. Los scores de empresas, el nivel de juicio final, los vectores de amenaza
y las valuaciones se recalculan en cada corrida.

`app/page.tsx` lee el feed desde `NEXT_PUBLIC_DATA_URL` y el dashboard lo consulta
periódicamente. La ficción sigue siendo ficción; los titulares no.

### Deployment

Live: https://superdandi.github.io/skynet-monitor/

`Scrape & Deploy` es el pipeline automático (cada 6 horas, más dispatch manual).
Scrapea, commitea los datos que cambiaron, construye con el base path del
repositorio y después sube y publica un artifact de Pages mediante la acción
oficial `deploy-pages`. El build hace checkout de `main` cuando arranca su paso,
así incluye el commit de datos que el job de scrape hizo segundos antes. La fuente
de Pages del sitio está en **GitHub Actions**, por lo que los pushes a la rama
`gh-pages` no se publican — el deploy por artifact es el único camino que llega a
la URL live.

`Deploy GitHub Pages` es solo manual. Existe para rebuilds sin scraping y usa el
mismo base path y la misma data URL. A propósito no tiene trigger `push`: dos
workflows de publicación sobre un mismo sitio de Pages se pelean por el artifact
y gana el último que escribe.

Para correr cualquiera de los dos pipelines en local:

```bash
pip install httpx beautifulsoup4 lxml
python scripts/scraper.py
NEXT_PUBLIC_BASE_PATH=/skynet-monitor \
NEXT_PUBLIC_DATA_URL=/skynet-monitor/data/dashboard.json \
pnpm build
```

El link del proyecto v0 anterior es:

```txt
https://v0.app/chat/fHlFe78y9VL
```
