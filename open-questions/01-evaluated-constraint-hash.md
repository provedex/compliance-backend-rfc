# Open question 1 - Canonical field name for evaluated policy state

Original framing from v0.1 scaffold:

> Canonical field name for evaluated policy state (`evaluated_constraint_hash`?)

## Why this matters

If multiple backends record that a policy was evaluated against an action, the field name matters for cross-backend verification. Two implementations both encoding "this policy fired" under different field names cannot be cross-checked by a third-party verifier.

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Provedex v0.1 does not yet specify a policy-evaluation field. The current event-schema-v1 has seven variants covering agent run lifecycle, user input, model invocation, model response, tool call, and tool result. Policy evaluation is treated as out of scope at the receipt layer (SidClaw covers this layer upstream). If the protocol adds a policy-evaluation field, `evaluated_constraint_hash` is a reasonable name, though `policy_evaluation_hash` reads more clearly to a non-implementer. The actual canonical bytes hashed must be specified separately - field name alone does not resolve interoperability.
