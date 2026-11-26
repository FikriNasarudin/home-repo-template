---
name: cross-repo-work
description: >-
  Coordinate architecture, specifications, code changes, testing, and branches across
  multiple child repositories in repos/. Use when a feature, bugfix, refactor, or API
  change spans two or more repositories or requires shared documentation in docs/.
---

# Cross-Repository Workflow

Follow this procedure whenever a task affects multiple child repositories or shared interfaces.

## 1. Discover & Align State

1. Check registered repositories and local working trees:
   ```bash
   ./scripts/repos status
   ```
2. Sync any required repositories that are not checked out locally:
   ```bash
   ./scripts/repos sync <repo-a> <repo-b>
   ```
3. Read each target repository's local `AGENTS.md` (or `README.md`) before editing code inside `repos/<name>/`.

## 2. Specify Contracts First

- For non-trivial cross-repo features or breaking contract changes, create or update:
  - **Spec**: `docs/specs/YYYY-MM-DD-<slug>.md` (copied from `docs/specs/_template.md`) defining API payloads, schemas, events, and rollout order.
  - **Task tracker**: `docs/tasks/<slug>.md` (copied from `docs/tasks/_template.md`) tracking per-repo branches, PR links, and verification steps.

## 3. Branch Consistently

- Use a matching branch name across every touched child repository (for example, `feat/<slug>` or `fix/<slug>`):
  ```bash
  git -C repos/<repo-name> checkout -b feat/<slug>
  ```
- Never mix unrelated changes into the hub repository commit; hub commits should only contain `docs/`, `repos.json`, `scripts/`, `templates/`, or `.agents/` updates.

## 4. Implement & Verify in Dependency Order

1. Shared libraries / schemas / protobufs / OpenAPI specs first.
2. Backend producers / APIs second.
3. Frontend / CLI / downstream consumers third.
4. Run each modified repository's own linter, typecheck, and test suite inside `repos/<repo-name>/`.
5. Run `./scripts/repos status` at the end to confirm every touched repository is accounted for and clean or ready for commit/PR.
