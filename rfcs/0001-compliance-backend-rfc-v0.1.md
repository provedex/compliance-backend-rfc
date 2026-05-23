# RFC 0001 - Compliance Backend Protocol v0.1

Status: Draft

## Provenance

This document is a faithful reproduction of the v0.1 collaborative scaffold authored by `@aniketh-maddipati` (AgentMint) on 2026-04-18 in [LangChain issue #35691](https://github.com/langchain-ai/langchain/issues/35691#issuecomment-4274478434), now locked. The scaffold was structured for collaborative completion by multiple backend implementers but the issue lock prevented further edits. This repo continues the work.

The text below preserves the original wording except for cosmetic adjustments (markdown rendering, attribution headers). Edits beyond contributor entries and open-question discussion will move the RFC to v0.2 with a new file and a changelog.

---

# RFC #35691 v0.1 - Collaborative Draft

Scaffold for the weekend. Each contributor fills in their own entry using the template below. Edit this comment directly or reply and I'll fold it in.

## Thesis (push back in-line if mischaracterized)

LangChain adopts a thin `ComplianceBackend` Protocol in `langchain-core` with an extensible Receipt schema. Three load-bearing choices:

- **Protocol is minimal.** `record_action()` and `verify_chain()`. Signing algorithm, canonicalization, and state semantics are backend concerns.
- **Cross-backend verifiability is a design principle.** A receipt carries enough for a third party to verify without the originating SDK.
- **Compliance and observability compose, don't merge.** Pre-call observability to tool call to post-call compliance. Signed refusal receipts when an upstream handler blocks, with `policy_source` identifying the upstream.

## Contributor Primitives

Fill in the four fields. Word limits keep the doc readable.

```
### [handle] - [SDK]
**Primitive:** [<= 25 words]
**Mechanism:** [<= 60 words - algorithms, field names, integration points]
**Scope:** [<= 25 words - what layer this occupies]
**Known Limitations:** [<= 40 words - honest boundaries]
```

Total per entry: <= 150 words. No code blocks, no links beyond your SDK repo.

---

### aeoess - APS

*[fill in - see `backends/aps.md`]*

### aniketh-maddipati - AgentMint

**Primitive:** In-process runtime enforcement with pre-execution scope checking and deterministic content scanning.

**Mechanism:** Human-signed plans (Ed25519), scope pattern matching with wildcard hierarchies, checkpoints for re-approval on sensitive actions. Shield module scans inputs across 23 pattern categories. Ed25519 + SHA-256 hash chaining on receipts. Format mapped to AIUC-1, verifiable with OpenSSL.

**Scope:** Pre-call enforcement and content scanning. Not a signing proposal, not identity, not observability.

**Known Limitations:** Regex-based scanning; no semantic detection. In-process; compromised process bypasses enforcement. No hosted infrastructure.

### arian-gogani - Nobulex

*[fill in - see `backends/nobulex.md`]*

### jagmarques - asqav

*[fill in - see `backends/asqav.md`]*

### mbarakats - Aira

*[fill in - see `backends/aira.md`]*

### provedex-team - Provedex

**Primitive:** Out-of-process cryptographic notary that signs every agent event with Ed25519 and chains them with SHA-256 at emission.

**Mechanism:** Sidecar HTTP daemon (`provedex-agent`) on localhost. `POST /v1/sign` accepts an `AgentEvent` (one of seven variants per event-schema-v1), encodes it canonically (canonical-JSON spec with byte-level test vectors), signs with Ed25519, appends to NDJSON ledger with `parent_hash` + `self_hash`. Verifier (`provedex-cli verify` or any spec-conformant tool) validates the chain offline using the public key only. ML-DSA-65 hybrid mode planned for v0.3.

**Scope:** Cryptographic receipt and verification layer. Not pre-call enforcement, not policy, not identity, not observability.

**Known Limitations:** Single-operator signing key; multi-party signing not yet specified. Time anchor is operator clock; RFC 3161 TSA integration not yet shipped. Localhost-only signing daemon; distributed signing not supported.

### vdineshk - Dominion Observatory

*[fill in - see `backends/dominion-observatory.md`]*

### VladUZH - SidClaw

*[fill in - see `backends/sidclaw.md`]*

### willamhou - Signet

*[fill in - see `backends/signet.md`]*

## Open Questions

1. Canonical field name for evaluated policy state (`evaluated_constraint_hash`?)
2. JCS + SHA-256 as MUST for canonicalization?
3. `delegation_chain_root` - MUST or SHOULD?
4. Is `exp` permitted on receipts about past events?
5. `langchain-core` thin Protocol vs separate `langchain-compliance` package?
6. State-transition receipts - required or optional extension?
7. Home and maintainership of a shared canonicalization library.

Group decides the path from here.

Each open question has a dedicated discussion file in `open-questions/`. Backends should post their position there.

---

End of v0.1 scaffold.
