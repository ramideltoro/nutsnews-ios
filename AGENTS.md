# AGENTS.md


## Project


This is the NutsNews iOS repository.


- Main repository: https://github.com/ramideltoro/nutsnews-ios
- Shared documentation repository: https://github.com/ramideltoro/nutsnews-docs
- Primary branch: main


## Working Rules


- MUST read this AGENTS.md before editing.
- MUST run `git status --short` before editing.
- MUST preserve user changes.
- MUST NOT commit secrets, `.env` files, API keys, tokens, signing credentials, provisioning profiles, database dumps, or private credentials.
- MUST prefer the smallest safe code change that solves the issue.
- MUST inspect existing project patterns before adding new files or dependencies.
- MUST preserve existing app style unless the requested task explicitly changes it.
- MUST NOT add production dependencies unless clearly needed.


## Documentation Ownership


- All documentation-only changes belong in `ramideltoro/nutsnews-docs`.
- Documentation-only changes in `ramideltoro/nutsnews-docs` MUST be committed and pushed directly to `main`. Do not create a PR for docs-only changes in the docs repo.
- If direct push to `main` in `ramideltoro/nutsnews-docs` is blocked by branch protection, STOP and report the blocker. MUST NOT silently create a PR.
- Product, operations, deployment, cache, automation, environment, architecture, runbook, and cross-repo documentation MUST live in `ramideltoro/nutsnews-docs`, not in this iOS repository.
- Documentation-only updates MUST NOT trigger iOS app workflows.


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

## Isolated Git Workflow and Cleanup

- Before changing files, fetch the latest remote default branch and create a new task-specific branch in a disposable clone or isolated `git worktree`. Never make task changes in a shared checkout or directly on `main` or `master`.
- Use a fresh branch, worktree, and directory for every task. Do not reuse a prior task's branch or checkout.
- Keep the task checkout isolated from unrelated repositories and user work. Preserve all pre-existing changes.
- After the work is safely committed and pushed, the pull request is opened or merged as required, and validation results are recorded, remove the disposable local checkout to avoid consuming disk space.
- For a disposable clone, verify `git status --short` is clean and all required commits exist on the remote, then delete only that exact clone directory. For a worktree, run `git worktree remove <exact-path>` from the owning repository and then `git worktree prune`.
- Delete the local task branch only after confirming it is merged or no longer needed and no unpushed commits remain.
- Never delete a shared or canonical clone, the current working directory, an unverified path, or a checkout containing uncommitted, untracked, unpushed, or unrelated work. If cleanup cannot be proven safe, stop and report the exact path and blocker instead of deleting it.
