# Contributing & Customizing

Thank you for using or contributing to **Home Repo**!

## Customizing Your Own Fork or Template Instance

If you clicked **Use this template** or forked this repository for your own team, you are encouraged to tailor everything to your stack:

1. **Run the interactive initializer**:
   ```bash
   ./scripts/bootstrap --init
   ```
2. **Add stack-specific starter templates**:
   Duplicate `templates/project/` into `templates/<stack-name>/` (for example `templates/nextjs/`, `templates/fastapi/`, or `templates/go-service/`). Any `{{PROJECT_NAME}}` and `{{PROJECT_DESCRIPTION}}` placeholders in text files are automatically replaced when running:
   ```bash
   ./scripts/repos create checkout-api --template go-service --group backend
   ```
3. **Add shared team skills**:
   Create `.agents/skills/<skill-name>/SKILL.md` with `name` and `description` YAML frontmatter. Run `./scripts/bootstrap --check` to validate compatibility across **Claude Code**, **Codex**, and **Antigravity**.

---

## Contributing Upstream Improvements

Pull requests that improve cross-agent compatibility, CLI ergonomics, documentation, or starter templates are welcome!

### Guidelines

- **Zero external dependencies**: Keep `scripts/bootstrap` and `scripts/repos` compatible with the Python 3.8+ standard library (`json`, `pathlib`, `argparse`, `subprocess`) so anyone can clone and run them immediately without `pip install` or `npm install`.
- **Cross-platform support**: Avoid Linux-only shell assumptions; ensure symlink logic gracefully falls back when symlinks are unavailable (e.g., Windows without Developer Mode).
- **Agent neutrality**: Keep `AGENTS.md` and `.agents/skills/` cleanly usable across Claude Code, Codex, and Antigravity.

### Local Verification Before Opening a PR

```bash
./scripts/bootstrap --check
./scripts/repos templates
./scripts/repos list
```
