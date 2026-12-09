---
name: setup-project
description: Guided onboarding skill for beginners starting a new project from Product Engineer Harness. Interviews the user in plain language and populates PRODUCT.md, DESIGN.md, AGENTS.md, CLAUDE.md, and docs/Project Status & Handover.md.
license: MIT
---

# Setup Project

Use this skill when starting a brand-new repository from this template or onboarding an existing codebase onto Product Engineer Harness.

## Workflow

1. **Detect starting state:**
   - Check whether application source files (`package.json`, `pyproject.toml`, `Cargo.toml`, `src/`, etc.) already exist.
   - Read [`PRODUCT.md`](../../../PRODUCT.md), [`DESIGN.md`](../../../DESIGN.md), [`AGENTS.md`](../../../AGENTS.md), and [`docs/Project Status & Handover.md`](../../../docs/Project%20Status%20&%20Handover.md).
2. **Run a lightweight `grill-me` interview (one question per turn):**
   - **Branch 1 — Product & Users:** Who is this for, what problem does it solve, and what is strictly out of scope for Phase 0 / v1?
   - **Branch 2 — Visual Direction & Anti-References:** What vibe should it feel like, what themes/languages (light/dark, RTL?) are needed, and what generic UI clichés must be avoided?
   - **Branch 3 — Tech Stack & Verification Commands:** What framework/language, database/auth, and exact `test` / `typecheck` / `lint` / `build` commands will be used?
   - **Branch 4 — Lean MCP Setup:** Which external tools (live docs, browser UI, database, GitHub) are needed right now? (Remind the user to keep `.mcp.json` gitignored.)
3. **Populate the living context files cleanly:**
   - Update [`PRODUCT.md`](../../../PRODUCT.md) with real users, scope, principles, and anti-references (remove all `[template]` placeholders).
   - Update [`DESIGN.md`](../../../DESIGN.md) with concrete color tokens, typography, spacing, and accessibility rules.
   - Update [`AGENTS.md`](../../../AGENTS.md) and [`CLAUDE.md`](../../../CLAUDE.md) with exact verification commands, framework Doc-First URLs, and project layout rules.
   - Initialize [`docs/Project Status & Handover.md`](../../../docs/Project%20Status%20&%20Handover.md) with the baseline snapshot and ordered first-milestone backlog.
4. **Verify baseline:**
   - If code/tests already exist, run `test`, `typecheck`, and `lint` and record the exact baseline in `Project Status & Handover.md`.
   - Confirm no secrets or real tokens were written to tracked files.
5. **Confirm ready:** Show the user a concise map of the customized docs and offer to run `grill-me` on Milestone 1.
