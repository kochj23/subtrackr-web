# subtrackr-web

Marketing website for **[SubTrackr](https://github.com/bscott/subtrackr)** — a
self-hosted, privacy-first subscription tracker.

Built with [Astro](https://astro.build) as a static site and deployed to
[subtrackr.xyz](https://subtrackr.xyz) via GitHub Pages.

## Tech stack

- **Astro 5** (static output, no client framework)
- Plain CSS with design tokens (the "Deep Ocean" palette) defined in
  `src/layouts/Base.astro`
- Google Fonts: DM Serif Display, DM Sans, JetBrains Mono

## Project structure

```text
/
├── public/              # static assets (favicon, logo, CNAME)
├── src/
│   ├── layouts/
│   │   └── Base.astro   # <html> shell: head/meta, global styles, fonts
│   ├── components/      # page sections (Nav, Hero, Features, Themes, …)
│   └── pages/
│       └── index.astro  # the single landing page
└── astro.config.mjs     # site URL + static output config
```

The landing page (`src/pages/index.astro`) composes the section components
inside `Base.astro`.

## Local development

Requires Node.js (18+).

```sh
npm install       # install dependencies
npm run dev       # start the dev server at http://localhost:4321
```

## Commands

| Command           | Action                                        |
| :---------------- | :-------------------------------------------- |
| `npm install`     | Install dependencies                          |
| `npm run dev`     | Start the local dev server (`localhost:4321`) |
| `npm run build`   | Build the production site to `./dist/`        |
| `npm run preview` | Preview the production build locally          |
| `npm run astro`   | Run Astro CLI commands (`astro check`, etc.)  |

## Deployment

Pushes to `main` are built and published to GitHub Pages by
`.github/workflows/deploy.yml`. The custom domain is configured via
`public/CNAME` (`subtrackr.xyz`) and `site` in `astro.config.mjs`.

## Related

- [bscott/subtrackr](https://github.com/bscott/subtrackr) — the SubTrackr
  application itself.
