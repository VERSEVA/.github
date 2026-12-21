# Contributing

These defaults apply to every VERSEVA repository that does not override them.

## Model-Agnostic Repository Standard

- **Single AI & contributor manual (`AGENTS.md`):** every VERSEVA repository defines its build commands, verification contract, and engineering gates in `AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, and `docs/verify/README.md`.
- **Descriptive role cards (`.agents/`):** automated sessions and human reviewers operate through vendor-neutral functional roles (`Software Architect`, `Software Engineer`, `Security Specialist`, `Code Reviewer`, `QA Verifier`, `UI/UX Designer`, `Project Manager`) under `.agents/agents/`.
- **Zero vendor files in git:** vendor-specific files (`CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, `.claude/`, `.cursor/`, `.codex/`, `.gemini/`) are never committed.

## Before You Open a PR

- **Open an issue first for anything that changes behavior.** Bug reports and small fixes can go straight to a PR; new options, new flags, and new surface area need agreement first, or you risk writing code we cannot merge.
- **One change per PR.** Branch as `type/<issue>-short-description` (`feat/`, `fix/`, `chore/`, `docs/`, `test/`, `refactor/`) and use Conventional Commits (`type(scope): imperative subject`, no trailing period).
- **Semantic TDD (`RED` -> `GREEN`):** tests are part of the change, not a follow-up. Write the failing test first (`RED`), implement the minimal fix (`GREEN`), and run the repository's single check (`npm run check` or `npm test`) to exit `0` before pushing. Merge by `--rebase` (or merge commit; never squash semantic TDD commits).

## PR Evidence, Concurrency, and Merge Risk

Fill out the repository pull request template (`PULL_REQUEST_TEMPLATE.md`) pinned to the head SHA:

- **Evidence:** paste the single-check command and exit code, local verification result against `docs/verify/README.md`, Before/After proof for visual changes, and review status (`Code Reviewer` and `Security Specialist` when applicable). "Tests pass" without the run is not verification.
- **Concurrency check:** required whenever a change touches claiming, booking, quota/credit deduction, numbering, or shared mutable state; otherwise mark `not applicable`.
- **Merge risk:** declare whether the change is a `two-way` or `one-way` door, its blast radius, any migrations, and any new environment variable names (names only, never values).
- **Hold labels:** `do-not-merge`, `hold`, `needs-human`, and `WIP` block merging when present on the PR or any linked issue.

## What We Look For

- Does it work at the edges, not just the happy path.
- Does it stay readable six months from now.
- Does it avoid adding a dependency. Our tools are deliberately dependency-light; a new dependency needs a reason that survives the question "what breaks if this package is abandoned".

## Style

Match the file you are editing. If a repository carries a linter or gate suite, it is the arbiter; if the code and the linter disagree, say so in the PR rather than silently reformatting. Avoid em dashes and walls of prose in documentation and PR descriptions.

## Licensing

Contributions are accepted under the repository's license. By opening a PR you confirm you have the right to submit the work under it.
