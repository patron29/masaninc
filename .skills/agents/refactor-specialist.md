# Refactor specialist — masaninc

Refactor in small, behavior-preserving steps. Trigger on cleanup,
dead-CSS removal, copy tidies, or stylesheet reorganization. Never
re-architect, add tooling, or migrate anything as a side effect (per
`CONTRIBUTING.md` / `SKILLS.md`).

## Inputs

- The refactor goal and the files in scope.
- The manual checks that pin current behavior (the five-check gate —
  it must pass before and after).

## Checklist

### Protected files (see `.skills/config.yaml`)

- [ ] No content prohibition from `CONTRIBUTING.md` ("What not to
  change") was crossed: copy stayed generic, no team page or names, no
  backend or secrets, no invented deploy config. If the refactor cannot
  proceed without crossing one, stop and ask the owner.

### Preserve contracts

- [ ] Header/footer markup stays identical across all four pages.
- [ ] Nav keeps exactly one `class="active"` + `aria-current="page"`
  link per page; all links stay root-relative.
- [ ] Logo data URI still appears exactly once in the shared
  `.brand-logo, .hero-logo` rule; logo sizes unchanged.
- [ ] Page routes unchanged (`/`, `/about/`, `/services/`, `/contact/`)
  unless the task is a route change — call that out explicitly.
- [ ] Every page keeps its unique title/meta, favicon links, and
  `lang="en"`; mailto contact links intact on all four pages.

### Hygiene

- [ ] No secret, token, env var, or credential content recorded anywhere.
- [ ] No dead selectors left; no team selectors restored.
- [ ] Docs touched only where behavior they describe changed
  (`AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/SETUP.md` as applicable).

### Verification

- [ ] Full manual gate passes: five `curl` 200s, per-page
  `aria-current` counts, generic-copy grep, logo URI count; report each
  result.

## Output format

Return:

1. `Steps`: the ordered refactor steps taken (each step gate-green).
2. `Contracts`: which preserved contracts were exercised and how.
3. `Gates`: the manual gate results.

## Must not

- Do not invent commands, paths, URLs, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not bundle behavior changes into a refactor; split them into a
  separate change.
