# Contributing to Product Engineer Harness

Thank you for helping make AI-assisted software engineering clearer, calmer, and more reliable for builders and beginners.

## What Makes a Great Contribution?

1. **Beginner-first clarity:** Explain *why* a rule or step exists in plain language. Avoid cryptic jargon without a brief example.
2. **Low context overhead:** Keep entry files (`AGENTS.md`, `CLAUDE.md`) concise and put deep reference material into modular `docs/workflow/` guides or `.agents/skills/*/SKILL.md` files (progressive disclosure).
3. **Cross-agent portability:** Avoid tying core patterns to a single proprietary tool when plain Markdown (`AGENTS.md`, `.agents/skills/`) works everywhere.
4. **Honest verification:** Any script or config change must pass JSON/link checks and never embed API keys, tokens, or private repository details.

## How to Contribute

1. Fork this repository (or create a branch).
2. Add or improve:
   - **Skills** under `.agents/skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`, `license: MIT`).
   - **Workflow playbooks** under `docs/workflow/`.
   - **Starter prompts** in `prompts/starter-prompts.md`.
   - **MCP recipes** in `.mcp.json.example` (using `${ENV_VAR}` placeholders only — never real tokens) + `docs/workflow/mcps-playbook.md`.
3. Verify all relative Markdown links resolve and `.mcp.json.example` parses as valid JSON.
4. Open a pull request describing the workflow problem your change solves.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
