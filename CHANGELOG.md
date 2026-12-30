# Changelog

Every change a user or operator could notice is recorded here, newest
first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Add new entries under `[Unreleased]`, in the group they belong to: Added,
Changed, Deprecated, Removed, Fixed or Security.

## [Unreleased]

### Changed

- The home page shows the logo's signature. On a wide screen headings sit beside their text,
  and on a phone the logo and the menu share one row.
- The home page's first button says "See our services". It repeated the heading
  below it.
- The green block at the top of the home page no longer shows the logo, which is
  already in the header.
- Shorter, plainer wording on the home, About and Services pages.
- New look for all four pages: green opening block with the logo in white,
  larger text, and a menu that is easier to tap. The wording is unchanged.

### Added

- Links to the site show a picture when shared.
- The agent system from agentic-scaffold 2.2.0: `SKILLS.md` as the single
  entry point for AI coding assistants, the rules, agents, prompts and
  skills under `.skills/`, the `docs/` tree, adapters for each assistant,
  and a validator that checks the whole system is consistent.
- `.vercelignore`, which keeps the working notes and tooling off the live
  site: every `.md` file, `docs/` and everything whose name starts with a dot.

### Security

- Browsers are told what each page may load, and other sites can no longer show it in a frame.
