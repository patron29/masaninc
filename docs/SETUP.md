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
2. Run the checks in [CONTRIBUTING.md](../CONTRIBUTING.md).
3. Commit on a branch; see `CONTRIBUTING.md` for branch/commit
   conventions.

## Deploy flow

1. Push to `main`. That is the whole deploy: Vercel auto-deploys every
   push to `main` to https://www.masaninc.com.
2. There is no build step. A pull request gets a preview address from Vercel;
   check it there before merging.
3. **Do not push unless the owner has asked for a deploy.** Local
   changes only by default.
4. To take a change back, revert it on `main` (`git revert <commit>`). That is
   a deploy too, so the owner decides.

## Accounts needed (only for deploys)

- GitHub access to `patron29/masaninc` (to push).
- Vercel access (for the project/domain settings, configured in the
  Vercel dashboard — there is no deploy config in the repo).

No other accounts, keys, or secrets are involved. There is nothing to
configure locally: no `.env` file, no env vars, no credentials.
