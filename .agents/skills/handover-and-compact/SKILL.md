---
name: handover-and-compact
description: Optimize context and preserve institutional memory before ending a session or running /compact. Runs verification, updates docs/Project Status & Handover.md (including Hard-Won Pitfalls), and produces a clean fresh-start summary.
license: MIT
---

# Handover & Compact

Use this skill whenever the context window grows large, a major milestone finishes, or before running `/compact`. See [`docs/workflow/memory-optimization.md`](../../../docs/workflow/memory-optimization.md) for the theory behind this ritual.

## Step-by-Step Ritual

1. **Check git & workspace state:**
   - Inspect modified/untracked files (`git status --short`), ensure no temporary scratch scripts or secrets are left in tracked folders, and check whether any background daemons or dev servers are still running.
2. **Run fresh verification gates (if code changed):**
   - Run the project's `test`, `typecheck`, and `lint` commands from `AGENTS.md`.
   - Record **exact** counts, exit codes, and anything NOT tested (e.g., iOS build or physical device tests).
3. **Update [`docs/Project Status & Handover.md`](../../../docs/Project%20Status%20&%20Handover.md):**
   - Update `Last Verified`, `Branch / Commit`, and Section 1 (`Current Verified Baseline`).
   - Update Section 2 (`Architecture & File Map`) for any newly added modules, routes, or test suites.
   - Add **every non-obvious bug, SDK quirk, OS lock, or UI trap discovered in this session** to Section 4 (`Hard-Won Pitfalls & Critical Constraints`) so future agents never repeat it.
   - Re-order Section 5 (`Ordered Next-Steps Backlog`) so the very next priority is crystal clear for a cold-start agent.
4. **Keep root docs lean:** Ensure `AGENTS.md` and `CLAUDE.md` stay concise rather than accumulating session logs.
5. **Present the handover & recommend `/compact`:**
   - Summarize: what shipped, what passed verification, what remains uncommitted/pending, and the exact #1 next step.
   - Explicitly invite the user to run `/compact` (or start a fresh conversation) confident that zero context will be lost.
