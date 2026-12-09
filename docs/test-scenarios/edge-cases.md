# Edge Cases

> Boundary inputs, unstable networks, rapid concurrency, and failure recovery.

## EC-01: Malformed, Empty & Hostile Input
- **Steps:** Submit whitespace-only fields, oversized payloads, mixed punctuation/URLs, SQL/HTML special characters (`' OR 1=1 --`, `<script>`, emoji, 100%).
- **Expected:** Clean validation feedback; zero crashes, injection bugs, or corrupted search queries.

## EC-02: Network Drop & Timeout During Sync / Enrichment
- **Steps:** Start cloud sync or remote fetch -> toggle Airplane Mode mid-request.
- **Expected:** Bounded timeout triggers cleanly; honest offline status shown; local changes queued safely for retry.

## EC-03: Rapid Repeated Submissions & Deduplication
- **Steps:** Rapidly double-tap Save / Delete / Sync buttons or share duplicate payloads in quick succession.
- **Expected:** No duplicate records, race-condition lockups, or unhandled exceptions.

## EC-04: Auth Cancellation & Stale Session Recovery
- **Steps:** Start OAuth login or account deletion -> press Cancel on OS prompt -> retry cleanly.
- **Expected:** Graceful cancellation with zero error toast; retry succeeds without stuck loading spinners.
