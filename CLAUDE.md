# CLAUDE.md

Guidance for **Claude Code** (and compatible Anthropic coding agents) working in this repository.

## Fresh-Context Handover (Start Here)

1. Read [`docs/Project Status & Handover.md`](docs/Project%20Status%20&%20Handover.md) first for the verified baseline, architecture file map, hard-won pitfalls, and ordered next-steps backlog.
2. Read [`AGENTS.md`](AGENTS.md), [`PRODUCT.md`](PRODUCT.md), and [`DESIGN.md`](DESIGN.md) for stack rules, best-effort engineering gates, product anti-references, and UI standards.

## Workflow & Skills

- **New feature or unclear requirements?** Run [`.agents/skills/grill-me/SKILL.md`](.agents/skills/grill-me/SKILL.md) first—no code until decision branches are resolved.
- **New repository setup?** Run [`.agents/skills/setup-project/SKILL.md`](.agents/skills/setup-project/SKILL.md).
- **Multi-agent build?** Follow [`.agents/skills/development-team/SKILL.md`](.agents/skills/development-team/SKILL.md) and [`docs/workflow/multi-agent-rules.md`](docs/workflow/multi-agent-rules.md) (strong planner + independent reviewer, fast scoped builders on disjoint files).
- **Ending a session or high context usage?** Run [`.agents/skills/handover-and-compact/SKILL.md`](.agents/skills/handover-and-compact/SKILL.md) before `/compact`.

## Required Verification Before Finishing

Keep this list mirrored with `AGENTS.md`:

```bash
npm test
npm run typecheck
npm run lint
```

Never log raw PII, credentials, or secrets in telemetry/logs, and never claim tests or builds pass without running them after your final edit.
