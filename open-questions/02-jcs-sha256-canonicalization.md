# Open question 2 - JCS + SHA-256 as MUST for canonicalization?

Original framing from v0.1 scaffold:

> JCS + SHA-256 as MUST for canonicalization?

## Why this matters

JCS is RFC 8785, JSON Canonicalization Scheme. SHA-256 is the hash. Two implementations both claiming "Ed25519 over canonical JSON" can still produce different signatures over the same logical object if the canonicalization differs in any byte (key order, whitespace, number precision, escape forms, Unicode normalization). Without a MUST on canonicalization, cross-backend verifiability is structurally impossible.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Strong support for MUST on canonicalization. SHA-256 is the right hash. On the encoding: Provedex publishes a canonical-JSON spec with byte-level test vectors that resolves the same ambiguities RFC 8785 targets (key order, number precision, escape forms, Unicode normalization). Provedex's encoder and RFC 8785 produce different bytes on some inputs (notably number precision and key sorting on duplicate-keys-after-normalization edge cases), so we are not blindly RFC-8785-conformant. ADR-0001 in the Provedex repo documents the decision. Recommendation: the RFC picks one canonicalization (RFC 8785 if the goal is interop with the existing JCS ecosystem, or a community-maintained alternative if RFC 8785 has edge cases the group rejects) and publishes test vectors as the conformance gate. A MUST without test vectors is unenforceable.
