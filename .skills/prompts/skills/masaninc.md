# masaninc — project skill playbook

Agent playbook for the MASAN Inc. company website. Prime source:
`.muse/skills/masaninc/SKILL.md`; repo guides `AGENTS.md`,
`CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `docs/SETUP.md`.

## What it is

The MASAN Inc. company website, live at https://masaninc.com. Repo
`patron29/masaninc` (public), default branch `main`. Plain static site:
four hand-written HTML pages and one shared CSS file. No framework, no
build step, no JavaScript, no backend, no database, no tests, no
package.json, no environment variables, no secrets. Vercel serves the
repo as-is; pushing to `main` auto-deploys to masaninc.com. No staging.

## Stack

- HTML + CSS only (GitHub reports language HTML).
- Hosting: Vercel, no framework preset, no build command, no output
  directory, no env vars. No `vercel.json`; Vercel is dashboard-configured.
- Contact is email only: `mailto:info@masaninc.com`. No form, no backend.

## Where things live

```text
index.html            # Home            -> /
about/index.html      # About           -> /about/
services/index.html   # Services        -> /services/
contact/index.html    # Contact         -> /contact/
styles.css            # single shared stylesheet (51,760 bytes, verified Dec 12, 2026)
favicon.svg / favicon.ico / favicon-16x16.png / favicon-32x32.png
apple-touch-icon.png  # favicon assets, referenced on every page
```

One folder per page, each with its own `index.html`. No other source
folders. No assets folder, no test folders, no config files.

## Exact commands

No install, build, test, or lint command exists. Preview locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000/ and visit /, /about/, /services/, /contact/
```

All four pages plus `/styles.css` must return HTTP 200. Deploy is push
to `main` — **never push unless the task explicitly says to.**

## Conventions that must not drift

- Header/footer copied by hand on all four pages; shared-markup edits
  go on all four in the same commit.
- Nav active state: current link carries `class="active"` **and**
  `aria-current="page"`; exactly one per page.
- Links are root-relative (`/about/`, `/styles.css`).
- Logo is CSS, not an image tag: zero `<img>` tags; one base64 data URI
  in the shared `.brand-logo, .hero-logo` rule. Never duplicate it.
- No dead CSS: component leaves HTML, its CSS leaves too.
- Copy stays deliberately generic (see prohibitions); commit messages
  short, imperative, one change per commit.

## Verification checklist (before calling any change done)

1. All four pages + `/styles.css` return HTTP 200 locally.
2. Every page's nav links to all four pages; exactly one
   `aria-current="page"` per page.
3. No new external links, no new `<img>` tags.
4. Copy still generic (generic-copy grep: zero real hits).
5. If `styles.css` changed: logo data URI appears exactly once.

## What NOT to do

- Do not make copy specific (no RAL/caregiver/state-name terms).
- Do not re-add a team page, staff names, or team CSS.
- Do not add a backend, form, framework, build tool, or dependencies.
- Do not add secrets or environment variables. Do not invent deploy config.
- Do not push to GitHub unless the task explicitly says to.

## Known deferred gaps (owner-undecided, do not add unasked)

No Open Graph / Twitter Card tags, no `theme-color`, no `robots.txt`,
no `sitemap.xml` (per `docs/ARCHITECTURE.md`). Share image undecided:
`apple-touch-icon.png` (180x180) is the only raster logo and is small
for social sharing.
