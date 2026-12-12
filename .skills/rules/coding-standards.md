# Coding standards — masaninc

Always-on rules for every change. Each rule traces to the repo file
named with it.

## Language and strictness

- HTML + CSS only. GitHub reports the repo language as HTML; there is
  no JavaScript, no framework, no build step (file: `AGENTS.md`,
  `docs/ARCHITECTURE.md`). Keep it that way — if a task seems to need
  a framework, build tool, or backend, stop and ask the owner.
- No lint gate exists: there is no linter and no lint config. The
  strictness gate is the manual checklist in `CONTRIBUTING.md`
  ("Checks to run before submitting") — all of it must pass.
- Change only the files the task needs. No re-architecting, renames,
  or reformatting of untouched files. Check `git status` and `git diff`
  before writing so you do not clobber another agent's edits
  (file: `AGENTS.md`).

## Imports and module layout

- No modules, no imports, no templating. The header and footer markup
  is copied by hand into all four pages; any header, footer, or nav
  change must be made on all four pages in the same commit
  (files: `AGENTS.md`, `CONTRIBUTING.md`).
- All internal links are root-relative (`/`, `/about/`, `/services/`,
  `/contact/`, `/styles.css`). Keep them that way; relative links break
  when a page moves a level deeper (file: `AGENTS.md`).
- One shared stylesheet: every page links `/styles.css`. No per-page
  CSS, no preprocessor, no minification. Sections in order: base/reset,
  Header, logo rules, Hero, Sections, Cards, Approach / belief list,
  CTA band, Contact, Footer (file: `docs/ARCHITECTURE.md`).
- There are zero `<img>` tags. The logo is a CSS background image: one
  base64 PNG data URI in the shared `.brand-logo, .hero-logo` rule in
  `styles.css`. Never duplicate the URI (file: `styles.css`, verified
  single occurrence).

## Domain conventions

Each convention below is enforced with the file evidence named:

- **Nav active state:** the current page's nav link carries
  `class="active"` **and** `aria-current="page"`. Exactly one per page
  (evidence: `index.html` header nav; check with
  `grep -c "aria-current"` — each page prints `1`).
- **Logo sizes:** `.brand-logo` is 52 x 43 px (header); `.hero-logo`
  is 190 x 157 px (hero). Size rules live in each class; the data URI
  lives only in the shared rule (evidence: `styles.css`).
- **No dead CSS:** if a component leaves the HTML, its CSS leaves in
  the same change (evidence: team selectors `.team-grid`, `.team-card`,
  `.avatar`, `.btn-ghost` deleted Dec 5, 2026 — do not restore them).
- **Copy stays generic:** the site says nothing about what the company
  does. Never add residential assisted living, RAL, residents,
  caregivers, care homes, assisted living, or any state name including
  Arizona. Owner instruction, not an omission (evidence:
  `CONTRIBUTING.md` "What not to change").
- **No team page:** removed in commit `8a3f3a8`. No team page, no
  staff/partner names, no team CSS (evidence: `CONTRIBUTING.md`).
- **New page scaffold:** create `newpage/index.html` copying the
  header/footer from an existing page, add it to the nav on every page
  (with `aria-current="page"` on its own link), link `/styles.css` and
  all five favicon assets, give it a unique `<title>` and meta
  description (evidence: `.muse/skills/masaninc/SKILL.md`).

## Third-party usage limits

- No third parties at all: zero external `http(s)` links, no SDKs, no
  fonts, no analytics, no dependencies (evidence: `AGENTS.md`).
- Contact is email only (`mailto:info@masaninc.com`). No form, no
  backend, no third-party service (evidence: `README.md`).
- Hosting is Vercel with no framework preset, no build command, no
  output directory, no env vars — configured in the Vercel dashboard.
  There is no `vercel.json`; do not invent deploy config
  (evidence: `docs/ARCHITECTURE.md`).
