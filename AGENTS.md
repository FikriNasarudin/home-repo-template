# Home Repo — Agent Instructions

This repository is a **Home Repo** (central HQ workspace) designed for teams and builders working across multiple projects with **Claude Code**, **Codex**, and **Antigravity**.

It tracks shared agent instructions, reusable skills, cross-repository architecture docs, specs, and a declarative manifest of child repositories (`repos.json`), while keeping each child repository's Git history independent inside `repos/`.

## Workspace Layout

- `repos.json` — Canonical manifest of child repositories, default branches, and role/domain groups.
- `repos/` — **Git-ignored** directory containing checked-out child repositories (`repos/<path>/`). Each folder inside `repos/` has its own `.git` history, branches, tests, and local instructions.
- `scripts/repos` — Zero-dependency CLI for listing, cloning/syncing, checking Git status, pulling, adding existing repos, and scaffolding brand-new child repos.
- `scripts/bootstrap` — Workspace initializer for repairing cross-agent skill links and customizing this hub when reused as a template.
- `templates/project/` — Reusable starter template applied when creating new child repositories (`./scripts/repos create <name>`).
- `.agents/skills/` — Canonical shared skills directory (used directly by **Antigravity** and **Codex**, and symlinked via `.claude/skills` for **Claude Code**).
- `docs/` — Shared team knowledge base:
  - `docs/architecture/` — System-wide architecture, domain boundaries, and ADRs.
  - `docs/specs/` — Cross-repository feature specs and API contracts.
  - `docs/tasks/` — Active multi-repo initiatives and execution checklists.

## Multi-Agent Compatibility Rules

1. **Single Source of Truth for Instructions**:
   - Edit `AGENTS.md` for workspace-wide rules. `CLAUDE.md` imports `@AGENTS.md` automatically.
   - When working inside a child repository (`repos/<project>/`), read and obey that child repository's own `AGENTS.md` or `CLAUDE.md` in addition to these workspace rules. Child-repo conventions take precedence for code inside that repo.
2. **Single Source of Truth for Skills**:
   - Author all workspace skills under `.agents/skills/<skill-name>/SKILL.md` with valid YAML frontmatter (`name` matching folder name in kebab-case, plus a clear third-person `description`).
   - Never duplicate skill files into `.claude/skills/`; keep `.claude/skills` linked to `../.agents/skills` (run `./scripts/bootstrap` if links are missing).
3. **Personal Overrides Stay Uncommitted**:
   - Place machine-specific or personal instructions in `AGENTS.local.md`, `CLAUDE.local.md`, or `GEMINI.local.md` (all git-ignored).

## Working Across Repositories Safely

- **Independent Git Histories**: Root `git status` only reflects this hub repository (`AGENTS.md`, `repos.json`, `docs/`, `.agents/`, `scripts/`). Always run `./scripts/repos status` or `git -C repos/<project> status` to inspect child repositories.
- **Branch Hygiene**: When implementing a cross-repo feature, create matching feature branches (e.g., `feat/<ticket-or-slug>`) in each affected child repo rather than committing directly to `main`.
- **Missing Repos**: If a task references a repository registered in `repos.json` that is not yet cloned under `repos/`, run `./scripts/repos sync <name>` (or `--group <group>`).
- **Contract-First Changes**: When changing APIs, events, or shared schemas across repositories, document or update the contract in `docs/specs/` first, update producer/consumer repos in dependency order, and run each affected repo's test suite before marking work complete.

## Common Commands

```bash
./scripts/bootstrap                          # Verify agent symlinks (or initialize template)
./scripts/repos list                         # List registered repos and local checkout state
./scripts/repos sync                         # Clone all missing repos from repos.json
./scripts/repos sync --group backend         # Clone only repos in a specific group
./scripts/repos status                       # Show branch & dirty/ahead/behind status across repos
./scripts/repos add <name> <git-url>         # Register an existing repo (add --clone to clone now)
./scripts/repos create <name>                # Scaffold a new multi-agent repo from templates/project
```
