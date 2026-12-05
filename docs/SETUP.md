# Setup — MASAN Inc. website

## Prerequisites

None beyond a web browser and a way to serve static files. There are
no dependencies to install: no package manager, no build tool, no
runtime, no database, no environment variables, no accounts needed to
preview the site locally.

- Any modern browser.
- Any static file server. `python3 -m http.server` works; so does
  opening `index.html` directly in a browser (note: opening files
  directly uses `file://` URLs, which can behave differently from
  served pages — prefer the local server for verification).

## Preview locally

```bash
git clone https://github.com/patron29/masaninc.git
cd masaninc
python3 -m http.server 8000
```

Then open http://localhost:8000/ and visit:

- http://localhost:8000/ — Home
- http://localhost:8000/about/ — About
- http://localhost:8000/services/ — Services
- http://localhost:8000/contact/ — Contact

Stop the server with `Ctrl+C` when done.

You can also sanity-check with curl:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/about/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/services/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/contact/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/styles.css
```

All five should return `200`.

## Making a change

1. Edit the HTML page(s) and/or `styles.css`. Remember: the header and
   footer are copied by hand on all four pages — a header/footer change
   goes on all four pages in the same commit.
2. Run the verification checklist in `AGENTS.md` (all pages load, one
   `aria-current="page"` per page, copy still generic, logo data URI
   still appears exactly once if you touched `styles.css`).
3. Commit on a branch; see `CONTRIBUTING.md` for branch/commit
   conventions.

## Deploy flow

1. Push to `main`. That is the whole deploy: Vercel auto-deploys every
   push to `main` to https://masaninc.com.
2. There is no staging environment, no build step, and no preview gate
   beyond local serving — verify locally before pushing.
3. **Do not push unless the owner has asked for a deploy.** Local
   changes only by default.

## Accounts needed (only for deploys)

- GitHub access to `patron29/masaninc` (to push).
- Vercel access (for the project/domain settings, configured in the
  Vercel dashboard — there is no deploy config in the repo).

No other accounts, keys, or secrets are involved. There is nothing to
configure locally: no `.env` file, no env vars, no credentials.
