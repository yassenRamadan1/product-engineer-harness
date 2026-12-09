# Starter Prompts Library

Copy and paste these prompts directly into Claude Code, Antigravity, Cursor, Codex, or Gemini CLI.

---

## 1. Day-0 Project Setup (Beginners Start Here)

```text
Use .agents/skills/setup-project/SKILL.md to interview me about my new project and customize PRODUCT.md, DESIGN.md, AGENTS.md, CLAUDE.md, and docs/Project Status & Handover.md. Ask one question at a time.
```

---

## 2. Start Any Feature With `grill-me` (No Code Until Aligned)

```text
Use .agents/skills/grill-me/SKILL.md before writing any code. Read PRODUCT.md, DESIGN.md, and docs/Project Status & Handover.md first, then interview me one branch at a time about: [describe your feature or idea].
```

---

## 3. Execute a Small-to-Medium Feature (Doc-First + Best Effort)

```text
Follow AGENTS.md and docs/workflow/best-effort-rules.md:
1. Check docs/Project Status & Handover.md and installed package versions first (verify official docs before calling unfamiliar APIs).
2. Propose a concise implementation plan before editing.
3. Implement [feature] cleanly while respecting PRODUCT.md and DESIGN.md.
4. Run all tests, typecheck, and lint after your final edit and report exact verified results.
```

---

## 4. Launch Multi-Agent Team (`development-team`)

```text
Use .agents/skills/development-team/SKILL.md and docs/workflow/multi-agent-rules.md to build [milestone/feature]:
- Assign a strong reasoning planner to split work into strictly non-overlapping file ownership slices.
- Assign fast builders per slice with clear acceptance criteria.
- Assign an independent strong reviewer (different from builders) to challenge edge cases, security/privacy, and UI states.
- Fix valid findings, run test/typecheck/lint, and report verified results + anything not tested live.
```

---

## 5. Independent Security, Privacy & Quality Review

```text
Act as an Independent Reviewer per docs/workflow/multi-agent-rules.md and docs/workflow/best-effort-rules.md. Review the current git diff against PRODUCT.md, DESIGN.md, and docs/test-scenarios/critical.md. Report concrete bugs, missing error/offline states, privacy risks, or unverified assumptions with exact file and line references. Do not edit code yet.
```

---

## 6. Pre-Release Gate & Clean Commits (`verify-and-ship`)

```text
Run .agents/skills/verify-and-ship/SKILL.md: verify git diff scope, run test/typecheck/lint, audit for leaked secrets/PII, check relevant docs/test-scenarios/, update docs/Project Status & Handover.md, and create clean conventional commits.
```

---

## 7. Optimize Context Before `/compact` (`handover-and-compact`)

```text
Run .agents/skills/handover-and-compact/SKILL.md: run final verification checks, record any newly discovered Hard-Won Pitfalls and the updated baseline/backlog in docs/Project Status & Handover.md, and prepare a crisp summary so I can safely run /compact.
```
