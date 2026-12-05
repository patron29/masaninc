# masaninc — agent playbook

## What it is

The MASAN Inc. company website, live at https://masaninc.com.
Repo: `patron29/masaninc` (public), default branch `main`, HEAD
`9395cd40` as of the Dec 5, 2026 bootstrap. Local checkout:
`~/workspace/masaninc-checkout`.

It is a plain static site: four hand-written HTML pages and one shared
CSS file. No framework, no build step, no JavaScript, no backend, no
database, no tests, no package.json, no environment variables, no
secrets. Vercel serves the repo as-is; pushing to `main` auto-deploys
to masaninc.com. There is no staging environment.

## Stack

- HTML + CSS only (GitHub reports language HTML).
- Hosting: Vercel, no framework preset, no build command, no output
  directory, no env vars. No `vercel.json` in the repo; Vercel is
  configured in the dashboard.
- Contact is email only: `mailto:info@masaninc.com`. No form, no
  backend.

## Where things live

```text
index.html            # Home            -> /
about/index.html      # About           -> /about/
services/index.html   # Services        -> /services/
contact/index.html    # Contact         -> /contact/
styles.css            # single shared stylesheet (191 lines, ~52 KB)
favicon.svg / favicon.ico / favicon-16x16.png / favicon-32x32.png
apple-touch-icon.png  # favicon assets, referenced on every page
README.md             # short overview (accurate)
AGENTS.md             # working notes for agents — read first
CONTRIBUTING.md       # branch/commit conventions, what not to change
docs/ARCHITECTURE.md  # layout, nav, styles, deployment
docs/SETUP.md         # local preview + deploy flow
```

One folder per page, each with its own `index.html`. No other source
folders. No assets folder, no test folders, no config files.

## Exact commands (or lack thereof)

There is no install, build, test, or lint command — none exist.

Preview locally (the only verification that exists):

```bash
cd ~/workspace/masaninc-checkout
python3 -m http.server 8000
# open http://localhost:8000/ and visit /, /about/, /services/, /contact/
```

Or curl the same:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/about/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/services/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/contact/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/styles.css
```

All five should return `200`. Stop the server with `Ctrl+C` when done.

Deploy: push to `main` and Vercel auto-deploys. **Never push unless
the task explicitly says to.** Local changes only by default.

## Conventions

- **Header/footer are copied by hand on all four pages.** There is no
  templating. Any header, footer, or nav change must be made on all
  four pages in the same commit.
- **Nav active state:** the current page's nav link carries
  `class="active"` **and** `aria-current="page"`. Exactly one per page.
- **Links are root-relative** (`/about/`, `/styles.css`). Keep them
  that way.
- **One shared stylesheet.** No per-page CSS, no preprocessor, no
  minification. Sections in order: base/reset, Header, logo rules,
  Hero, Sections, Cards, Approach / belief list, CTA band, Contact,
  Footer.
- **The logo is CSS, not an image tag.** There are zero `<img>` tags.
  The logo is a base64 PNG data URI in `styles.css`, appearing exactly
  once in a shared `.brand-logo, .hero-logo` rule. `.brand-logo` is
  52 x 43 px (header); `.hero-logo` is 190 x 157 px (hero). Never
  duplicate the URI — the file was ~99 KB before the Dec 5, 2026
  dedupe and roughly half of it was the duplicated logo.
- **No dead CSS.** If a component leaves the HTML, its CSS leaves in
  the same change.
- **Change only the files the task needs.** Check `git status` and
  `git diff` before writing, so you do not clobber another agent's
  uncommitted edits. Never reformat untouched files.
- **Commit messages:** short, imperative, one change per commit, e.g.
  `Add aria-current to active nav links`.

## Common tasks

- **Copy edit on one page:** edit that page's `index.html` only, then
  serve locally and check all four pages still load. Copy must stay
  generic (see "What NOT to do").
- **Header/nav/footer change:** edit all four pages identically in one
  commit. Verify exactly one `aria-current="page"` per page
  (`grep -c "aria-current" *.html */index.html` — each file should
  print `1`).
- **CSS change:** edit `styles.css` only. Verify the logo data URI
  still appears exactly once (`grep -c "data:image" styles.css`
  should print `1`) and all four pages still load.
- **New page:** create `newpage/index.html` copying the header/footer
  from an existing page, add it to the nav on all four pages plus
  itself (with `aria-current="page"` on its own link), link
  `/styles.css` and all five favicon assets, give it a unique
  `<title>` and meta description. Do not invent a new nav structure.
- **Favicon/logo change:** favicon files are standalone assets
  referenced by `<link>` tags on every page; the CSS logo is the single
  data URI in the shared rule. Replace one or the other, not both, and
  verify every page after.

## Verification checklist (before calling any change done)

1. All four pages + `/styles.css` return HTTP 200 from a local server.
2. Every page's nav links to all four pages; exactly one
   `aria-current="page"` per page.
3. No new external links, no new `<img>` tags (unless the change is
   deliberately about the logo approach).
4. Copy still generic: `grep -riE "residential assisted|RAL|caregiver|
   resident|Arizona|assisted living"` across the HTML — zero real hits
   (the word "General" on the contact page contains "ral" and is a
   false positive).
5. If `styles.css` changed: logo data URI appears exactly once.

## What NOT to do

- **Do not make the copy specific.** The site deliberately says
  nothing about what the company does. Never add residential assisted
  living, RAL, residents, caregivers, care homes, assisted living, or
  any state name (including Arizona). This is an owner instruction, not
  an omission to fix.
- **Do not re-add a team page.** It was removed (commit `8a3f3a8`).
  No team page, no staff/partner names, no team CSS (`.team-grid`,
  `.team-card`, `.avatar` were deleted Dec 5, 2026).
- **Do not add a backend, form, JavaScript framework, build tool, or
  dependencies.** The static setup is deliberate. If a task seems to
  need one, stop and ask the owner.
- **Do not add secrets or environment variables.** There are none and
  none should ever be added. Never commit a secret.
- **Do not invent deploy config.** There is no `vercel.json`; Vercel
  is configured in the dashboard.
- **Do not push to GitHub** unless the task explicitly says to.
- **Do not overwrite or reformat files another agent is editing.**
  Check `git status` / `git diff` first.

## Known state (verified Dec 5, 2026, in the working tree)

- Dead team CSS (`.team-grid`, `.team-card`, `.avatar`, `.btn-ghost`)
  removed; logo data URI deduped to a single occurrence
  (`styles.css` 99,527 → 51,760 bytes); `aria-current="page"` on the
  active nav link of all four pages. These edits are **uncommitted**
  in the working tree (5 files modified vs HEAD `9395cd40`); nothing
  has been pushed. Do not re-apply them — verify with
  `git status` / `git diff` instead.
- Known minor gaps, not yet decided by the owner: no Open Graph /
  Twitter Card tags, no `theme-color`, no `robots.txt`, no
  `sitemap.xml`. Do not add these unasked; the share image is an open
  question (`apple-touch-icon.png` at 180x180 is the only raster logo
  and is small for social sharing).
- The GitHub repo description mentions "residential assisted living
  homes" while the site copy deliberately does not. Intentional, not
  a discrepancy to fix.
