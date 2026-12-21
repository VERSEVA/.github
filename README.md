# .github

Organization-wide GitHub profile, community health files, issue templates, and model-agnostic pull request standards for [VERSEVA](https://github.com/verseva).

- **Live / Surface:** `https://github.com/verseva` organization profile and inherited GitHub community health defaults
- **Release Tier:** `Tier 1 (PRs direct to main)`

## Quickstart

```bash
test -f AGENTS.md && test -f .github/PULL_REQUEST_TEMPLATE.md && test -f PULL_REQUEST_TEMPLATE.md
```

## Stack

- **Runtime & Framework:** `Static Markdown and GitHub YAML templates (zero runtime dependencies)`
- **Data & Auth:** `None (public GitHub organization metadata repository)`
- **Design & Tests:** `POSIX file and template parity validation`

## Repository Map

| Path | Audience | Purpose |
|---|---|---|
| [`profile/README.md`](./profile/README.md) | Public | Organization landing README rendered on `github.com/verseva` |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Contributors + AI | Organization-wide contribution rules aligned with `AGENTS.md` |
| [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) | Contributors + AI | Default org-wide PR evidence, concurrency, and merge-risk template |
| [`SECURITY.md`](./SECURITY.md) | Public | Private vulnerability disclosure policy |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Public | Contributor Covenant Code of Conduct |
| [`AGENTS.md`](./AGENTS.md) | AI + Humans | Model-agnostic operating rules, checks, and role routing |
| [`.agents/`](./.agents/) | AI + Humans | Descriptive role cards (`agents/`), repo skills (`skills/`), enforced rules (`rules/`) |
| [`docs/`](./docs/) | Humans + AI | Onboarding, architecture, decisions, and verification contract |
