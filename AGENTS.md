# AGENTS.md — Universal Product Engineer Harness

> Read this file first in every session. Keep it lean: put deep rules in `docs/workflow/` and modular skills in `.agents/skills/` so context stays sharp.

---

## 1. Fresh-Context Handover (Start Here Before Planning or Editing)

Before writing a plan or editing any code in a fresh session, read:

1. [`docs/Project Status & Handover.md`](docs/Project%20Status%20&%20Handover.md) — Current verified baseline, architecture map, environment snapshot, hard-won pitfalls, and ordered backlog.
2. [`PRODUCT.md`](PRODUCT.md) & [`DESIGN.md`](DESIGN.md) — Users, product scope, anti-references, visual craft, accessibility, and i18n rules.
3. This file (`AGENTS.md`) — Stack rules, commands, best-effort gates, and multi-agent protocol.

---

## 2. Project Identity & Commands *(Fill In During `setup-project`)*

- **Project Name:** `[Your App / Service Name]`
- **Primary Stack:** `[e.g., Next.js 16 + TypeScript + Postgres | Expo React Native + SQLite]`
- **Package Manager:** `[npm | pnpm | bun | uv | cargo]`

```bash
# Replace with your project's exact verification & run commands
npm test              # Unit / integration test suite
npm run typecheck     # Static typecheck (e.g., tsc --noEmit / mypy / pyright)
npm run lint          # Linter & formatting checks
npm run build         # Production bundle / build smoke check
```

> **Verification Gate:** Run the full test, typecheck, and lint commands after your final edit before claiming any task is done. Never mark an unrun check as passing.

---

## 3. Core Engineering Discipline (Best-Effort Standards)

Follow [`docs/workflow/best-effort-rules.md`](docs/workflow/best-effort-rules.md) on every task:

1. **Always Start Ambiguous Work With `grill-me`:** For new projects, unclear features, or architectural choices, run [`.agents/skills/grill-me/SKILL.md`](.agents/skills/grill-me/SKILL.md) first—resolve one decision branch at a time before writing code.
2. **Never Trust Stale Training Data (Doc-First):** Check `package.json` / lockfiles / runtime versions in the repo, then fetch current official docs (via `context7` MCP, official `llms.txt`, or versioned docs) before calling APIs that evolve fast.
3. **Fix Root Causes, Never Mask Symptoms:** Never delete failing tests, weaken type definitions (`any` / `@ts-ignore`), disable lint rules, or fake success states.
4. **Respect `PRODUCT.md` & `DESIGN.md`:** Honor anti-references (no generic AI gradients/dashboards), accessibility, responsive behavior, and RTL/LTR rules if supported.
5. **Two-Failure Escalation Rule:** Your first failed attempt is yours to diagnose cleanly; if a verification or build fix fails twice, stop guessing, summarize exact findings, and re-plan.
6. **Honest Reporting:** Report only file paths, symbol names, behaviors, and command outputs you directly observed in this session. Clearly separate verified behavior from anything untested (e.g., physical device or production env).
7. **Capture Hard-Won Pitfalls:** Whenever you discover a tricky framework quirk, platform bug, or environment trap, record it immediately in [`docs/Project Status & Handover.md`](docs/Project%20Status%20&%20Handover.md) so future agents never step on it twice.

---

## 4. Multi-Agent, MCP & Memory Optimization Rules

- **Multi-Agent Coordination:** For large, parallelizable features or refactors, follow [`docs/workflow/multi-agent-rules.md`](docs/workflow/multi-agent-rules.md) and [`.agents/skills/development-team/SKILL.md`](.agents/skills/development-team/SKILL.md):
  - **Planners & Reviewers** → Strongest reasoning model; **Reviewers must be independent from Implementers**.
  - **Implementers** → Fast efficient models with **strictly non-overlapping file ownership** (`git`/workspace conflict free).
  - **Monitor** → Tracks stalled work, dependencies, and check status.
- **Memory & Context Optimization:** Follow [`docs/workflow/memory-optimization.md`](docs/workflow/memory-optimization.md):
  - Read files economically (search line numbers first, read targeted slices).
  - Delegate noisy research/log trawls to subagents so main context stays crisp.
  - Run [`.agents/skills/handover-and-compact/SKILL.md`](.agents/skills/handover-and-compact/SKILL.md) before running `/compact` or ending a milestone.
- **MCP Hygiene:** Follow [`docs/workflow/mcps-playbook.md`](docs/workflow/mcps-playbook.md). Keep idle MCP servers disabled to preserve token budget, use read-only database/cloud credentials by default, and never commit `.mcp.json` or secrets.
