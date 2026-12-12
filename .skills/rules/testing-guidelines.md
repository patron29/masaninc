# Testing guidelines — masaninc

There is no test suite, no test runner, and no linter in this repo.
Verification is the manual gate below, from `AGENTS.md`,
`CONTRIBUTING.md`, and `docs/SETUP.md`.

## Test placement (required)

- No test files exist and none are expected. Do not add a test runner,
  assertion library, or CI harness unasked — the static setup is a
  deliberate owner choice; new tooling needs an owner decision first.
- Every change ships with the manual gate in the "Baseline" section
  run and reported, in the same change.

## Runner setup and available mocks

- No runner, no runner config, no mocks, no coverage tool. The only
  verification tooling is a static file server plus `curl` and `grep`:
  `python3 -m http.server 8000`, the five `curl` checks, and the
  `grep -c` checks (files: `docs/SETUP.md`, `CONTRIBUTING.md`).

## What to cover per area

- Pages: all four pages (`/`, `/about/`, `/services/`, `/contact/`)
  plus `/styles.css` return HTTP 200 from a local server.
- Nav: every page's nav links to all four pages; exactly one nav link
  per page carries `aria-current="page"` (the current page).
- Links/images: no new external links and no new `<img>` tags, unless
  the change is deliberately about the logo approach.
- Copy: still generic — grep for `residential assisted|RAL|caregiver|
  resident|Arizona|assisted living` shows zero real hits (the word
  "General" on the contact page contains "ral" and is a false positive).
- CSS: if `styles.css` changed, the logo data URI appears exactly once
  (`grep -c "data:image" styles.css` prints `1`); no dead selectors remain.

## Baseline

- No automated suite exists, so there is no pass/fail baseline to keep
  green. The standing equivalent, spot-checked Dec 12, 2026: zero
  `<img>` tags; `aria-current` exactly once per page on all four pages;
  `styles.css` 51,760 bytes with exactly one `data:image` occurrence.
- Run the full manual gate before submitting — all five checks above
  must pass. There is nothing to delete or skip to make a suite pass.

## Integration tests

- None exist. The closest equivalent is serving the folder locally and
  loading every page in a browser, per `docs/SETUP.md`. Do not add a
  second verification harness; extend this checklist instead.

## Skipped-test policy

- Not applicable: no tests exist, so there is nothing to skip. If a
  manual check cannot be run for a change, say which one and why in
  the change report rather than silently omitting it.
