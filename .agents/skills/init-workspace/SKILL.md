---
name: init-workspace
description: >-
  Initialize or customize a freshly cloned workspace hub created from this template,
  or repair multi-agent symlinks on a teammate's machine. Use when setting up a new
  team workspace from this template, customizing repo groups, or onboarding a developer.
---

# Initialize or Onboard Workspace Hub

Use `./scripts/bootstrap` when starting a new team/program hub from this template repository or onboarding a new teammate machine.

## Scenarios

1. **Interactive Setup Wizard (For Humans Cloning/Forking This Template)**
   ```bash
   ./scripts/bootstrap --init
   ```
   Prompts for workspace name, description, and custom repository groups.

2. **Non-Interactive Customization (For AI Agents or Scripts)**
   Customize workspace name, description, and role/domain groups in `repos.json` and `README.md`:
   ```bash
   ./scripts/bootstrap \
     --name "<workspace-name>" \
     --description "<team or initiative summary>" \
     --groups "core:Shared libraries,api:Backend APIs,web:Web apps,infra:Platform & IaC"
   ```

3. **Teammate Onboarding (Existing Hub)**
   Repair cross-agent symlinks (`.claude/skills -> ../.agents/skills`) and sync repos:
   ```bash
   ./scripts/bootstrap
   ./scripts/repos sync
   ```

## Post-Initialization Verification

- Run `./scripts/bootstrap --check` to confirm `AGENTS.md`, `CLAUDE.md`, `LICENSE`, `repos.json`, `.agents/skills/`, `.claude/skills`, and `templates/` are valid.
- Register initial team repositories with `./scripts/repos add <name> <url> --group <group>`.
