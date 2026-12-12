# SKILLS.md — masaninc skills system index

MASAN Inc. company website (static HTML + CSS, no framework, no build step, no backend). Live at https://masaninc.com.
Start here, then read the rules in `.skills/rules/` before editing.
Think of this file as the table of contents: the entry point to
everything an agent needs for this repo.

## What `.skills/` holds

- [`.skills/config.yaml`](.skills/config.yaml) — system config: project and
  version, inventory of rules/agents/prompts paths, pre-submit gates,
  schedules, and protected paths.
- [`.skills/rules/`](.skills/rules) — always-on working rules (see below).
- [`.skills/agents/`](.skills/agents) — task agents:
  - [code-reviewer](.skills/agents/code-reviewer.md) — review gate
  - [test-generator](.skills/agents/test-generator.md) — verification author (manual gate; no test runner exists)
  - [refactor-specialist](.skills/agents/refactor-specialist.md) — safe refactors
  - [security-auditor](.skills/agents/security-auditor.md) — security checklist audit
- [`.skills/prompts/`](.skills/prompts) — reusable prompts:
  - [adr-generator](.skills/prompts/adr-generator.prompt.md) — draft a new ADR
  - [bug-analysis](.skills/prompts/bug-analysis.prompt.md) — diagnose a bug
  - [masaninc](.skills/prompts/skills/masaninc.md) — project-level skill playbook

## How rules, agents, and prompts are used

- **Rules** apply to every change: follow
  [coding-standards](.skills/rules/coding-standards.md),
  [testing-guidelines](.skills/rules/testing-guidelines.md), and
  [security-rules](.skills/rules/security-rules.md) before editing, and
  re-check the content prohibitions in `CONTRIBUTING.md` before submitting.
- **Agents** are picked per task: a copy or layout change gets code-reviewer;
  cleanup gets refactor-specialist; any new link, contact detail, or
  deploy-adjacent edit gets security-auditor; every change follows the
  manual verification gate in test-generator (no automated suite exists).
  Open the agent file, follow its checklist, and report in its output format.
- **Prompts** are copy-in starters for recurring jobs: fill the variables
  at the top of the prompt file, then run its steps in order.

## Exact commands

There is no install, build, test, or lint command — none exist
(per `AGENTS.md` and `docs/SETUP.md`). The only verification is serving
the folder locally:

```bash
python3 -m http.server 8000   # serve the repo root at http://localhost:8000/
```

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/about/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/services/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/contact/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/styles.css
```

All five must return `200`. Before submitting any change, run the full
manual checklist in `CONTRIBUTING.md` ("Checks to run before submitting"):
all pages + `/styles.css` return 200, exactly one `aria-current="page"`
per page, no new external links or `<img>` tags, copy still generic,
logo data URI appears exactly once if `styles.css` changed.

Deploy is `push to main` (Vercel auto-deploys to masaninc.com) — but
**never push unless the task explicitly says to.**

## Links

Rules:

- [coding-standards](.skills/rules/coding-standards.md)
- [testing-guidelines](.skills/rules/testing-guidelines.md)
- [security-rules](.skills/rules/security-rules.md)

Agents and prompts:

- [code-reviewer](.skills/agents/code-reviewer.md)
- [test-generator](.skills/agents/test-generator.md)
- [refactor-specialist](.skills/agents/refactor-specialist.md)
- [security-auditor](.skills/agents/security-auditor.md)
- [adr-generator](.skills/prompts/adr-generator.prompt.md)
- [bug-analysis](.skills/prompts/bug-analysis.prompt.md)
- [masaninc project skill](.skills/prompts/skills/masaninc.md)

Repo docs:

- [SKILLS.md](SKILLS.md) — this index, read first
- [AGENTS.md](AGENTS.md) — working notes for agents, read before changing anything
- [CONTRIBUTING.md](CONTRIBUTING.md) — branch/commit rules, pre-submit list
- [README.md](README.md) — project overview
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — layout, nav, styles, deployment
- [docs/SETUP.md](docs/SETUP.md) — local preview + deploy flow
