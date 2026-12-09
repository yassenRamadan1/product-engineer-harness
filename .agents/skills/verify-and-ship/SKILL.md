---
name: verify-and-ship
description: Final pre-commit quality gate for Product Engineer Harness. Executes automated tests/typecheck/lint, reviews docs/test-scenarios/, scans for leaked secrets or PII, and prepares clean conventional commits.
license: MIT
---

# Verify & Ship

Run this skill before declaring a feature complete, cutting a release build, or pushing changes to GitHub.

## 1. Diff & Scope Sanity Check

- Review `git status --short` and `git diff --stat`.
- Verify every modified file belongs to the requested task (no stray debug logs, unused imports, dead files, or `any`/`@ts-ignore` shortcuts).
- Verify no new comments removed unrelated existing documentation or docstrings.

## 2. Automated Verification Gates

Run the exact commands listed in [`AGENTS.md`](../../../AGENTS.md) **after your final edit**:

- Unit & integration tests (`npm test` or equivalent)
- Typechecker (`npm run typecheck` or equivalent)
- Linter (`npm run lint` or equivalent)
- Production bundle / build smoke check (when applicable)

> If a check fails twice while attempting a fix, **stop guessing**, inspect the root cause, and re-plan with the user.

## 3. Manual Scenario & Privacy Audit

- Check relevant cases in [`docs/test-scenarios/`](../../../docs/test-scenarios/README.md) (`happy.md`, `critical.md`, `edge-cases.md`, `ui-accessibility.md`).
- Confirm zero secrets, `.env` values, keystores, or PII telemetry (raw URLs, emails, search text) exist in staged files or logs.
- Confirm `.gitignore` excludes local keys, builds, and `.mcp.json`.

## 4. Clean Commits & Honest Report

- Group changes into focused, conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
- Report to the user using strict honesty: cite only exact observed test counts, commands, file paths, and explicitly note anything that could **not** be run in the current environment.
- Update [`docs/Project Status & Handover.md`](../../../docs/Project%20Status%20&%20Handover.md) before finishing.
