# Contributing to the MASAN Inc. website

This is a small static site (HTML + CSS, no build step, hosted on Vercel).
Contributions are welcome, but the site's copy rules are strict and
deliberate — read the "What not to change" section before you start. The
numbered rules are in [`.skills/rules/`](.skills/rules); AI assistants start at
[SKILLS.md](SKILLS.md).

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
  auto-deploys every push to `main` straight to the live site. A pull request
  gets its own preview address from Vercel.

## Checks to run before submitting

There is no build, test suite or linter for the pages. With the site running
on port 8000 (`python3 -m http.server 8000`), run this from the repository
folder in a second terminal:

```bash
# Every line ends in 200
for p in / /about/ /services/ /contact/ /styles.css /logo.png; do curl -s -o /dev/null -w "$p %{http_code}\n" "http://localhost:8000$p"; done
# Each page prints 1
grep -c 'aria-current="page"' index.html about/index.html services/index.html contact/index.html
# Prints nothing
grep -niwE "residential assisted|RAL|caregivers?|residents?|Arizona|assisted living" index.html about/index.html services/index.html contact/index.html
# Prints 1
grep -c "logo.png" styles.css
# The assistant files agree with each other
python3 .skills/scripts/validate.py
```

Then confirm by eye:

1. Every page's menu links to all four pages.
2. There is no new outside link and no `<img>` tag, unless that was the task.
3. A changed title or description is the same in `og:title` and
   `og:description`. A new page is in `sitemap.xml`.
4. A change a visitor could notice has a line under `## [Unreleased]` in
   [CHANGELOG.md](CHANGELOG.md).

## What not to change

These are owner instructions, not oversights. Do not "fix" them.

- **Do not make the copy specific.** The site deliberately says nothing
  about what the company does. Never add mentions of residential
  assisted living, RAL, residents, caregivers, care homes, assisted
  living, or any state name (including Arizona).
  TODO(owner): the About page names the state the company is registered in. Keep it, or take it out?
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

## Reporting a security problem

Do not open a public issue. Write to the contact address on the site, and leave
out any secret value.
