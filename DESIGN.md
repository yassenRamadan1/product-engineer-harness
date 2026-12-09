# Design System & UX Rules

> Single source of truth for visual craft, layout hierarchy, and component behavior. Keep this aligned with `PRODUCT.md`.

## Visual Direction

`[Describe the aesthetic concisely — e.g., "Warm editorial paper canvas (`#F9F6F1`) with deep ink text (`#1C1B18`), single crimson primary accent (`#8C2626`), and generous whitespace. Content leads; chrome stays quiet."]`

## Color Tokens

| Token | Light Mode | Dark Mode | Usage |
| --- | --- | --- | --- |
| `canvas` | `#F9F6F1` *(example)* | `#141312` | Page background |
| `surface` | `#FFFFFF` *(example)* | `#1E1C1A` | Cards, grouped rows, sheets |
| `recessed` | `#F1EDE5` *(example)* | `#2A2724` | Input wells, subtle pills |
| `text` | `#1C1B18` *(example)* | `#ECE9E2` | Primary headings & body |
| `secondary` | `#6F6A61` *(example)* | `#A39E93` | Captions, metadata, placeholders |
| `accent` | `#8C2626` *(example)* | `#D96B61` | Primary CTA, active tab/filter |
| `border` | `#E4DDD2` *(example)* | `#2F2B27` | Hairline separators |
| `error` | `#B3261E` *(example)* | `#E18A80` | Destructive actions & alerts |

*(Never rely on color alone to convey status — pair with clear icons or text labels.)*

## Typography & Hierarchy

- **Display / Headings:** `[Font stack, sizes, weights, crisp line-height]`
- **Body / Controls:** `[Readable base size >= 15-16px, line-height >= 1.45]`
- **Monospace / URLs / IDs:** `[Isolated LTR direction when mixed inside RTL copy]`

## Layout, Spacing & Component Rules

- **Consistent corner radii:** `[e.g., 16px cards, 10px primary buttons, 999px filter pills]`
- **Primary actions stay obvious:** Limit each screen to one primary CTA; keep destructive actions separated and confirmed.
- **Required UI states:** Every data-driven screen must explicitly handle:
  1. **Loading** (non-jarring skeleton or subtle spinner)
  2. **Empty state** (clear explanation + direct next action)
  3. **Error / Offline state** (plain-English reason + retry button, preserving local user input)
  4. **Confirmation** (especially for delete account / delete data)

## Internationalization & RTL Rules *(Remove or customize if single-language)*

- Use logical layout properties (`margin-inline`, `padding-inline`, `direction: rtl | ltr`) instead of hardcoded left/right assumptions.
- Mirror directional icons (chevrons, back arrows) programmatically — never rely on raw Unicode `‹` / `›` characters that flip inconsistently across platforms.
- Never apply wide English `letter-spacing` to Arabic glyphs (breaks cursive ligatures).
- Isolate embedded English URLs, emails, and handles inside RTL sentences using directional isolation (`<bdi>` on web or `\u2068...\u2069` in native text).
