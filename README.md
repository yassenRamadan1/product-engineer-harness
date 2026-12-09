<p align="center">
  <img src="assets/banner.png" alt="Product Engineer Harness — Monochrome Mascot Banner" width="100%" />
</p>

# Product Engineer Harness

**A beginner-friendly, MIT-licensed agentic engineering template** for shipping real products with AI coding agents—combining living product/design docs, relentless pre-build discovery (`grill-me`), multi-agent coordination, lean MCP hygiene, context/memory optimization, and non-negotiable best-effort engineering rules.

> Works out of the box with **Claude Code**, **Antigravity**, **Cursor**, **Codex**, **Windsurf**, **Gemini CLI**, and any agent that reads `AGENTS.md` + `.agents/skills/`.

---

## Why This Harness Exists

Most beginners fail with AI coding agents for the same four reasons:

1. **Jumping straight into code** on vague prompts — so the AI guesses architecture, UX, and edge cases wrong.
2. **Context rot** — long chats fill up, the agent forgets earlier constraints, repeats old bugs, and hallucinates APIs.
3. **No living memory** — every new session starts blind, forcing you to re-explain your codebase and hard-won pitfalls.
4. **"Looks done" without verification** — bloated diffs, AI-slop UI, skipped tests, and guessed library APIs.

**Product Engineer Harness** turns your repository into a structured operating system for AI agents: every session starts grounded, interviews before guessing, isolates heavy work across focused agent roles, verifies honestly, and compacts cleanly into a living handover document.

---

## The Product Engineer Loop

```mermaid
flowchart LR
    A["1. Start with Grill Me<br/>(grill-me skill)"] --> B["2. Living Context<br/>(AGENTS / PRODUCT / DESIGN)"]
    B --> C["3. Plan & Doc-First<br/>(Verify real SDK docs)"]
    C --> D["4. Multi-Agent Build<br/>(Planner · Builder · Reviewer)"]
    D --> E["5. Independent Review &<br/>Verify Gates (Test/Lint/TSC)"]
    E --> F["6. Handover & /compact<br/>(Update Handover.md & reset)"]
    F -->|Fresh session| B
```

---

## 5-Minute Beginner Quickstart

1. **Click "Use this template"** on GitHub (or clone this repo) to create your project repository.
2. **Copy the MCP starter config (optional):**
   ```bash
   cp .mcp.json.example .mcp.json
   ```
   Keep only the MCP servers you actively need enabled (see [`docs/workflow/mcps-playbook.md`](docs/workflow/mcps-playbook.md)).
3. **Open your AI coding agent** in the project root and paste the starter prompt from [`prompts/starter-prompts.md`](prompts/starter-prompts.md):
   > *"Use the `setup-project` skill to interview me and fill out `PRODUCT.md`, `DESIGN.md`, `AGENTS.md`, `CLAUDE.md`, and `docs/Project Status & Handover.md` for my project."*
4. **Before building any feature**, invoke `grill-me`:
   > *"Use `grill-me` before writing any code for [feature idea]."*
5. **When context gets long or a milestone finishes**, run `handover-and-compact`:
   > *"Prepare handover using `handover-and-compact` so we can `/compact` and start fresh."*

New to agentic workflows? Start with [`docs/workflow/beginner-guide.md`](docs/workflow/beginner-guide.md).

---

## Compatibility Matrix

| Tool / Agent | Reads `AGENTS.md` | Reads `CLAUDE.md` | Reads `.agents/skills/` | Supports MCP |
| --- | --- | --- | --- | --- |
| **Antigravity / Gemini CLI** | Yes | Optional | Yes | Yes |
| **Claude Code** | Link from `CLAUDE.md` | Yes | Yes | Yes |
| **OpenAI Codex CLI / App** | Yes | — | Yes | Yes |
| **Cursor** | Yes | Optional | Yes | Yes |
| **Windsurf** | Yes | — | Yes | Yes |

