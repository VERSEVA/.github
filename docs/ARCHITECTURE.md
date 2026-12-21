# Architecture: .github

Concise system map for humans and AI roles (`Software Architect`, `Software Engineer`, `Security Specialist`). Update this file whenever organization-wide GitHub community health defaults or templates change.

## 1. System Overview

- **Primary surface:** `GitHub Organization Profile and Default Community Health Templates (github.com/verseva)`
- **Core responsibility:** `Owns the public VERSEVA GitHub organization profile (profile/README.md) and the default community health files inherited by VERSEVA repositories that do not define their own (CONTRIBUTING.md, PULL_REQUEST_TEMPLATE.md, SECURITY.md, CODE_OF_CONDUCT.md, .github/ISSUE_TEMPLATE/*). Delegates project-specific build commands, architecture maps, and CI pipelines to individual repositories.`

## 2. Directory Map

| Path | Owns | Boundary Rule |
|---|---|---|
| `profile/README.md` | Public landing profile on `https://github.com/verseva` | Lists only public production-proven open-source packages and public links |
| `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` | Org-wide contribution standards, conduct policy, and private vulnerability reporting | Must align with the model-agnostic `AGENTS.md` standard and never disclose private infrastructure |
| `PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE.md` | Org-wide and repo-local pull request template | Keep root and `.github/` copies byte-identical |
| `.github/ISSUE_TEMPLATE/` | Org-wide YAML issue forms (`bug_report.yml`, `feature_request.yml`, `config.yml`) and `agent-ready.md` | Public-safe fields only; route security reports to `SECURITY.md` |
| `.agents/` | Descriptive AI role cards, repo skills, enforced rules | Vendor-neutral Markdown only |

## 3. Security Invariants

- **Identity source:** `Public stateless GitHub metadata repository (access governed by GitHub VERSEVA org permissions and CODEOWNERS)`
- **Data isolation:** `Every file in this repository is public and inherited across public VERSEVA repositories; zero internal org slugs, client names, or private URLs`
- **Privileged credentials:** `None (zero secrets, tokens, or runtime services)`

## 4. Concurrency Hotspots

| Path / Feature | Mechanism | Proof Test |
|---|---|---|
| `Not applicable (static GitHub configuration files)` | `Git branch and PR review serialization` | `test -f AGENTS.md && test -f .github/PULL_REQUEST_TEMPLATE.md` |

## 5. External Integrations & Environment Variables

List variable **names only** (never values):

| Integration | Env Var Names | Failure / Timeout Posture |
|---|---|---|
| `GitHub Community Health Inheritance` | `none` | `GitHub resolves root and .github/ community health files statically from default branch main` |

## 6. One-Way Doors (Owner Approval Required)

- Changes to `SECURITY.md` vulnerability disclosure channels or `CODE_OF_CONDUCT.md`
- Changes to public portfolio positioning on `profile/README.md`
- Breaking changes to org-wide issue forms or PR evidence requirements inherited across VERSEVA repositories
