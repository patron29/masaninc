# Architecture — MASAN Inc. website

## Overview

The MASAN Inc. website is a static site: four hand-written HTML pages
and one shared stylesheet, served by Vercel. There is no framework, no
build step, no JavaScript, no backend, no database, and no environment
variables. The entire site is the files in this repo.

- Live: https://masaninc.com
- Repo: `patron29/masaninc`, default branch `main`
- Hosting: Vercel (no framework preset, no build command, no output
  directory, no env vars; configured in the Vercel dashboard — there
  is no `vercel.json` in the repo)

## Folder / page layout

```text
.
├── index.html            # Home            -> /
├── about/index.html      # About           -> /about/
├── services/index.html   # Services        -> /services/
├── contact/index.html    # Contact         -> /contact/
├── styles.css            # single shared stylesheet
├── favicon.svg
├── favicon.ico
├── favicon-16x16.png
├── favicon-32x32.png
├── apple-touch-icon.png
├── README.md
├── AGENTS.md
├── CONTRIBUTING.md
└── docs/
    ├── ARCHITECTURE.md   # this file
    └── SETUP.md          # local preview + deploy flow
```

One folder per page, each with its own `index.html`, so clean URLs
(`/about/`) work with no routing config. There are no other source
folders, no assets folder, and no test folders.

## How navigation works

There is no router and no templating. The header and footer markup is
copied verbatim into all four pages by hand.

- Header: brand link (`class="brand"`, `aria-label="MASAN Inc. home"`,
  `href="/"`) plus a nav with Home / About / Services / Contact.
- The current page's nav link carries `class="active"` **and**
  `aria-current="page"`. Exactly one per page.
- Footer: the contact email link (`mailto:info@masaninc.com`), same on
  every page.
- All internal links are root-relative (`/`, `/about/`, `/services/`,
  `/contact/`, `/styles.css`), so pages work at any depth.
- In-page calls to action are plain links: Home links to `/services/`
  ("What we do") and `/contact/` ("Get in touch"); About and Services
  link to `/contact/`.

Consequence: any header, footer, or nav change must be applied to all
four pages in the same commit, or the pages drift apart. There is no
automated check for this — it is a manual discipline (see the
verification checklist in `AGENTS.md`).

## How shared styles work

Every page links the same stylesheet:

```html
<link rel="stylesheet" href="/styles.css">
```

`styles.css` (191 lines, ~52 KB as of Dec 5, 2026) is the only CSS in
the repo. Its sections, in order: base/reset, Header, logo rules,
Hero, Sections, Cards, Approach / belief list, CTA band, Contact,
Footer. There is no CSS preprocessor, no minification, and no
per-page stylesheet.

### The logo

There are zero `<img>` tags anywhere in the site. The MASAN logo is a
CSS background image, embedded in `styles.css` as a base64 PNG data
URI. The URI appears exactly once, in a shared rule:

```css
.brand-logo, .hero-logo {
  /* background-image (the single data URI), size, repeat, position */
}
```

`.brand-logo` (header, 52 x 43 px) and `.hero-logo` (hero, 190 x 157 px)
keep only their own size/margin rules. Before Dec 5, 2026 the URI was
duplicated in both classes and the file was ~99 KB; the dedupe roughly
halved it. Do not duplicate the URI again. The five favicon files
(`favicon.svg`, `favicon.ico`, `favicon-16x16.png`,
`favicon-32x32.png`, `apple-touch-icon.png`) are separate raster/vector
assets referenced by `<link>` tags on every page — they are not the
CSS logo.

### Dead CSS policy

Selectors with no matching HTML are removed, not left in place. The
team-page selectors (`.team-grid`, `.team-card`, `.avatar`,
`.team-card .role`) and `.btn-ghost` were deleted Dec 5, 2026 after the
team page itself was removed (commit `8a3f3a8`). If a component leaves
the HTML, its CSS leaves in the same change.

## Contact

Email only: `info@masaninc.com`, linked with `mailto:` on every page
(five links total across the four pages: footer on each, plus one in
the contact page body). There is no contact form, no backend endpoint,
and no third-party service involved.

## Deployment target

Vercel serves the repo as-is. Push to `main` triggers an automatic
deploy to the custom domain masaninc.com. Because there is no build
step, what is in the repo is exactly what is served — a bad commit is
live within moments, which is why local verification (serve the folder,
load all four pages) is the only gate before pushing. See
`docs/SETUP.md` for the flow.

## Known gaps (minor, deliberate or deferred)

- No Open Graph / Twitter Card tags, no `theme-color`, no `robots.txt`,
  no `sitemap.xml`. These are optional additions; if added, they need
  an owner decision on the share image (`apple-touch-icon.png` at
  180x180 is the only raster logo and is small for social sharing).
- No automated tests, linting, or CI of any kind.
- The GitHub repo description mentions "residential assisted living
  homes" while the site copy deliberately does not. That is intentional
  per the owner's instruction, not a discrepancy to fix.
