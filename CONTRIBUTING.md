# Contributing

The default workflow for every InvictusLP repository. A repository's own `CONTRIBUTING.md` and `AGENTS.md` narrow
these rules and win where they differ; [invictus-app](https://github.com/InvictusLP/invictus-app/blob/main/CONTRIBUTING.md)
has the strictest ones.

## Before you start

- Every change has an issue. Open one with a template, or pick one labelled `good first issue`.
- Read the repository's `README.md` and the `AGENTS.md` nearest to the code you change.
- A choice that is costly to reverse (keys, money, trust boundaries, stored data identity) is an ADR in
  [invictus-specs](https://github.com/InvictusLP/invictus-specs) before it is code.

## Branches and commits

- Branch from the default branch as `<github-user>/<topic>`. Never force-push a shared branch; merge the default
  branch into yours.
- Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org):
  `type(scope): outcome`, for example `fix(api): reject a quote older than its block`. Types: `feat`, `fix`, `docs`,
  `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- No secrets in commits, ever. Every repository ships `.env.example` with names only.

## Pull requests

- Small: about 400 changed lines. A larger change goes up as stacked pull requests.
- Open as a draft; mark it ready when its checks pass locally.
- Fill in the template: what changed and why, security impact, how it was tested (commands and their results), and
  `Closes #N`.
- A change that moves money, signs or authenticates carries the `safety` label and waits for a maintainer's approval.

## Review and merge

- At least one maintainer approves. Every review thread is fixed or answered with a reason, then resolved.
- Squash merge only, so the default branch reads as one commit per change. The branch is deleted after merging.

## Labels

Type: `bug`, `feature`, `debt`, `documentation`, `security`, `dependencies`. Severity: `sev1` (funds or user data at
risk, or the product down), `sev2`, `sev3`. Area: `area:ci`, `area:infra`, `area:docs`, plus app and package labels in
monorepos. `safety` marks money, signing and authentication. `good first issue` and `help wanted` are open to anyone.
