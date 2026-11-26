# Home Repo

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B%20(Zero%20Deps)-green.svg)](./scripts/repos)
[![Agents](https://img.shields.io/badge/Agents-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity-purple.svg)](./AGENTS.md)

An open-source, zero-dependency **Home Repo template** for teams and solo builders to manage all their projects from one central place across **Claude Code**, **Codex**, and **Antigravity**.

Think of **Home Repo** as your single HQ folder: it stores your shared **agent instructions**, **reusable skills**, **cross-project architecture specs**, and **project registry**—while keeping every child project inside `repos/` as its own normal, independent Git repository.

---

## Why a Home Repo?

| Approach | Git Friction | Team Portability | AI Agent Context |
| :--- | :--- | :--- | :--- |
| **Monorepo** | Forces every project into one giant Git history | Good | Good |
| **Git Submodules** | High — constant commit-SHA pointer conflicts | Good | Good |
| **Scattered Local Folders** | Low | Poor — hardcoded paths & sandbox blocks | Agents only see 1 repo at a time |
| **Home Repo (`repos.json` + ignored `repos/`)** | **Zero** — independent branches & PRs per project | **High** — one command clones all or role-specific repos | **Native** — open 1 folder, agents see all repos & shared skills |

### Write Once, Work in Every Coding Agent

| Capability | Canonical Source | Antigravity | Codex | Claude Code |
| :--- | :--- | :--- | :--- | :--- |
| **Workspace Instructions** | [`AGENTS.md`](./AGENTS.md) | Native (`AGENTS.md`) | Native (`AGENTS.md`) | Imported via `@AGENTS.md` in [`CLAUDE.md`](./CLAUDE.md) |
| **Shared Skills** | [`.agents/skills/`](./.agents/skills) | Native (`.agents/skills/`) | Native (`.agents/skills/`) | Symlinked via `.claude/skills` |
| **Personal Overrides** | `*.local.md` *(git-ignored)* | `AGENTS.local.md` / `GEMINI.local.md` | `AGENTS.local.md` | `CLAUDE.local.md` |

---

## 30-Second Quickstart

### Option A: Create Your Own Home Repo from This Template
1. Click **Use this template** (or **Fork**) on GitHub and clone your new Home Repo.
2. Run the interactive setup wizard to customize your workspace name and project groups:
   ```bash
   ./scripts/bootstrap --init
   ```
   *(Or ask Claude Code, Codex, or Antigravity: *"Initialize this Home Repo for `<my-team>` with groups `api, web, mobile, infra`"*!)*

### Option B: Onboard a Teammate to an Existing Home Repo
```bash
./scripts/bootstrap                  # Verify cross-agent symlinks & setup
./scripts/repos sync                 # Clone all registered projects into repos/
./scripts/repos sync --group backend # Or clone only the projects for your role
```

---

## Managing Your Projects

```bash
# Register an existing Git repository (and clone it into repos/ immediately)
./scripts/repos add api-gateway git@github.com:org/api-gateway.git --group backend --clone

# Scaffold a brand-new multi-agent project inside repos/<name> + register in repos.json
./scripts/repos create billing-service --group backend -d "Billing & subscriptions API"

# Or scaffold a standalone multi-agent project anywhere on disk
./scripts/repos create standalone-cli --dest ~/projects/standalone-cli

# Daily Home Repo commands
./scripts/repos list                         # Show registered projects & clone state
./scripts/repos status                       # Check branch, dirty files & upstream sync
./scripts/repos pull                         # Fast-forward pull clean projects safely
./scripts/repos exec -- git log -1 --oneline # Run any command across checked-out projects
./scripts/repos remove old-service           # Unregister a project from repos.json
```

---

## Customizing for Your Project & Tech Stack

Everything in **Home Repo** is built to be tailored after cloning or forking:

### 1. Define Your Own Project Groups
Group projects by team, domain, or stack so teammates only sync what they need:
```bash
./scripts/bootstrap --groups "core:Shared SDKs,api:Go microservices,web:Next.js apps,ml:Model pipelines"
```
Or edit `"groups"` directly in [`repos.json`](./repos.json) (backed by [`repos.schema.json`](./docs/reference/repos.schema.json) for editor autocomplete).

### 2. Add Custom Stack Starter Templates (`templates/<stack>/`)
Out of the box, [`templates/project/`](./templates/project) scaffolds a clean multi-agent repository. To add starters for your own stack:
1. Copy `templates/project/` to `templates/nextjs/`, `templates/fastapi/`, or `templates/go-service/`.
2. Use `{{PROJECT_NAME}}` and `{{PROJECT_DESCRIPTION}}` anywhere in template files.
3. Scaffold new projects using `--template`:
   ```bash
   ./scripts/repos templates
   ./scripts/repos create user-api --template go-service --group api
   ```

### 3. Add Custom Team Skills (`.agents/skills/`)
Create `.agents/skills/<skill-name>/SKILL.md` for workflows unique to your org (deployments, database migrations, release checklists, PR conventions):
```markdown
---
name: deploy-staging
description: Deploy checked-out services to staging and run smoke tests. Use when asked to deploy or verify staging.
---

# Deploy to Staging
...
```
Run `./scripts/bootstrap --check` to verify every skill works across Claude Code, Codex, and Antigravity.

### 4. Tailor Shared Rules & Architecture Docs
- Edit [`AGENTS.md`](./AGENTS.md) with your team's coding standards, branching conventions, and security rules.
- Document system boundaries in [`docs/architecture/overview.md`](./docs/architecture/overview.md).
- Coordinate multi-project features using [`docs/specs/_template.md`](./docs/specs/_template.md) and [`docs/tasks/_template.md`](./docs/tasks/_template.md).

---

## How It's Organized

```text
home-repo-template/                  # 1 Git repo (your central HQ)
├── AGENTS.md                        # Canonical instructions (Antigravity + Codex)
├── CLAUDE.md                        # Imports @AGENTS.md for Claude Code
├── repos.json                       # Manifest of your projects & groups
├── repos/                           # Git-ignored; each child project keeps its own .git!
├── scripts/
│   ├── bootstrap                    # Interactive init wizard, symlink fixer & validator
│   └── repos                        # Zero-dependency multi-project CLI (Python 3 stdlib)
├── templates/
│   └── project/                     # Default project starter (add your own stack folders!)
├── .agents/
│   └── skills/                      # Shared skills: manage-repos, cross-repo-work, init-workspace
├── .claude/
│   └── skills -> ../.agents/skills  # Symlink so Claude Code loads all shared skills
├── docs/
│   ├── architecture/overview.md     # Living system map & cross-repo conventions
│   ├── reference/repos.schema.json  # JSON Schema for repos.json editor autocomplete
│   ├── specs/_template.md           # Template for cross-project API/design specs
│   └── tasks/_template.md           # Template for multi-project execution checklists
├── CONTRIBUTING.md                  # Guide for customizing forks & contributing upstream
└── LICENSE                          # MIT License
```

---

## Requirements

- **Git** 2.28+
- **Python** 3.8+ *(standard library only — zero `pip` packages required)*
- Works on **Linux**, **macOS**, and **Windows** (automatically falls back to directory copy if Windows symlinks are disabled).

## Contributing & License

Contributions are welcome! See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for guidelines.

Released under the [MIT License](./LICENSE) — free for personal, team, and commercial use.
