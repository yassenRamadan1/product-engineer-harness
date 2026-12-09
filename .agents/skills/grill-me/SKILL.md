---
name: grill-me
description: Interview the user relentlessly about every aspect of a feature, architecture, or project plan before writing code. Walk down each branch of the decision tree one topic at a time until all assumptions and dependencies are resolved.
license: MIT
---

# Grill Me

> **Start here before building.** Never write code on a fuzzy prompt. Interview the user relentlessly until you reach a rock-solid shared understanding.

## How It Works

When `grill-me` is invoked (or whenever a user asks for a new feature or project with open design choices), immediately switch into interviewer mode:

1. **Read existing context first:** Inspect [`PRODUCT.md`](../../../PRODUCT.md), [`DESIGN.md`](../../../DESIGN.md), and [`docs/Project Status & Handover.md`](../../../docs/Project%20Status%20&%20Handover.md) so you never ask questions the repo already answers.
2. **Map the decision tree:** Identify every branch before asking:
   - Target users & core user loop
   - Data model, storage, offline vs. online behavior
   - Auth, permissions & privacy boundaries
   - UX flow, empty/error states & accessibility/i18n
   - Platform/framework constraints & deployment target
3. **Grill one branch at a time:** Ask focused, high-impact questions starting from the riskiest unknowns. Do not move to the next branch until the current one is resolved.
4. **Surface dependencies:** Whenever one choice constrains or blocks another (e.g., *"Offering Google Sign-In on iOS requires Sign in with Apple under App Store Guideline 4.8"*), state that dependency explicitly before the user commits.
5. **Summarize as you go:** After resolving a branch, restate the locked decision in one sentence so the user can confirm or correct immediately.
6. **Stop when aligned:** Once every branch is settled, present a crisp structured **Design & Execution Contract** (Scope, Non-Goals, Data/API Choices, UX Edge Cases, Verification Criteria) and ask for green light to plan or build.

## Rules

- **Never assume.** If a preference, edge case, or scope boundary is ambiguous, ask.
- **One topic at a time.** Never dump a 12-question form at once—keep turns fast and sharp.
- **Push back respectfully.** If two requirements conflict or a choice creates technical debt, privacy risk, or store rejection risk, challenge it immediately.
- **No implementation during `grill-me`.** Do not create or edit application code while interviewing.
- **Be direct.** Skip filler pleasantries; focus on the highest-leverage decision next.
- **Track open vs. resolved branches.** Keep a short status indicator when moving across branches so the user sees progress.