---

## Repository Map

```text
product-engineer-harness/
├── assets/
│   ├── banner.png                      # Monochrome editorial README hero banner
│   └── mascot.png                      # Black-and-white Product Engineer mascot illustration
├── AGENTS.md                           # Universal agent contract (read first every session)
├── CLAUDE.md                           # Lightweight Claude Code entry pointer
├── PRODUCT.md                          # Users, purpose, brand, anti-references & scope
├── DESIGN.md                           # Palette, typography, layout, accessibility & i18n rules
├── .mcp.json.example                   # Lean MCP starter config (env placeholders only)
├── .agents/
│   └── skills/
│       ├── grill-me/SKILL.md           # Relentless decision-tree interview before coding
│       ├── setup-project/SKILL.md      # Guided beginner project & docs initializer
│       ├── development-team/SKILL.md   # Multi-agent Planner/Builder/Reviewer/Monitor lead
│       ├── handover-and-compact/SKILL.md # Verification + Handover.md update + /compact ritual
│       └── verify-and-ship/SKILL.md    # Automated + manual quality gates & clean commits
├── docs/
│   ├── Project Status & Handover.md    # Single-source-of-truth living session memory
│   ├── workflow/
│   │   ├── beginner-guide.md           # Step-by-step zero-to-one guide for beginners
│   │   ├── best-effort-rules.md        # 10 non-negotiable engineering craft & rigor rules
│   │   ├── multi-agent-rules.md        # Role split, model tiering, ownership & wave execution
│   │   ├── memory-optimization.md      # Progressive disclosure, compaction & pitfall registry
│   │   └── mcps-playbook.md            # Lean MCP stack, schema budget & secret safety
│   └── test-scenarios/
│       ├── README.md                   # Manual regression testing playbook
│       ├── happy.md                    # Core end-to-end user journeys
│       ├── critical.md                 # Data loss, auth, privacy & billing invariants
│       ├── edge-cases.md               # Offline, malformed input, concurrency & retries
│       └── ui-accessibility.md         # Responsive, dark mode, RTL/LTR, contrast & a11y
└── prompts/
    └── starter-prompts.md              # Copy-paste prompts for every workflow stage
```

---

## Core Pillars at a Glance

- **Start with `grill-me`:** Never let an agent write code from an ambiguous prompt. Walk down every branch of the decision tree—one question at a time—until constraints, UX, data model, and edge cases are crystal clear.
- **Doc-First Truth:** Never trust stale training weights. Check lockfiles/`package.json` and read live official documentation (`context7` MCP or `llms.txt`) before calling framework APIs.
- **Best-Effort Engineering Rules:** Fix root causes (never silence tests or linters), follow `PRODUCT.md` anti-references to avoid generic AI UI, escalate after two failed attempts instead of guessing blindly, and report only verified results ([`best-effort-rules.md`](docs/workflow/best-effort-rules.md)).
- **Multi-Agent Discipline:** Pair strong reasoning models for planning and independent review with fast builders assigned to **strictly non-overlapping files**, plus a monitor checking stalls ([`multi-agent-rules.md`](docs/workflow/multi-agent-rules.md)).
- **Memory Optimization:** Keep `AGENTS.md` lean, use progressive disclosure for deep playbooks, update [`docs/Project Status & Handover.md`](docs/Project%20Status%20&%20Handover.md) before compaction, and turn every painful bug into a permanent **Hard-Won Pitfall** entry ([`memory-optimization.md`](docs/workflow/memory-optimization.md)).
- **Lean MCP Hygiene:** Enable only active MCP tools so tool-schema definitions don't bloat context; prefer read-only credentials by default ([`mcps-playbook.md`](docs/workflow/mcps-playbook.md)).

---

## License

Released under the [MIT License](LICENSE). Use, fork, remix, and adapt freely for personal, open-source, or commercial projects.
