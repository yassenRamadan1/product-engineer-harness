# MCP (Model Context Protocol) Playbook

MCP servers connect your coding agent directly to live tools—official docs, GitHub, browsers, databases, Figma, and monitoring. Used selectively, they eliminate guesswork. Used greedily, they silently cripple your agent.

---

## 1. The Hidden Cost: Tool-Schema Token Tax

Every enabled MCP server injects **all of its tool schemas and descriptions** into the agent's system context on **every single turn**—even when you aren't using it.

- **Bad setup:** Enabling 12 MCP servers permanently (`Slack + Jira + Notion + Linear + Figma + Stripe + Cloudflare + 5 DBs`) can burn **20,000–40,000 tokens** before you even type `"hello"`.
- **Lean harness setup:** Keep **1–3 core MCPs** active globally (such as live docs), and toggle specialized MCPs (browser automation, Figma, database) **on only for the task** inside `.mcp.json` (which stays gitignored).

---

## 2. Recommended Lean Stack for Product Engineers

[`../../.mcp.json.example`](../../.mcp.json.example) ships pre-configured with safe defaults:

| Server | Purpose | Default State | Notes |
| --- | --- | --- | --- |
| **`context7`** | Live version-matched docs for frameworks & SDKs | **Enabled** | Directly enforces the Doc-First rule (`AGENTS.md`) |
| **`github`** | Inspect issues, PR diffs, CI runs, branches | Optional (`disabled: true`) | Requires `${GITHUB_PERSONAL_ACCESS_TOKEN}` env var |
| **`chrome-devtools` / Playwright** | Inspect live DOM, console errors, network requests, visual layout | Optional (`disabled: true`) | Essential when building/debugging web UI or HTML pages |
| **`postgres` / DB MCP** | Inspect schema & run read-only queries | Optional (`disabled: true`) | **Use read-only credentials (`${DATABASE_READONLY_URL}`) by default** |

Add **Figma MCP** when translating live design tokens/components, or **Firebase / Sentry MCP** only during debugging/release waves.

---

## 3. MCP Security & Secret Hygiene Rules

1. **Never commit `.mcp.json`:** It is gitignored in `.gitignore`. Commit only `.mcp.json.example` with `${ENV_VAR}` placeholders.
2. **Principle of Least Privilege:** Connect databases with a **read-only user**, and scope GitHub/cloud tokens to only the repositories or projects you are actively developing.
3. **CLI Over Redundant MCP:** If your CLI (`git`, `gh`, `npx expo`, `firebase-tools`) already solves the task reliably in one shell call, prefer the CLI so you don't bloat tool context unnecessarily.
4. **Verify Auth Before Delegating:** Before running workflows that rely on an authenticated MCP or plugin CLI, check account sign-in status cleanly instead of failing mid-build.
