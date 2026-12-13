# maybeworking.fyi

Personal site for [maybeworking.fyi](https://maybeworking.fyi). Built with a Nausicaä / Sea of Corruption pixel art aesthetic — each page has its own biome theme (toxic jungle, mossy field, ruins).

## Stack

- [11ty (Eleventy)](https://www.11ty.dev/) — static site generator
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) — pixel headings
- [Lora](https://fonts.google.com/specimen/Lora) — body serif
- Hosted on [Cloudflare Pages](https://pages.cloudflare.com)
- Domain via [Porkbun](https://porkbun.com)

## Structure

```
src/
├── _includes/
│   └── base.html     base layout
├── css/
│   └── style.css     palette, biomes, pixel art
├── img/              SVG pixel art environment panels
├── index.md          home
├── about.md          about (mossy biome)
├── now.md            now page (ruins biome)
└── links.md          links (unused)
```

## Local dev

```bash
npm install
npm start
# → http://localhost:8080
```

## Deploy

Push to `main` — Cloudflare Pages watches the GitHub repo via webhook. On every push it clones the repo, runs `npm run build`, and deploys the output `_site/` folder to its global CDN. No manual steps, no servers to manage. A full deploy takes roughly 30-60 seconds from push to live.

```
┌─────────────────────────────────────────────────────────────┐
│                        local dev                            │
│                                                             │
│   edit src/*.md / css/style.css                             │
│           │                                                 │
│           ▼                                                 │
│       npm start  ──→  localhost:8080  (preview)             │
└───────────────────────────┬─────────────────────────────────┘
                            │  git push origin main
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                        GitHub                               │
│                                                             │
│   maybeworking/maybeworking-front  (main branch)            │
└───────────────────────────┬─────────────────────────────────┘
                            │  webhook trigger
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare Pages CI                       │
│                                                             │
│   1. clone repo                                             │
│   2. npm install                                            │
│   3. npm run build  ──→  eleventy  ──→  _site/              │
│   4. deploy _site/ to Cloudflare CDN                        │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Cloudflare CDN (global)                   │
│                                                             │
│   maybeworking.fyi          ← DNS managed in Cloudflare     │
│   blog.maybeworking.fyi     ← future subdomain              │
└─────────────────────────────────────────────────────────────┘
```

## License

MIT
