# Contributing to the MASAN Inc. website

This is a small static site (HTML + CSS, no build step, hosted on Vercel).
Contributions are welcome, but the site's copy rules are strict and
deliberate — read the "What not to change" section before you start.

## Getting started

1. Clone the repo and serve it locally — see `docs/SETUP.md`. You need
   nothing beyond a browser and any static file server (for example
   `python3 -m http.server`).
2. Work on a branch. Do not commit directly to `main` unless the owner
   asked you to.

## Branch and commit conventions

- Branch names: short, kebab-case, describing the change, e.g.
  `fix-nav-aria-current`, `update-services-copy`, `add-og-tags`.
- One change per commit. A header/nav change that touches all four pages
  is one change (the header is shared markup); a copy edit plus a CSS
  refactor is two commits.
- Commit messages: short, imperative, present tense, e.g.
  `Add aria-current to active nav links`, `Remove dead team CSS`.
  No emoji, no "WIP" commits on `main`.
- Push to `main` only when the owner has asked for a deploy. Vercel
  auto-deploys every push to `main` straight to masaninc.com, and there
  is no staging environment.

## Checks to run before submitting

There is no build, test suite, or linter. Run the manual checks in
`AGENTS.md` ("How to verify a change") and confirm all of them:

1. Serve the folder locally and load all four pages (`/`, `/about/`,
   `/services/`, `/contact/`) plus `/styles.css` — all HTTP 200.
2. Every page's nav links to all four pages; exactly one nav link per
   page carries `aria-current="page"` (the current page).
3. No new external links and no new `<img>` tags, unless the change is
   deliberately about the logo approach.
4. Copy is still generic — see "What not to change" below. Grep for
   `residential assisted|RAL|caregiver|resident|Arizona|assisted living`
   and confirm zero real hits (the word "General" on the contact page
   contains "ral" and is a false positive).
5. If you touched `styles.css`, `/logo.png` appears exactly once
   (`grep -c "logo.png" styles.css` prints `1`).

## What not to change

These are owner instructions, not oversights. Do not "fix" them.

- **Do not make the copy specific.** The site deliberately says nothing
  about what the company does. Never add mentions of residential
  assisted living, RAL, residents, caregivers, care homes, assisted
  living, or any state name (including Arizona).
- **Do not re-add a team page.** The team page was removed
  (commit `8a3f3a8`). Do not add a team page, staff names, partner
  names, or team CSS (`.team-grid`, `.team-card`, `.avatar` were
  deleted Dec 5, 2026 — do not restore them).
- **Do not add a backend, form, or JavaScript framework.** Contact is
  email only (`info@masaninc.com`). The static setup is deliberate.
- **Do not add secrets or environment variables.** There are none in
  this repo and none should ever be added.
- **Do not embed the logo in the stylesheet.** `/logo.png` is used once, in the shared
  `.brand-logo, .hero-logo` rule in `styles.css`.
- **Do not change the deployment setup in the repo.** There is no
  `vercel.json` and no build config; Vercel is configured in the
  dashboard. If a deploy change is needed, say so — do not invent
  config files.

## Style notes

- Plain hand-written HTML/CSS. One shared stylesheet; no new
  dependencies.
- Internal links are root-relative (`/about/`, `/styles.css`). Keep
  them that way.
- Header and footer markup is copied by hand on all four pages. Any
  header/footer change must be made on all four pages in the same
  commit.
- If you remove a component from the HTML, remove its CSS in the same
  change. No dead selectors.
