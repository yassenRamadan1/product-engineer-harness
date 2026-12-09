# Project Status & Handover

> **Single Source of Truth for Fresh Contexts & `/compact` Continuity.**  
> Update this file at the end of every milestone or before running `/compact` using [`.agents/skills/handover-and-compact/SKILL.md`](../.agents/skills/handover-and-compact/SKILL.md).

**Last Verified:** `[YYYY-MM-DD]`  
**Branch / Commit:** `[main @ <commit-hash>]`  
**Environment / Target IDs:** `[e.g., Node v22, Expo SDK 58, Production Project ID]`

---

## 1. Current Verified Baseline

### Automated Checks (Record Exact Observed Results Only)
- `npm test` — `[Not yet run | Passed X/X suites (exit 0)]`
- `npm run typecheck` — `[Not yet run | Passed (exit 0)]`
- `npm run lint` — `[Not yet run | Passed (0 errors, 0 warnings)]`

### Manual / Device / Live Checks
- `[List real end-to-end flows verified by hand or mark explicitly as Not yet tested]`

---

## 2. Architecture & File Map

- **Entry / Config:** `[e.g., package.json, tsconfig.json, .env.example]`
- **Routes / Screens / Pages:** `[Key files]`
- **State / Data / Storage:** `[Key schemas, queries, sync modules]`
- **Shared Components / UI:** `[Key reusable primitives]`
- **Tests:** `[Test files and what each covers]`
- **Workflow Docs & Skills:** [`AGENTS.md`](../AGENTS.md), [`PRODUCT.md`](../PRODUCT.md), [`DESIGN.md`](../DESIGN.md), [`.agents/skills/`](../.agents/skills/), [`docs/workflow/`](./workflow/)

---

## 3. Environment & Integrations Snapshot

- **Active MCPs:** `[List enabled MCP servers and whether credentials live in .mcp.json (gitignored)]`
- **External Services:** `[Auth, DB, Storage, Analytics, CI/CD — never write actual secret values here]`
- **Local Services / Daemons:** `[Ports, emulators, or background servers]`

---

## 4. Hard-Won Pitfalls & Critical Constraints

> **Rule:** Every painful bug, SDK quirk, or platform trap solved gets a 1–3 line entry here so a fresh agent never hits it again.

1. **[Template Example — Replace With Real Findings]:** Never trust cached framework memory; verify API signatures against the installed version in `package.json` / lockfile first.
2. `[Add OS / shell / Windows / macOS quirks here]`
3. `[Add database migration / offline persistence / RTL / build signing traps here]`

---

## 5. Ordered Next-Steps Backlog

1. **`[Priority 1 — Next Immediate Task]`**
   - Context / acceptance criteria / exact files involved.
2. **`[Priority 2 — Upcoming Milestone]`**
   - Clear scope & dependencies.
3. **`[Lower Priority / Technical Debt]`**
   - Non-blocking cleanup items deferred intentionally.

---

## 6. Quick-Start Verification Commands

```bash
# Exact commands the next agent should run immediately after reading this file
npm test
npm run typecheck
npm run lint
```
