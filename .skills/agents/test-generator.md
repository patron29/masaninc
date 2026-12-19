# Test generator — masaninc

Define and run verification for a change. This repo has no test runner,
so this agent's job is the manual gate: trigger on every change, or when
asked to close a named verification gap.

## Inputs

- The behavior to verify and the files that implement it.
- The manual gate to verify with: serve via `python3 -m http.server
  8000`, the five `curl` checks, and the `grep -c` checks — all from
  `SKILLS.md` / `CONTRIBUTING.md`.

### Conventions (from `SKILLS.md` / `CONTRIBUTING.md`)

- [ ] No test files to co-locate — verification is the manual checklist,
  reported per changed page/file.
- [ ] Use only the checks the repo provides (serve + curl + grep); list
  any new check needed as `TODO(owner)` instead of inventing tooling.
- [ ] No mocks, transform, or coverage settings exist; do not propose
  adding a runner unasked (static setup is a deliberate owner choice).

### Target known thin spots

- [ ] Header/footer drift: all four pages byte-identical on shared markup.
- [ ] Nav active state: exactly one `aria-current="page"` per page.
- [ ] Logo embedded in `styles.css` again (use `/logo.png`, exactly once).
- [ ] Dead CSS selectors left behind after an HTML removal.
- [ ] Copy specificity creeping in (RAL/caregiver/state-name terms).

### Verification

- [ ] Ran the narrowest applicable check first (the touched page), then
  the full five-check gate; report each result honestly.
- [ ] Touched `styles.css`: logo check run. Touched copy: generic-copy
  grep run with false positives explained.

## Output format

Return:

1. `Files`: list of created/edited page and CSS paths.
2. `Coverage`: behavior now verified, per file, and what remains thin.
3. `Gates`: full manual-gate result per check.

## Must not

- Do not invent commands, URLs, numbers, or schedules; mark anything
  uncertain as `TODO(owner)`.
- Do not silently omit a manual check that could not be run — report
  which one and why.
