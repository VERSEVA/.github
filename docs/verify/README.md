# Verification Map: .github

Executable verification contract used by human engineers and the `QA Verifier` role to prove a PR's head SHA maintains valid org-wide community health files and template parity.

## Contract

| Part | Specification |
|---|---|
| **Primary surface** | `Static GitHub Organization Profile and Community Health Templates` |
| **Single check** | `test -f AGENTS.md && test -f .github/PULL_REQUEST_TEMPLATE.md && cmp -s PULL_REQUEST_TEMPLATE.md .github/PULL_REQUEST_TEMPLATE.md` (run directly, exit 0 required) |
| **Launch (local prod)** | `not applicable (static Markdown and YAML files rendered by GitHub)` |
| **Preview target** | `GitHub PR rendered Markdown diff on VERSEVA/.github` |
| **Doctor check** | `cmp -s PULL_REQUEST_TEMPLATE.md .github/PULL_REQUEST_TEMPLATE.md && test -f CONTRIBUTING.md && test -f profile/README.md` |
| **Harness & handles** | `POSIX file checks and repo-doctor --public content policy scan` |
| **Evidence path** | `.verify/<head-sha>/` locally (gitignored) + command exit output in the PR body |
| **Cleanup** | `not applicable (no background processes spawned)` |

## Core User Journeys

Add one file per user-facing feature under [`features/`](./features/) (copy [`features/_template.md`](./features/_template.md)).

| Feature | Journey File | Auth Required? | Side Effect Asserted |
|---|---|---|---|
| `Org-wide PR & Contributing templates` | `CONTRIBUTING.md` | No | `PULL_REQUEST_TEMPLATE.md` matches `.github/PULL_REQUEST_TEMPLATE.md` and required sections exist |
| `Organization profile README` | `profile/README.md` | No | Public links and package references render cleanly with zero private leaks |
