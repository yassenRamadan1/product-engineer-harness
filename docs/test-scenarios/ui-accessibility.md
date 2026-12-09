# UI & Accessibility

> Visual craft, cross-direction layout, theming, and assistive technology checks.

## UA-01: Light, Dark & System Appearance
- **Steps:** Switch between System, Light, and Dark modes across every screen, sheet, modal, and empty state.
- **Expected:** WCAG AA text contrast everywhere; zero white-on-white or invisible borders.

## UA-02: Bilingual LTR & RTL Layout *(If Multilingual)*
- **Steps:** Switch language (e.g., English LTR <-> Arabic RTL) with mixed-direction content (Arabic text + English URLs/handles).
- **Expected:** Navigation chevrons/back arrows mirror accurately, cursive Arabic text renders cleanly without `letter-spacing` breaks, and embedded URLs remain isolated in LTR order.

## UA-03: Responsive Viewports & Font Scaling
- **Steps:** Test smallest supported screen width and largest OS Accessibility text size.
- **Expected:** No clipped headlines, overflowing buttons, or obscured form submit footers inside modals/sheets.

## UA-04: Touch Targets, Reduced Motion & Screen Readers
- **Steps:** Enable screen reader (VoiceOver / TalkBack) + Reduce Motion -> navigate primary flows.
- **Expected:** Interactive targets >= 44pt / 48dp, meaningful accessibility labels & roles, respectful animation reduction.
