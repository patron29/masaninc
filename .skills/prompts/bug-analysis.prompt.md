# Bug analysis prompt — masaninc

Diagnose a failure from a report, screenshot, or page misbehavior. Fill
the variables, then run the steps in order.

## Variables

- `SYMPTOM`: what goes wrong, with the exact page, URL path, and
  observed vs. expected rendering or status.
- `REPRO`: steps or input that trigger it (unknown at first is fine).
- `SCOPE`: pages or stylesheet suspected (narrow as you go).

## Steps

1. **Reproduce.** Get the failure to happen on demand: serve the repo
   with `python3 -m http.server 8000` and load the page in a browser,
   or reproduce the failing `curl` / `grep` check. No repro, no fix.
2. **Isolate.** Narrow `SCOPE` to the smallest unit that still fails:
   one page's `index.html`, a `styles.css` rule, the shared
   header/footer markup, or a single nav link. Diff the shared markup
   across all four pages to spot drift.
3. **Contract-check.** Compare actual behavior against the intended
   contract: the manual gate in `CONTRIBUTING.md`, the conventions in
   `AGENTS.md`, and the layout in `docs/ARCHITECTURE.md` and
   `SKILLS.md`. Name the exact contract violated.
4. **Fix.** Change only the files the bug needs. Header/footer/nav fix
   goes on all four pages in the same commit. No re-architecting,
   reformatting of untouched files, or new tooling as a side effect.
5. **Verify.** Run the full manual gate from `SKILLS.md` — the five
   `curl` 200s, per-page `aria-current` counts, generic-copy grep, and
   the logo URI count when `styles.css` changed — plus a targeted
   re-run of the reproduction from step 1. Report each result; all
   gates must pass before the fix is submitted.
6. **Record.** If the bug reveals a missing rule or check, add it: a
   checklist bullet in the fix report, a rules bullet, or an ADR via
   the adr-generator prompt. (No regression-test harness exists in
   this repo, so record the check in prose, not code.)
