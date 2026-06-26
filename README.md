# Nyra — Static Build (MP025 Hackathon)

A zero-build, framework-free HTML/CSS/JS implementation of the Nyra landing
page. Designed to be read top-to-bottom by judges.

## File map

```
nyra-static/
├── index.html        ← Markup, in clearly commented sections
├── css/styles.css    ← All styling, tokens + component blocks
├── js/app.js         ← Theme toggle, pricing matrix, bento
├── robots.txt        ← Allows all crawlers
├── sitemap.xml       ← Single-page sitemap (relative URL)
└── README.md
```

## How to run

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

No build step. No dependencies. No bundler.

## Where each piece lives

| Section in page         | HTML block in `index.html`                    | JS hook in `app.js`     |
|-------------------------|-----------------------------------------------|--------------------------|
| Header + theme toggle   | `<!-- HEADER / NAVIGATION -->`                | §1 Theme toggle          |
| Hero + terminal visual  | `<!-- HERO -->`                               | —                        |
| Logo bar                | `<!-- LOGO BAR -->`                           | —                        |
| Product demo            | `<!-- PRODUCT DEMO -->`                       | —                        |
| Features bento          | `<!-- FEATURES -->`                           | §3 Bento active state    |
| Pricing matrix          | `<!-- PRICING MATRIX -->`                     | §2 Pricing matrix        |
| Testimonials            | `<!-- TESTIMONIALS -->`                       | —                        |
| CTA                     | `<!-- CTA -->`                                | —                        |
| Footer                  | `<!-- FOOTER -->`                             | §4 Footer year           |

## Design system

Palette (MP025):

| Token       | Hex       | Use                          |
|-------------|-----------|------------------------------|
| Arctic      | `#F1F6F4` | Light background / text-on-dark |
| Mystic Mint | `#D9E8E2` | Soft surfaces, active hint   |
| Forsythia   | `#FFC801` | Primary accent / CTA highlight |
| Saffron     | `#FF9932` | Warm secondary accent        |
| Nocturnal   | `#114C5A` | Primary brand (light mode)   |
| Noir        | `#172B36` | Body text / dark background  |

All tokens are defined as CSS custom properties at `:root` and remapped under
`html.dark` for dark mode.

Type: JetBrains Mono (display + UI accents) + Inter (body).

## Accessibility

- Skip-link to `#main` (visible on focus)
- Visible `:focus-visible` rings on every interactive element
- Semantic landmarks: `<header> <main> <section> <footer>`, `aria-labelledby` on each section
- `aria-pressed` on the theme toggle, `aria-selected` on pricing segmented controls
- Respects `prefers-reduced-motion`
- Color contrast checked against the MP025 palette (all body text ≥ 4.5:1)

## SEO hygiene

- Unique, descriptive `<title>` and `<meta name="description">`
- Open Graph + Twitter Card metadata
- `<link rel="canonical" href="/">` (relative — safe to deploy under any domain)
- JSON-LD `Organization` schema
- `robots.txt` allowing crawl, `sitemap.xml` with the home route
- One `<h1>`, semantic heading order, descriptive link text
- `lang="en"`, `viewport`, `theme-color`
- Mobile-responsive layout

## Features built (per brief)

1. **Pricing Matrix** — currency switch (USD/EUR/INR) + billing toggle
   (Monthly / Annual −20%). Logic in `app.js §2`.
2. **Bento → Accordion responsive grid** — desktop bento layout collapses
   to a stacked card list under 768px. Active card persists across breakpoints.
3. **Theme toggle** — light/dark, persisted in `localStorage`, no flash on load.
4. **Product demo panel** — colorful agent-graph visual rendered in pure CSS/SVG.

## License

MIT — feel free to fork.
