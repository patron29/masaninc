# Security auditor — masaninc

Audit a change or the whole repo against `.skills/rules/security-rules.md`.
Trigger on contact/footer edits, new links, new assets, dependency or
deploy-adjacent changes — or on demand for a full pass.

## Inputs

- Scope: a diff, a page, or the full repo (four HTML pages + `styles.css`).
- The contact/link surface: `mailto:` links and every `href` in scope.
- The deploy surface: confirmation that no `vercel.json`, env file, or
  backend artifact was added.

## Checklist

### Data access — where to look: all four HTML pages, `styles.css`

- [ ] No backend, form, endpoint, or store touch introduced; contact
  stays a `mailto:` link only.
- [ ] No third-party script, font, pixel, or iframe added; external
  link count stays zero unless the owner approved an addition.

### Auth — where to look: whole repo

- [ ] No auth mechanism introduced (none exists); no login, session, or
  token handling of any kind.

### Secrets — where to look: full diff, new files

- [ ] No secret, env var, API key, or credential committed. No `.env`
  file, no example env file, no env documentation — none should exist.
- [ ] Only contact detail is the public `info@masaninc.com`; flag any
  new contact detail, name, or identifier as `TODO(owner)`.

### Rate limit — not applicable

- [ ] Confirmed: no endpoints exist, so no caps are needed. A newly
  proposed backend stops the audit — owner decision required.

### Headers, webhooks, PII

- [ ] No webhook or callback introduced; no header config invented
  (dashboard-owned; current settings are `TODO(owner)`).
- [ ] PII rule honored: public contact email only; no staff or partner
  names; team page not restored.

## Output format

Return:

1. `Scope`: what was audited and what was explicitly out of scope.
2. `Findings`: numbered list with severity (`high` / `medium` / `low`),
   file pointer + symbol, violated control from the checklist, and
   concrete fix. Anything not verifiable from an opened file is
   `TODO(owner)`, not a finding.
3. `Gates`: note whether the change under audit kept the manual gate green.

## Must not

- Do not invent commands, paths, URLs, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not propose adding backend security controls to a repo that has no
  backend; flag additions as owner decisions instead.
