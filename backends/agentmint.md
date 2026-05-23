### aniketh-maddipati - AgentMint

**Primitive:** In-process runtime enforcement with pre-execution scope checking and deterministic content scanning.

**Mechanism:** Human-signed plans (Ed25519), scope pattern matching with wildcard hierarchies, checkpoints for re-approval on sensitive actions. Shield module scans inputs across 23 pattern categories. Ed25519 + SHA-256 hash chaining on receipts. Format mapped to AIUC-1, verifiable with OpenSSL.

**Scope:** Pre-call enforcement and content scanning. Not a signing proposal, not identity, not observability.

**Known Limitations:** Regex-based scanning; no semantic detection. In-process; compromised process bypasses enforcement. No hosted infrastructure.

SDK: see GitHub user `aniketh-maddipati`.

This entry is reproduced from the v0.1 scaffold authored by `@aniketh-maddipati` on 2026-04-18 in [LangChain issue #35691](https://github.com/langchain-ai/langchain/issues/35691#issuecomment-4274478434). If the AgentMint maintainer wants to update this entry, PR a replacement.
