# Open Questions

The seven open questions from the v0.1 scaffold (LangChain issue #35691, AgentMint) each have a dedicated file here. Backends should PR their position into the corresponding file.

## Index

1. [Canonical field name for evaluated policy state](01-evaluated-constraint-hash.md)
2. [JCS + SHA-256 as MUST for canonicalization?](02-jcs-sha256-canonicalization.md)
3. [`delegation_chain_root` - MUST or SHOULD?](03-delegation-chain-root.md)
4. [Is `exp` permitted on receipts about past events?](04-exp-on-past-events.md)
5. [`langchain-core` thin Protocol vs separate `langchain-compliance` package?](05-langchain-core-vs-separate-package.md)
6. [State-transition receipts - required or optional extension?](06-state-transition-receipts.md)
7. [Home and maintainership of a shared canonicalization library](07-shared-canonicalization-library.md)

## How to post a position

PR your position into the relevant file. Keep each position to one paragraph (~80-150 words). Cite specific tradeoffs. No marketing language.

If you want to propose a new open question, PR a new file in this directory with the next number prefix.
