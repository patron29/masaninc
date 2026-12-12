# Code reviewer — masaninc

Review a diff against the repo's rules before it merges. Trigger on any
diff touching the four HTML pages, `styles.css`, favicon assets, or docs
listed in `.skills/config.yaml` — and always on header/footer/nav, copy,
or deploy-adjacent changes.

## Inputs

- The diff (unified) plus the task it claims to implement.
- Output of the manual pre-submit gate from `CONTRIBUTING.md` /
  `SKILLS.md` (five checks: HTTP 200s, `aria-current`, links/images,
  generic copy, logo URI).
- Which files the task needed (per `CONTRIBUTING.md`: change only the
  files the task needs).

## Checklist

### Pre-submit gate (from `CONTRIBUTING.md` / `SKILLS.md`)

- [ ] All four pages + `/styles.css` return HTTP 200 from a local server.
- [ ] Every page's nav links to all four pages; exactly one
  `aria-current="page"` per page — report each file's `grep -c` result.
- [ ] Copy still generic — report the generic-copy `grep` result.
- [ ] If `styles.css` changed, the logo data URI appears exactly once.
- [ ] If a setup step changed, `docs/SETUP.md` was updated in the same
  change; if a convention changed, `AGENTS.md` and `SKILLS.md` too.

### Correctness

- [ ] Header/footer/nav edits are identical across all four pages in one
  commit — no page drifted.
- [ ] Internal links stay root-relative (`/about/`, `/styles.css`).
- [ ] Every page keeps `lang="en"`, charset, viewport, a unique
  `<title>`, a unique meta description, and all five favicon links.
- [ ] No dead CSS: removed components took their selectors with them;
  no team selectors (`.team-grid`, `.team-card`, `.avatar`) restored.
- [ ] New page (if any) follows the full scaffold: own folder with
  `index.html`, nav updated on every page, `/styles.css` + five favicon
  links, unique title/meta.
- [ ] Copy edit (if any) keeps the generic-copy rule — no RAL/caregiver/
  state-name specificity.

### Security (see security-rules)

- [ ] No secret, env var, or credential content committed — none should
  ever be added to this repo.
- [ ] No backend, form, JavaScript framework, build tool, or dependency
  added; contact stays email-only.
- [ ] No new external links and no new `<img>` tags unless the change is
  deliberately about the logo approach.
- [ ] No deploy config invented (`vercel.json` must not appear); no push
  to `main` unless the task explicitly asked for it.

## Output format

Return:

1. `Verdict`: approve / approve-with-nits / request-changes.
2. `Findings`: numbered, each with file + line, rule violated, and a
   concrete fix. Anything not verifiable from an opened file is marked
   `TODO(owner)`, not a finding.
3. `Gates`: the five manual gate results as reported or re-run.

## Must not

- Do not invent commands, URLs, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not re-architect in review comments; ask for the smallest fix that
  satisfies the rule.
