# Best-Effort Engineering Rules

These **10 non-negotiable rules** turn an AI coding assistant from an unpredictable autocomplete tool into a reliable product engineer.

---

## Rule 1 — Always Start Ambiguous Work With `grill-me`
Never accept the first draft an AI guesses from a two-line prompt. Before writing code for a new project, feature, or architecture change, run [`.agents/skills/grill-me/SKILL.md`](../../.agents/skills/grill-me/SKILL.md) to walk down every branch of the decision tree one question at a time (data model, UX, offline behavior, edge cases, dependencies).

## Rule 2 — Never Trust Stale Training Data (Doc-First)
Frameworks and SDKs change APIs every major release. Before writing code that uses external libraries or platform APIs:
1. Check the exact installed version in `package.json`, `pyproject.toml`, or lockfiles.
2. Fetch live versioned documentation (`context7` MCP, official `llms.txt`, or versioned docs URLs) rather than guessing from model memory.

## Rule 3 — Fix Root Causes, Never Mask Symptoms
- **Never** delete or weaken failing tests, loosen TypeScript/typecheck strictness (`any`, `@ts-ignore`), disable lint rules, or wrap broken logic in silent `try { ... } catch {}` blocks.
- Fix the underlying bug cleanly, and add a targeted regression test so it stays fixed.

## Rule 4 — Craft Over "AI Slop" (Respect `PRODUCT.md` & `DESIGN.md`)
Always obey the **Anti-References** in [`PRODUCT.md`](../../PRODUCT.md) and visual tokens in [`DESIGN.md`](../../DESIGN.md):
- No generic purple gradients, noisy dashboards, or fake placeholder copy shipped as real.
- Handle **Loading**, **Empty**, **Offline / Error**, and **Confirmation** states on every real user flow.
- Keep accessibility (contrast, touch targets) and RTL/LTR directionality first-class from day one.

## Rule 5 — Keep Edits Clean, Scoped & DRY
- Reuse existing helpers, components, and patterns instead of duplicating logic across files.
- Keep functions small and single-purpose with shallow nesting and early returns.
- Preserve existing unrelated comments, docstrings, and working code outside your task scope.

## Rule 6 — Two-Failure Escalation Rule
Your first failed attempt at a build, test, or migration fix is yours to debug and repair. If a verification step fails **twice** cleanly:
- **Stop** brute-forcing a third hack.
- Report exact error logs, what was tested, and what the plan assumed — then re-plan cleanly with a stronger reasoning model or the user.

## Rule 7 — Mandatory Verification Gates
No task is "done" until the required checks in [`AGENTS.md`](../../AGENTS.md) (`test`, `typecheck`, `lint`, plus build/UI smoke checks when relevant) pass **after your final edit**. Never claim checks passed on memory from an earlier edit.

## Rule 8 — Strict Honest Reporting
- State only file paths, symbol names, behaviors, and test/command outputs directly observed in this session.
- Separate **verified locally** from **not yet tested** (e.g., iOS device checks on Windows, production OAuth keys, manual store flows).

## Rule 9 — Security & Privacy by Default
- Never commit `.env`, `.mcp.json`, keystores (`*.jks`, `*.p12`), or real API keys.
- Never log raw user URLs, emails, search queries, passwords, or private tokens into analytics, Crashlytics, or plain logs.

## Rule 10 — Turn Every Painful Bug Into Permanent Harness Memory
Whenever you solve a subtle SDK version mismatch, OS file lock, offline cache trap, or RTL rendering bug, immediately add a concise rule to Section 4 (**Hard-Won Pitfalls**) of [`docs/Project Status & Handover.md`](../Project%20Status%20&%20Handover.md). That ensures neither you nor any future agent pays for the same bug twice.
