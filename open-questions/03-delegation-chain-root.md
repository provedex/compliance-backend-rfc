# Open question 3 - `delegation_chain_root` - MUST or SHOULD?

Original framing from v0.1 scaffold:

> `delegation_chain_root` - MUST or SHOULD?

## Why this matters

A `delegation_chain_root` field would tie an action receipt to the chain of human authorization that authorized the agent to take that action. MUST means every conforming backend includes it on every receipt. SHOULD means backends may omit it for actions outside a delegation context.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Provedex v0.1 treats delegation as out of scope - the receipt records what the agent did, not the human authorization that preceded it. Adding `delegation_chain_root` as MUST conflicts with this scope. Recommendation: SHOULD, with a clear specification of what the field's value is (root hash of the delegation chain in the backend's chosen format) and a note that backends not implementing delegation tracking may set the field to a sentinel (empty string or null) explicitly rather than omitting it. SHOULD-with-sentinel preserves cross-backend schema compatibility without forcing backends that do not track delegation to fake the data.
