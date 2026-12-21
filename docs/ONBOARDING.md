# Day-1 Onboarding: .github

Target time: **5 minutes** from clone to green check and PR readiness (for both human engineers and AI sessions).

## 1. Prerequisites

- **Runtime:** `POSIX shell (bash / zsh)`
- **Tools:** `git` (`2.25+` for worktrees), `gh` (authenticated to GitHub)
- **Windows line-ending guard:** run `git config --global core.autocrlf false` before cloning so files preserve LF endings (enforced by `.gitattributes`).

## 2. Clone and Environment Setup

```bash
gh repo clone verseva/.github verseva-dot-github
cd verseva-dot-github
```

No dependencies or `.env` variables are used in this repository:

| Variable | Scope | Purpose |
|---|---|---|
| `none` | Not applicable | Static GitHub community health and org profile repository |

## 3. Run the Single Check

Verify required model-agnostic and community health templates exist and match before opening a PR:

```bash
test -f AGENTS.md && test -f .github/PULL_REQUEST_TEMPLATE.md; echo "exit $?"
cmp -s PULL_REQUEST_TEMPLATE.md .github/PULL_REQUEST_TEMPLATE.md; echo "exit $?"
```

## 4. Isolated Worktrees and First PR

Never work two tickets in the same checkout. Create one worktree per issue under `.worktrees/<issue>/` (gitignored):

```bash
git fetch origin --prune
git worktree add -b chore/<issue>-short-description .worktrees/<issue> origin/main
cd .worktrees/<issue>
```

1. Read [`AGENTS.md`](../AGENTS.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md), and [`docs/ARCHITECTURE.md`](./ARCHITECTURE.md).
2. Edit the target community health document or template, keeping `PULL_REQUEST_TEMPLATE.md` and `.github/PULL_REQUEST_TEMPLATE.md` identical.
3. Run the single check in [`docs/verify/README.md`](./verify/README.md) to exit `0`.
4. Push your branch, open a PR targeting `main`, obtain an independent `Code Reviewer` pass, and delete the worktree/branch after merge.
