# Security rules — masaninc

This is a static site with no backend, no database, no auth, no
endpoints, and no secrets. Most controls below are "does not exist —
confirm none was added." Each states its repo evidence.

## Data access and privilege split

- No data layer exists: no database, no API, no reads or writes to
  authorize (evidence: `AGENTS.md`, `docs/ARCHITECTURE.md`).
- Contact is a `mailto:info@masaninc.com` link on every page — five
  links total across the four pages (footer on each, plus one in the
  contact page body). No form, no endpoint, no third-party service
  (evidence: `docs/ARCHITECTURE.md`).

## No secrets in the repo

- There are no env vars, no API keys, no credentials anywhere in this
  repo, and none should ever be added. Never commit a secret
  (evidence: `AGENTS.md`, `CONTRIBUTING.md`).
- No `.env` file, no example env file, no env table in `README.md` —
  there is nothing to configure locally (evidence: `docs/SETUP.md`).
- The only contact detail in the repo is the public email
  `info@masaninc.com`.

## Rate limits

- Not applicable: no endpoints exist, so there is nothing to rate-limit.
  If a backend is ever proposed, the rate-limit design is a fresh owner
  decision — stop and ask rather than inventing one.

## Secret comparison

- Not applicable: no shared secrets exist and none should be added.

## Redirects and open redirects

- No redirect logic exists. Internal links are root-relative and there
  are zero external `http(s)` links (evidence: `AGENTS.md`). Any new
  external link must be called out in review and needs an owner reason.

## Webhook / callback verification

- None exist: no webhooks, no callbacks, no backend routes.

## Scheduled-job auth

- None exist: no scheduled jobs, no job config, no cron of any kind.

## Security headers

- No header config lives in the repo: there is no `vercel.json` and no
  build config; Vercel is configured in the dashboard (evidence:
  `docs/ARCHITECTURE.md`). Current dashboard header settings are
  TODO(owner) — unknowable from the repo. Do not invent config files;
  if a header change is needed, say so and let the owner decide.

## PII care

- The only personal-ish content in the repo is the public contact email
  `info@masaninc.com`. No other names, addresses, or identifiers exist.
- Never add staff names or partner names — the team page was removed
  (commit `8a3f3a8`) and must not come back (evidence:
  `CONTRIBUTING.md`). Any new contact detail or identifier is
  TODO(owner) until the owner approves it.
