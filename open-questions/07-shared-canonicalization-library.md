# Open question 7 - Home and maintainership of a shared canonicalization library

Original framing from v0.1 scaffold:

> Home and maintainership of a shared canonicalization library.

## Why this matters

If the RFC pins a canonicalization (RFC 8785 or a community alternative), there needs to be a reference library that backends can vendor or depend on. Hosted where? Maintained by whom? If hosted in any single backend's repo, that backend becomes a de facto gatekeeper. If hosted under a neutral organization, who has commit rights?

## Positions

*PR your position here, one paragraph per backend.*

### provedex-team - Provedex

Recommendation: host the reference canonicalization library in this RFC repo (or a sibling repo under whatever org this RFC repo eventually transfers to). Maintainership is shared across the backends who commit to depending on it. Initial reference implementation can be authored by any backend - Provedex would offer its existing canonical-JSON implementation as one candidate, but expects the group to pick whichever fits the protocol's chosen canonicalization (which may not be Provedex's exact spec; see open question 2). Hosting in any single backend's repo creates the same vendor-lock-in the offline-verifiability principle is supposed to prevent. Hosting here keeps the dependency direction clean: backends depend on the RFC's reference library, not on each other.
