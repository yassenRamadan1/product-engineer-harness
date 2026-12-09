# Test Scenarios

Manual regression and release-gate scenarios for **`[Project Name]`**. Automated unit tests catch logic regressions, while these suites verify real runtime behavior (UI, permissions, offline sync, OAuth, builds, and accessibility).

| Suite | Focus |
| --- | --- |
| [Happy Paths](happy.md) | Core end-to-end onboarding, primary create/read/search/organize flows, optional sync |
| [Critical Scenarios](critical.md) | Data loss, account privacy, sync conflict resolution, account/data deletion, release signing |
| [Edge Cases](edge-cases.md) | Offline mode, malformed input, network drops, rapid repeated taps, background retries |
| [UI & Accessibility](ui-accessibility.md) | Responsive sizes, Light/Dark themes, RTL/LTR mirroring, font scaling, screen readers |

## Setup & Reporting Rules

- Run automated gates (`npm test`, `npm run typecheck`, `npm run lint`) alongside manual checks.
- Test on both a fresh install and an upgrade over a seeded prior build when shipping updates.
- Record **build version, platform/OS, language, theme, network state, case ID, and actual result** (`PASS`, `FAIL`, `BLOCKED`, or `SKIPPED`) — never assume a case passed without running it.
