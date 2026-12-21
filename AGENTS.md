# AGENTS.md - ADOS Documentation

Agent instructions for the ADOS documentation site: public setup, APIs,
operator workflows, developer guides, troubleshooting and extension authoring.
Keep pages task-oriented, technically precise and aligned with released
behavior; when a source repo disagrees with the docs, verify against current
code before changing public instructions.

## Stack and Commands

Mintlify site; content is Markdown or MDX; navigation and redirects live in
`docs.json`.

```bash
mint dev
mint broken-links
```

- `mint broken-links` walks every markdown file on disk, including any
  `node_modules/` a local tool installed under `scripts/`. Those files are
  untracked, so a hosted build never sees them, but locally one malformed
  vendored README makes the command exit 1 while reporting no broken links.
  `.mintignore` is not honoured: move the vendored tree aside for the run, or
  read the output rather than the exit code.
- If validation is blocked by an unrelated MDX parse error, report the blocker
  and do not claim full validation success.

## Documentation Map

- `docs.json`: eight tabs (Get started, Mission Control, Drone Agent, Ground
  Agent, Extensions, Operations, Platform, Developers). When adding a page, add
  the MDX file and its `docs.json` entry in the same change; each page is
  listed exactly once.
- Getting started `getting-started/`; Mission Control `mission-control/`;
  Android GCS `android/`; Drone Agent `drone-agent/`; Ground Agent
  `ground-agent/`; Operations `operations/`; developer guides (plugin SDK and
  distribution) `developers/`.
- Extensions tab: `drone-agent/extensions-catalog.mdx`,
  `drone-agent/plugins.mdx`, `drone-agent/navigation-*.mdx`,
  `drone-agent/extensions/`, `mission-control/installing-plugins.mdx`.
- Platform tab: `architecture/`, `developers/mcp-server.mdx`; running Mission
  Control yourself and remote access live in
  `mission-control/run-it-yourself.mdx`, `mission-control/remote-access.mdx`
  and `drone-agent/remote-access.mdx`.
- Shared snippets `snippets/`; generated reference tables
  `snippets/generated/` (written by `scripts/gen-reference.mjs` from
  `reference-sources.json`; never edit by hand).
- Images `images/<product>/` (`mission-control/`, `drone-agent/`,
  `ground-agent/`, `extensions/`, `developers/`); scripts `scripts/`
  (reference generator, dashboard screenshot capture).

## Writing Rules

- Write for developers, operators and integrators: setup, API behavior,
  configuration, troubleshooting, hardware interfaces, plugin development and
  contribution workflows. Concrete steps and tested commands, no promotional
  language.
- Product names: ADOS Mission Control, ADOS Drone Agent, ADOS Ground Agent,
  ADOS Android GCS, ADOS plugins.
- Prefer released behavior and supported workflows over roadmap material; use
  capability-level wording for implementation details users do not need.
- Examples use neutral placeholder values and globally recognizable sample
  coordinates or hostnames. API paths, command names, config keys and response
  fields stay exact.

## Verification

- Page content: re-read the rendered flow for command accuracy, placeholders,
  links and headings. API, CLI or config docs: verify against the current
  source repo or generated API where practical.
- Navigation change: the page exists and is listed in `docs.json` exactly once.
- Broad change: `mint broken-links`.
- Before finalizing, run `git diff --check` and report skipped checks.
- Mission Control, Drone Agent, Android GCS and extension changes to setup,
  APIs, CLI, config, packaging or operator workflows may need pages here.

## Working in the Open

This is a public repository: every commit, diff and branch is visible once
pushed and stays in history. Review what a change contains before committing.

- No secrets (keys, tokens, passwords, certificates, `.env` files); generated
  secrets live only in gitignored files, and a committed secret is rotated.
- No real deployment detail (hostnames, IPs, tunnel names, device ids, account
  names); use `example-oem`, `cloud.example.com`, `192.168.1.50`,
  `mycompany-fleet`.
- No other people's data: personal names, emails, customer or employer names,
  real flight logs, GPS traces or raw log dumps. Sample commands, coordinates,
  hostnames and screenshots are published too.
- Third-party source is vendored with its license intact, never pasted into our
  modules. Keep contributions technical: no commercial, pricing or roadmap
  commentary. Comments, log strings, commit messages and PR titles stay bland
  and factual.
