# AGENTS.md

## Project

This is the NutsNews iOS repository.

- Repository: https://github.com/ramideltoro/nutsnews-ios
- Shared documentation repository: https://github.com/ramideltoro/nutsnews-docs
- Primary branch: main

## Working Rules

- MUST read this AGENTS.md before editing.
- MUST run `git status --short` before editing.
- MUST preserve user changes.
- MUST NOT commit secrets, signing credentials, provisioning profiles, API keys, tokens, database dumps, or private credentials.
- MUST prefer the smallest safe change that solves the issue.
- MUST inspect existing project patterns before adding new files or dependencies.
- MUST NOT add production dependencies unless clearly needed.

## Documentation Ownership

- All documentation-only changes belong in `ramideltoro/nutsnews-docs`.
- Documentation-only changes in `ramideltoro/nutsnews-docs` MUST be committed and pushed directly to `main`. Do not create a PR for docs-only changes in the docs repo.
- If direct push to `main` in `ramideltoro/nutsnews-docs` is blocked by branch protection, STOP and report the blocker. MUST NOT silently create a PR.
- Product, operations, deployment, cache, automation, environment, architecture, runbook, and cross-repo documentation MUST live in `ramideltoro/nutsnews-docs`.

## Pull Request Workflow

- Any change to this repository, including iOS code, project files, tests, dependencies, configuration, CI, runtime behavior, or AGENTS.md instruction changes, MUST go through a pull request unless Rami explicitly says otherwise.
- Pull requests MUST be normal ready-to-merge PRs, not draft PRs.
- If using `gh pr create`, MUST NOT pass `--draft`.
- If using a GitHub connector/API, MUST set `draft: false`.
- If a PR is accidentally created as draft, MUST mark it ready before reporting completion.
- MUST NOT merge PRs unless Rami explicitly says to merge.

## Validation

- MUST inspect available scripts or documented commands before choosing checks.
- MUST run relevant validation before the final response when practical.
- For instruction-only changes, MUST at minimum run `git diff --check` and review the diff for internal consistency.
- MUST report exact validation commands and pass/fail results in the final response.
