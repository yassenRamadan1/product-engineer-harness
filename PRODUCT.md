# Product Specification

> Keep this document crisp and opinionated. Agents read this to make thousands of small product decisions without asking you every time. Run `setup-project` or `grill-me` to fill this out.

## Product Name & One-Line Pitch

`[App Name]` — `[One clear sentence describing who it helps and what pain it removes.]`

## Users & Context

- **Primary users:** `[Who are they? What are they trying to finish?]`
- **Real-world environment:** `[Desktop at work, mobile while commuting on flaky 3G, offline-first, shared family tablet, etc.]`

## Core Problem & Value Proposition

`[2-4 sentences explaining the problem today, why existing tools fall short, and what the core loop of this product does better.]`

## Brand Personality

`[3-5 concrete adjectives + tone examples. Example: "Warm, thoughtful, restrained — like paper and editorial ink. Short plain labels over marketing hype."]`

## Anti-References (What We Must NEVER Build)

> **Crucial for AI agents:** Telling an agent what *not* to build prevents 80% of generic "AI slop".

- `[No neon purple gradients, generic SaaS bento dashboards, sparkle/AI icons everywhere]`
- `[No forced onboarding account wall if offline/guest mode makes sense]`
- `[No fake metrics, placeholder content presented as real, or features outside the current phase]`

## Design & Product Principles

1. `[Core invariant #1 — e.g., Capture first; optional enrichment never blocks saving.]`
2. `[Core invariant #2 — e.g., Offline reads and writes work immediately without a spinner.]`
3. `[Core invariant #3 — e.g., Respect user control and explicit confirmation before destructive actions.]`
4. `[Core invariant #4 — e.g., Keep error and empty states clear, actionable, and honest.]`

## Current Phase Scope

### In Scope (Build Now)
- `[Feature / flow 1]`
- `[Feature / flow 2]`
- `[Feature / flow 3]`

### Explicitly Out of Scope (Defer Until Later)
- `[e.g., Team billing, cloud AI inference, public social feeds]`

## Accessibility, Language & Inclusion

- Target WCAG AA contrast (`>= 4.5:1` body text, `>= 3:1` large text & UI controls).
- Minimum touch targets: `44 × 44 pt` (iOS) / `48 × 48 dp` (Android) / comfortable click targets on web.
- Languages & directionality: `[English LTR only | Bilingual English LTR + Arabic RTL with mirrored navigation & isolated URLs]`.
- Respect system reduced-motion, font scaling, and light/dark appearance preferences.
