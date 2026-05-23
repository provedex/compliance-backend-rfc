# Contributing

This repo hosts an open community RFC. Contributions are welcome from any backend implementer, framework maintainer, auditor, regulator, or interested party.

## How to add your backend description

1. Find the stub file for your implementation in `backends/`. Stubs exist for the eight implementations named in the original v0.1 scaffold: APS, AgentMint, Nobulex, asqav, Aira, Dominion Observatory, SidClaw, Signet.
2. If your implementation is not stubbed, PR a new file at `backends/<your-backend>.md`.
3. Follow the entry format from the v0.1 scaffold (preserved in `rfcs/0001-compliance-backend-rfc-v0.1.md`):

   ```
   ### [handle] - [SDK]
   **Primitive:** [<= 25 words]
   **Mechanism:** [<= 60 words - algorithms, field names, integration points]
   **Scope:** [<= 25 words - what layer this occupies]
   **Known Limitations:** [<= 40 words - honest boundaries]
   ```

4. Total per entry is at most 150 words. No code blocks. No links beyond your SDK repo.

Maintainer review is limited to:

- Does the file follow the v0.1 entry format?
- Are the cited URLs reachable?
- Is your SDK reachable at the URL you cite?

Content of the backend description is yours to define.

## How to take a position on an open question

The seven open questions from the v0.1 scaffold each have a file in `open-questions/`. PR your position into the corresponding file. Keep each position to one paragraph. Cite specific tradeoffs.

## How to challenge an RFC design decision

Open an issue using the `spec-question` template, or PR a change to `rfcs/0001-compliance-backend-rfc-v0.1.md`. Document the alternative and the tradeoff. The RFC will move to v0.2 once enough material has changed to justify a version bump.

## How to add a new open question

PR a new file in `open-questions/`. Frame the question clearly. State the positions already represented in the thread (you may need to read the original locked issue for context). Invite responses.

## Style

- Plain ASCII
- No em dashes (use hyphen, colon, parentheses, or rephrase)
- No emoji
- No marketing adjectives (robust, comprehensive, powerful, elegant, leveraging, seamless, cutting-edge, next-gen, unleash, transform, revolutionize)
- Concrete over vague. Cite specific algorithms, field names, byte sizes, URLs.
- Neutral tone. This is not a venue for any single implementation to dominate. It is a shared spec discussion.

## Code of conduct

See `CODE_OF_CONDUCT.md`. Standard Contributor Covenant 2.1.

## Maintainer

Repo maintainer: Aditya Suresh (`adi@provedex.io`, GitHub `adi-suresh01`).

Hosting can transfer to a neutral organization (LF AI, OpenSSF) once enough backends contribute. The maintainer commitment is to preserve the RFC structure and the v0.1 scaffold attribution, not to define the content of any backend's description.
