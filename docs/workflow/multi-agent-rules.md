# Multi-Agent Coordination Rules

Using multiple agents well gives huge speedups and dramatically fewer bugs. Using them carelessly causes merge conflicts, duplicated code, and hallucinated "it works" reports. Follow these rules on every delegated task.

---

## 1. When to Use Single Agent vs. Multi-Agent

| Situation | Best Mode |
| --- | --- |
| Small 1–2 file bug fix or quick copy tweak | **Single agent** (delegation overhead isn't worth it) |
| Need to read/search 15+ files or noisy logs | **Lead + Read-Only Research Subagent** (keeps noisy output out of main context) |
| Multi-module feature (backend + UI + tests + docs) | **Full `development-team`** ([`.agents/skills/development-team/SKILL.md`](../../.agents/skills/development-team/SKILL.md)) |
| Reviewing a risky PR or security/sync change | **Implementer + Independent Reviewer** (never skip independent review) |

---

## 2. Role Architecture & Model Tiering

| Role | Job | Model Choice |
| --- | --- | --- |
| **Lead / Coordinator** | Interfaces with the user, owns architecture coherence, integrates diffs, runs final checks | Strong / Inherited |
| **Planner(s)** | Maps dependencies, reads docs, splits work into **disjoint file slices** | **Strongest reasoning model** |
| **Implementer(s)** | Writes code + unit tests strictly inside assigned files | **Fast, efficient coding model** |
| **Independent Reviewer** | Audits diff for logic errors, edge cases, privacy/security leaks, and spec compliance | **Strongest reasoning model** |
| **Monitor** | Checks subagent states, flags stalled workers, ensures checks finish cleanly | Lightweight / Lead check-in |

> **Golden Rule of Model Allocation:** Never spend slow heavyweight reasoning tokens on boilerplate file writing, and **never** ask a cheap fast builder to do architectural planning or final code review.

---

## 3. Non-Overlapping File Ownership Contract

Every implementer brief **must** state explicitly:
1. **Goal & Acceptance Criteria** (what "done" looks like)
2. **Exact File Scope Owned** (files it can create/edit)
3. **Read-Only Context Files** (`PRODUCT.md`, `DESIGN.md`, `Project Status & Handover.md`, shared types)
4. **Forbidden Files** (anything owned by sibling implementers or shared harnesses)
5. **Checks to Run** before reporting back

If two builders need to touch the same core type or utility file, **sequence them in Waves** instead of letting them race:
- **Wave 1:** Shared schema / types / contracts (one agent or Lead).
- **Wave 2:** Parallel implementation across disjoint slices (e.g., Agent A: `src/data/`, Agent B: `src/screens/`, Agent C: `tests/` + `docs/`).
- **Wave 3:** Lead integrates + dispatches **Independent Reviewer**.
- **Wave 4:** Lead / Implementer fixes valid findings + runs full verification suite.

---

## 4. Independent Reviewer Checklist

An Independent Reviewer must **never** be the same agent context that wrote the implementation. Ask the Reviewer to challenge:
- Does the diff satisfy every requirement from `grill-me` and `PRODUCT.md`?
- Are offline states, timeouts, empty states, retries, and error paths handled without silent failures?
- Is there duplicated logic that should be a single helper?
- Are telemetry/logs free of raw PII / URLs / secrets?
- Did the Lead actually observe `test`, `typecheck`, and `lint` pass after the final fix?

---

## 5. Stall & Fallback Protocol

- Never poll subagents in a tight loop — wait reactively or check status via the Monitor only when work stalls.
- If a subagent fails twice or hits a missing assumption outside its slice, **stop it and escalate to planning** rather than letting it improvise across unowned files.
- If the host agent environment does not support parallel subagents, run the exact same **Wave 1 -> Wave 2 -> Wave 3 (Fresh-Eyes Self-Audit) -> Wave 4** loop sequentially.
