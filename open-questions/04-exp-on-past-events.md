# Open question 4 - Is `exp` permitted on receipts about past events?

Original framing from v0.1 scaffold:

> Is `exp` permitted on receipts about past events?

## Why this matters

`exp` is the JWT convention for an expiration claim. On a receipt about a past event, `exp` could mean "after this time, this receipt should no longer be trusted." That conflicts with the purpose of a tamper-evident audit log, which is to remain verifiable for the full regulatory retention period (EU AI Act = 6 to 10 years, FINRA = 6 years, HIPAA = 6 years). A receipt that expires before the retention window is useless to an auditor.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Strong opinion: `exp` should not appear on receipts about past events. The whole value of a tamper-evident audit log is that it remains verifiable indefinitely against the public key. A signature does not expire; only the key may be rotated or revoked, and that is a separate concern handled by key transparency or revocation logs (out of scope for the receipt itself). If a backend wants a "trusted before" semantic, that belongs on the key, not on the receipt. Recommendation: explicitly forbid `exp` on receipts in the v0.2 spec. Allow `iat` (issued at) and `nbf` (not before) for the original signing time, but never expiration.
