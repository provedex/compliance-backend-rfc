### provedex-team - Provedex

**Primitive:** Out-of-process cryptographic notary that signs every agent event with Ed25519 and chains them with SHA-256 at emission.

**Mechanism:** Sidecar HTTP daemon (`provedex-agent`) on localhost. `POST /v1/sign` accepts an `AgentEvent` (one of seven variants per event-schema-v1), encodes it canonically (canonical-JSON spec with byte-level test vectors), signs with Ed25519, appends to NDJSON ledger with `parent_hash` + `self_hash`. Verifier (`provedex-cli verify` or any spec-conformant tool) validates the chain offline using the public key only. ML-DSA-65 hybrid mode planned for v0.3.

**Scope:** Cryptographic receipt and verification layer. Not pre-call enforcement, not policy, not identity, not observability.

**Known Limitations:** Single-operator signing key; multi-party signing not yet specified. Time anchor is operator clock; RFC 3161 TSA integration not yet shipped. Localhost-only signing daemon; distributed signing not supported.

SDK: https://github.com/provedex/provedex
