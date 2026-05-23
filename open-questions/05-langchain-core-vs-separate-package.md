# Open question 5 - `langchain-core` thin Protocol vs separate `langchain-compliance` package?

Original framing from v0.1 scaffold:

> `langchain-core` thin Protocol vs separate `langchain-compliance` package?

## Why this matters

Two paths for shipping the protocol into LangChain:

1. Land a minimal `ComplianceBackend` Protocol in `langchain-core` itself, with backends installed as separate dependencies. This makes compliance a first-class interface in LangChain.
2. Ship a separate `langchain-compliance` package that wraps the existing callback system. This avoids touching `langchain-core` and lets the protocol evolve independently.

Option 1 has higher leverage but requires LangChain maintainer buy-in and slower iteration. Option 2 is faster to ship but leaves compliance as a second-class concern.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Recommendation: separate `langchain-compliance` package first (faster, lower coordination cost), with a clear upgrade path to in-core Protocol once enough backends ship and at least one is in production at a regulated customer. The in-core path requires LangChain maintainers to commit to a stable interface, which is a large coordination ask before the protocol has stabilized via field experience. The compromise: `langchain-compliance` defines the Protocol with the explicit goal that it lands in `langchain-core` at v0.2 or v0.3 of this RFC. That gives backends time to ship adapters against the package without forcing the LangChain core team's hand on a moving target.
