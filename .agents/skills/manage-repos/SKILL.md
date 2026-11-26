---
name: manage-repos
description: >-
  Manage child repositories in this workspace hub using scripts/repos and repos.json.
  Use when the user asks to list, register, remove, clone, sync, pull, check Git status
  across repositories, or scaffold a brand-new child project from a starter template.
---

# Manage Workspace Repositories

Use `./scripts/repos` from the workspace root to manage child repositories declared in `repos.json`. Never manually clone repositories into `repos/` without registering them in `repos.json`.

## Commands Reference

1. **Inspect registered repos and local checkout state**
   ```bash
   ./scripts/repos list
   ./scripts/repos status
   ```
2. **Clone missing repositories (all, by name, or by team group)**
   ```bash
   ./scripts/repos sync
   ./scripts/repos sync <name>
   ./scripts/repos sync --group <group>
   ```
3. **Register or remove a repository**
   ```bash
   ./scripts/repos add <name> <git-url> --group <group> --description "<summary>" --clone
   ./scripts/repos remove <name>                  # Unregister only (keeps local files)
   ./scripts/repos remove <name> --delete-files   # Unregister and delete local checkout
   ```
4. **Scaffold a brand-new multi-agent project (default or custom stack template)**
   ```bash
   ./scripts/repos templates                      # List available templates in templates/
   ./scripts/repos create <name> --group <group> --description "<summary>"
   ./scripts/repos create <name> --template <stack> --group <group>
   ```
   Initializes `repos/<name>` from `templates/<template>/` (replacing `{{PROJECT_NAME}}` and `{{PROJECT_DESCRIPTION}}`, wiring Git and `.claude/skills` symlink) and registers it in `repos.json`. Pass `--dest <path>` to create a standalone repo outside `repos/`.
5. **Pull latest changes safely (fast-forward only on clean repos)**
   ```bash
   ./scripts/repos pull
   ./scripts/repos pull --group <group>
   ```
6. **Run a command across checked-out repos**
   ```bash
   ./scripts/repos exec -- git log -1 --oneline
   ./scripts/repos exec --group backend -- git branch --show-current
   ```

## Validation Checklist

- After adding, removing, or creating a repo, run `./scripts/repos status` to verify the checkout path, branch, and clean state.
- Commit updates to `repos.json` in the hub repository when shared team projects change.
