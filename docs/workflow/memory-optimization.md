# Context & Memory Optimization Playbook

AI coding agents do **not** get smarter as a chat grows longer—they degrade. As thousands of lines of file dumps, terminal logs, and solved dead-ends pile up inside the context window, attention blurs and mistakes spike ("context rot").

This harness solves context rot with four simple engineering practices.

---

## 1. Progressive Disclosure (Keep Root Files Lean)

Do **not** stuff your entire BRD, design system, test catalog, and changelog into `AGENTS.md` or `CLAUDE.md`.
- **Root entry files (`AGENTS.md`, `CLAUDE.md`)** stay compact (`~60-120` lines): just pointers, build/test commands, and core guardrails.
- **Modular Playbooks (`docs/workflow/*.md`) & Skills (`.agents/skills/*/SKILL.md`)** load **only on demand** when the task needs them.
- **Result:** Every fresh session starts with ~85% of its context window free for actual reasoning and code.

---

## 2. Fresh-Context Handover (`docs/Project Status & Handover.md`)

Chat history is ephemeral; Markdown files in git are permanent memory.

[`docs/Project Status & Handover.md`](../Project%20Status%20&%20Handover.md) acts as your project's external RAM. Every fresh agent reads it in seconds and knows:
- Which automated & physical device tests passed last (`Verified Baseline`)
- Where every module lives (`Architecture & File Map`)
- Every environment constraint, SDK quirk, and OS pitfall (`Hard-Won Pitfalls`)
- Exactly what to build next (`Ordered Next-Steps Backlog`)

---

## 3. The `/compact` Ritual (`handover-and-compact` Skill)

When should you compact or start a fresh chat?
- Right after completing a milestone or PR.
- Whenever tool logs/builds have bloated the conversation (`>60%` context used).
- Whenever the agent starts repeating earlier mistakes or forgetting rules in `AGENTS.md`.

**Before running `/compact`**, always run [`.agents/skills/handover-and-compact/SKILL.md`](../../.agents/skills/handover-and-compact/SKILL.md) so:
1. All test/typecheck/lint results are freshly recorded.
2. Newly discovered pitfalls are permanently written into `Project Status & Handover.md`.
3. The backlog reflects reality before old conversation turns are summarized away.

---

## 4. Isolate Noisy Work & Read Code Economically

- **Subagent Isolation:** Never paste a 2,000-line stack trace or scan 30 files inside the main coding thread if a read-only `research` subagent can inspect them in its own context and return a 10-line answer with exact file/line references.
- **Locate Before Reading:** Search with `rg -n` / `Select-String` to find exact line numbers first, then read targeted line ranges (`100-150` lines) rather than loading huge files whole.
- **Never Re-Read Unchanged Files:** Avoid reading the same file multiple times in one session unless it was modified.
- **Scratch Outside Git:** Put one-off scripts, rendered screenshots, or raw debug captures in ignored folders (`store-assets/raw/`, OS scratch directories) rather than cluttering tracked source folders.
