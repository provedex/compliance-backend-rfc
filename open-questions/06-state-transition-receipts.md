# Open question 6 - State-transition receipts - required or optional extension?

Original framing from v0.1 scaffold:

> State-transition receipts - required or optional extension?

## Why this matters

A state-transition receipt records that an agent's internal state moved from A to B as a result of some input. Tool-call receipts and model-invocation receipts already cover most observable agent behavior, but state transitions (memory updates, plan refinements, intermediate decisions) live above tool calls. Required means every backend must emit them. Optional extension means backends may omit them but must document compliance with the extension if they do emit them.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Optional extension. State-transition receipts at high frequency would flood a ledger (an agent's internal reasoning step is much more granular than a tool call). Mandatory state transitions in the spec would push backends to either drop noisy events (losing fidelity) or bloat the ledger (losing operator inspectability). Recommendation: optional extension with a clear "if you emit them, emit them this way" sub-spec. Backends targeting deep behavioral replay (e.g. SteelSpine's drift detection) will opt in; backends targeting compliance receipts only (e.g. Provedex v0.1) will opt out.
