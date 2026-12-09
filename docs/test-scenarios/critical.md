# Critical Scenarios

> High-severity invariants where a bug causes data loss, privacy leaks, billing errors, or store rejection.

## CR-01: Offline Persistence & Upgrade Migration
- **Preconditions:** Seed prior schema version with realistic user items, favorites, and settings.
- **Steps:** Upgrade to new build offline -> open all views -> verify every record & preference.
- **Expected:** Additive migration preserves 100% of user data; zero crashes on legacy rows.

## CR-02: Delete Data & Delete Account (Store Policy Compliance)
- **Preconditions:** Signed-in account with cloud-synced and local items.
- **Steps:** Delete a single item -> verify removal everywhere -> trigger **Delete Account** -> confirm re-authentication (if required).
- **Expected:** Cloud user record & subcollections permanently deleted from server; user receives honest confirmation; failure while offline does **not** falsely claim deletion succeeded.

## CR-03: Privacy-Safe Diagnostics & Permissions
- **Preconditions:** Telemetry / logging active; sensitive user input present.
- **Steps:** Trigger tracked events and a controlled non-fatal error -> inspect logs/analytics payloads.
- **Expected:** Zero raw URLs, personal emails, search queries, tokens, or PII appear in logs or analytics events.

## CR-04: Sync Conflict Resolution & Tombstones
- **Preconditions:** Same account active on Device A and Device B.
- **Steps:** Edit item on Device A and delete another item on Device B while offline -> reconnect both -> sync.
- **Expected:** Latest timestamp wins deterministically; deleted items stay deleted (no zombie resurrection).
