# Beginner's Guide to Product Engineer Harness

Welcome! You don't need years of AI tooling experience to ship clean, production-quality software with coding agents. Follow this simple 5-step rhythm from Day 0 through every release.

---

## Step 1 — Set Up Your Repo Once (5 Minutes)

1. Click **Use this template** on GitHub to create your project repository and clone it locally.
2. Open your AI coding assistant (Claude Code, Antigravity, Cursor, or Codex) in the project root.
3. Paste the **Setup Project** prompt from [`prompts/starter-prompts.md`](../../prompts/starter-prompts.md):
   > *"Use `.agents/skills/setup-project/SKILL.md` to interview me and fill out `PRODUCT.md`, `DESIGN.md`, `AGENTS.md`, `CLAUDE.md`, and `docs/Project Status & Handover.md` for my project."*
4. Answer the agent's questions one by one. In ~3 minutes, your AI has a crystal-clear blueprint of your app, style, anti-references, and commands.

---

## Step 2 — Always Start New Ideas With `grill-me`

**Beginner mistake:** *"Build me a habit tracker app with sync and notifications."*  
**What happens:** The AI invents random screens, chooses the wrong database, and creates bloated UI you hate.

**The Harness Way:**
> *"Use `grill-me` before writing any code for [feature or idea]."*

Let the agent grill you on one decision at a time (e.g., *"Should it work offline first?"*, *"Do users need accounts on Day 1?"*, *"What happens when sync fails?"*). When you say "looks good", you already share a rock-solid spec.

---

## Step 3 — Build Small or Dispatch the Multi-Agent Team

- **Small task (1–2 files):** Let one agent plan, implement, and verify directly.
- **Big task (backend + UI + tests + docs):** Invoke `development-team` ([`.agents/skills/development-team/SKILL.md`](../../.agents/skills/development-team/SKILL.md)).
  - A strong planner splits files cleanly so two agents never overwrite each other.
  - Fast builders implement their assigned files in parallel.
  - An **independent reviewer** catches bugs and missing edge cases before you ever ship.

---

## Step 4 — Verify Honestly Before Saying "Done"

Before accepting any change, run (or ask your agent to run) [`verify-and-ship`](../../.agents/skills/verify-and-ship/SKILL.md):
- Automated checks pass **after the last edit** (`test`, `typecheck`, `lint`).
- Relevant manual scenarios in [`docs/test-scenarios/`](../test-scenarios/README.md) are checked (especially offline/empty/error states and delete/privacy flows).

---

## Step 5 — Handover & `/compact` Often

Whenever a chat gets long or you finish a feature, say:
> *"Run `handover-and-compact` so I can `/compact`."*

The agent updates [`docs/Project Status & Handover.md`](../Project%20Status%20&%20Handover.md) with what works, what bugs were learned (**Hard-Won Pitfalls**), and what comes next. Then you can safely `/compact` or open a brand-new session—your next agent reads `Handover.md` and picks up seamlessly without losing a single detail.

---

## Quick Troubleshooting for Beginners

| Problem | Fix in This Harness |
| --- | --- |
| "The AI keeps using outdated library syntax!" | Remind it of **Rule 2 (Doc-First)** in `AGENTS.md` or enable `context7` in `.mcp.json`. |
| "The AI UI looks generic and messy!" | Tighten your **Anti-References** in `PRODUCT.md` and tokens in `DESIGN.md`. |
| "The AI keeps breaking earlier features!" | Add regression tests + check [`docs/test-scenarios/`](../test-scenarios/README.md) + log the trap in **Hard-Won Pitfalls**. |
| "The AI is getting slow and forgetful in this chat!" | Run `handover-and-compact` and `/compact`! |
