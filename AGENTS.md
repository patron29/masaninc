# AGENTS.md — MASAN Inc. website

Working notes for any agent (or human) editing this repo. Read this before
changing anything.

## What this is

The company website for MASAN Inc., live at https://masaninc.com.
It is a plain static site: hand-written HTML and one shared CSS file.
There is no framework, no build step, no backend, no database, no tests,
no package.json, and no environment variables.

## Stack

- HTML + CSS only. GitHub reports the repo language as HTML.
- Hosting: Vercel, no framework preset, no build command, no output
  directory, no environment variables, custom domain masaninc.com.
  There is no `vercel.json` and no deploy config in the repo; the Vercel
  project is configured in the Vercel dashboard.
- Contact is email only: `mailto:info@masaninc.com`. No form, no backend.

## Layout

- `index.html` — Home (`/`)
- `about/index.html` — About (`/about/`)
- `services/index.html` — Services (`/services/`)
- `contact/index.html` — Contact (`/contact/`)
- `styles.css` — the single shared stylesheet, linked from every page as
  `/styles.css`
- `favicon.svg`, `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`,
  `apple-touch-icon.png` — favicon assets, referenced on every page
- `logo.png` — the MASAN logo, used by `styles.css`
- `robots.txt`, `sitemap.xml` — for search engines
- `README.md` — short repo overview (accurate; keep it that way)
- `docs/` — architecture and setup notes
- `CONTRIBUTING.md` — branch/commit conventions and what not to change

One folder per page, each with its own `index.html`. There are no other
source folders.

## How pages are structured

Every page carries the same header and footer markup, copied by hand
(no templating, no includes):

- Header: a brand link (`class="brand"`, `aria-label="MASAN Inc. home"`)
  pointing to `/`, and a nav with Home / About / Services / Contact.
  The link for the current page gets `class="active"` **and**
  `aria-current="page"`. When you add or rename a page, update the nav
  on **all four pages** and set the active link on the new page.
- Footer: the contact email link, same on every page.
- All internal links are root-relative (`/about/`, `/services/`,
  `/contact/`, `/styles.css`). Keep them that way; relative links break
  when a page moves a level deeper.
- Every page has `lang="en"`, charset, viewport, a unique `<title>`,
  a unique meta description, and all five favicon links.
- There are zero `<img>` tags anywhere. The MASAN logo is a CSS
  background image, `/logo.png` (see below). The only absolute URLs are the
  canonical, `og:url` and sitemap addresses, on `https://www.masaninc.com`
  (the address the live site redirects to).

## styles.css

Single shared stylesheet (191 lines, ~5 KB).
Sections, in order: base/reset, Header, logo rules, Hero, Sections,
Cards, Approach / belief list, CTA band, Contact, Footer.

- The logo: `/logo.png`, loaded once by a combined
  `.brand-logo, .hero-logo` rule (background image/size/repeat/position).
  `.brand-logo` keeps only its own size (52 x 43 px); `.hero-logo` keeps
  only its size (190 x 157 px) and margin. Do **not**
  embed it in the stylesheet again: it held up every page. If the logo
  changes, replace `logo.png`.
- Dead CSS from the removed team page (`.team-grid`, `.team-card`,
  `.avatar`, `.team-card .role`, `.btn-ghost`) was deleted Dec 5, 2026.
  Do not re-add selectors no page uses. If you remove a component from
  the HTML, remove its CSS in the same change.
- There is no team page. Do not re-add one, and do not re-add team CSS.

## Copy rules (owner instruction — do not "fix" these)

The site copy is **deliberately generic**. It says nothing about what
the company does. Specifically:

- No mention of residential assisted living, RAL, residents, caregivers,
  care homes, assisted living, or any state name (including Arizona).
- No team page, no staff names, no partner names.
- Do not make the copy more specific, even if it looks like an omission.
  It is intentional. See `CONTRIBUTING.md` for the full list.

## How to verify a change

There is no build step, no test suite, and no linter. Verify by serving
the folder and loading every page in a browser:

```bash
cd /path/to/masaninc
python3 -m http.server 8000
# then open http://localhost:8000/ and visit /, /about/, /services/, /contact/
```

Or check the same with curl:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/about/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/services/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/contact/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/styles.css
```

Checklist before calling a change done:

1. All four pages return HTTP 200, plus `/styles.css` and the favicon
   assets.
2. Every page's nav still links to all four pages, and exactly one nav
   link per page carries `aria-current="page"` (the current page).
3. No new external links, no new `<img>` tags unless the logo approach
   itself is being changed deliberately.
4. Copy still generic: grep for `residential assisted|RAL|caregiver|
   resident|Arizona|assisted living` and confirm zero real hits
   (the word "General" on the contact page contains "ral" and is a
   false positive).
5. If you touched `styles.css`, confirm `/logo.png` appears
   exactly once (`grep -c "logo.png" styles.css` should print `1`).
6. If you change a title or description, change `og:title` and
   `og:description` on the same page too. A new page also goes in
   `sitemap.xml`.

## Deployment

Push to `main` and Vercel auto-deploys to masaninc.com. There is no
staging environment and no preview step beyond local serving, so verify
locally before pushing. **Do not push unless the task explicitly says
to.** Local changes only, until the owner asks for a push.

## Environment variables and secrets

None. There are no env vars, no API keys, no credentials anywhere in
this repo, and none should ever be added. Never commit a secret. The
only contact detail in the repo is the public email `info@masaninc.com`.

## Conventions

- Change only the files the task needs. Do not reformat untouched files,
  do not "tidy" the whole stylesheet, and do not touch files another
  agent or person is actively editing without checking `git status`
  and `git diff` first.
- Plain hand-written HTML/CSS. No new dependencies, no build tools,
  no JavaScript framework. If a task seems to need one, stop and ask
  the owner first; the static setup is a deliberate choice.
- Keep the shared header/footer identical across pages. Any header or
  footer change goes on all four pages in the same commit.
- Commit messages: short, imperative, one change per commit
  (see `CONTRIBUTING.md`).
