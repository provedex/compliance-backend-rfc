# Compliance Backend RFC

An open community RFC for a pluggable cryptographic compliance signing backend that AI agent frameworks can call to produce tamper-evident audit logs.

This repo continues the v0.1 collaborative draft started by `@aniketh-maddipati` in [LangChain issue #35691](https://github.com/langchain-ai/langchain/issues/35691), which converged on a thin `ComplianceBackend` Protocol with two methods (`record_action()` and `verify_chain()`) behind which any signing implementation can plug. That issue is now locked, stranding the v0.1 scaffold inside a venue where contributors cannot edit. This repo hosts the continuation.

## Why this exists

EU AI Act Article 12 enforcement begins 2 August 2026. Colorado AI Act enforcement begins 1 February 2026. Sector rules (HIPAA, FINRA 17a-4, SEC 17a-4, FDA AI/ML guidance) already require audit trails for AI-driven decisions in regulated industries.

Multiple independent implementations have converged on cryptographic hash chains and digital signatures as the right primitive for tamper-evidence. Without a shared protocol and canonical encoding, signed receipts from one implementation cannot be verified by another's tooling. Auditors are forced to learn a verification path per vendor. Customers are locked into whichever backend their framework callback was wired to first.

This RFC proposes a minimal protocol surface that multiple implementations can adopt independently, with cross-backend verifiability as a design principle.

## Status

Draft v0.1. Open for contribution.

## How to participate

1. Read [`rfcs/0001-compliance-backend-rfc-v0.1.md`](rfcs/0001-compliance-backend-rfc-v0.1.md). It carries forward the original v0.1 text from issue #35691 with attribution.
2. If your project ships a compliance signing backend, PR a replacement for the corresponding stub in `backends/`. Stubs exist for the eight implementations identified in the original thread.
3. Each backend entry is at most 150 words across four fields: Primitive, Mechanism, Scope, Known Limitations. Tight by design.
4. The seven open questions from the v0.1 scaffold each have a discussion file in `open-questions/`. Post your position there.

## Sponsor

This repo is hosted by Provedex ([github.com/provedex/provedex](https://github.com/provedex/provedex)), one implementation of the protocol. Provedex sponsors the venue and provides the initial scaffold. The RFC's goal is interoperability across implementations, not endorsement of any single one. Hosting can transfer to a neutral organization (LF AI, OpenSSF) once enough backends contribute.

## License

Apache-2.0. The spec is permissively licensed so any implementation can adopt it without legal friction. See [`LICENSE`](LICENSE).

## Original draft attribution

The v0.1 scaffold is attributed to `@aniketh-maddipati`, AgentMint. The original comment is preserved verbatim in `rfcs/0001-compliance-backend-rfc-v0.1.md` with author credit and a link back to the source.

## Contact

Repo maintainer: Aditya Suresh, `adi@provedex.io`. Maintainer role is limited to reviewing PRs for adherence to the v0.1 entry format and the RFC structure. Content of backend descriptions is yours to define.
