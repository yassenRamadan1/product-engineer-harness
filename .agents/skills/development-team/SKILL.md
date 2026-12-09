---
name: development-team
description: Coordinate a multi-agent engineering team (Planner, Scoped Implementers, Independent Reviewer, Monitor) using strong models for planning/review, efficient models for disjoint file implementation, and strict verification gates.
license: MIT
---

# Development Team

Use this skill when a task benefits from parallel execution across distinct files/modules or independent planning and code review. Read [`docs/workflow/multi-agent-rules.md`](../../../docs/workflow/multi-agent-rules.md) for the complete coordination contract.

## Roles & Model Selection

| Role | Responsibility | Recommended Model Tier |
| --- | --- | --- |
| **Lead Agent** | Owns outcome, user communication, task slicing, integration, and final verification | Strong / Inherited |
| **Planner(s)** | Inspects context + docs (`llms.txt` / Context7), spots constraints/risks, partitions disjoint file scopes | **Strongest reasoning model** |
| **Implementer(s)** | Executes concrete scoped slices on **non-overlapping files** with zero competing edits | **Fast, efficient coding model** |
| **Independent Reviewer** | Challenges implemented diff for bugs, edge cases, security/privacy, and spec drift (**never the implementer**) | **Strongest reasoning model** |
| **Monitor** | Tracks background tasks, blockers, dependencies, and check status; flags stalls immediately | Lightweight / Lead check-in |

If model selection or multi-agent spawning is unavailable in the host tool, state that limitation clearly and execute the same phases sequentially (Plan -> Build -> Independent Diff Self-Audit -> Verify).

## Execution Rules

1. **Require clarity before spawning:** Never dispatch builders on an ambiguous goal — finish `grill-me` first.
2. **Assign strictly disjoint file ownership:** Every implementer's brief must include:
   - Exact files/directories it owns (and files it must NOT touch)
   - Relevant excerpts from `PRODUCT.md`, `DESIGN.md`, and `Project Status & Handover.md`
   - Explicit acceptance criteria and checks to run
3. **Run in waves when dependencies exist:**
   - *Wave 1:* Shared types/contracts/schemas + planning
   - *Wave 2:* Parallel feature/module implementers
   - *Wave 3:* Integration + **Independent Reviewer** critique
   - *Wave 4:* Fix valid review findings + full automated & manual verification gates
4. **Lead owns the final verdict:** Never relay subagent "it works" claims without inspecting the integrated diff and running the project's test, typecheck, and lint suite yourself.
