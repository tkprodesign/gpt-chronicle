# 2027 — Week 01

**Period:** Monday, December 28, 2026 – Sunday, January 3, 2027  
**Timezone:** Africa/Lagos (WAT, UTC+1)

---

## Conversation: GPT Chronicle — AI authorship and HSK handshake trigger

**Date:** Friday, January 1, 2027  
**Topic:** Add explicit AI/agent attribution to Chronicle logs and define HSK as a second name for the PCT workflow.

**Authoring AI:** GPT

### User instructions and decisions

- Every new Chronicle log entry must identify which AI/agent authored it.
- The currently used AI agents are **GPT** and **Gemini**.
- **HSK** is short for **Handshake** and denotes a GPT–Gemini handshake.
- **PCT** and **HSK** are distinct trigger names that invoke the same Chronicle inspect, update and verification workflow.
- Preserve the trigger name the user actually uses; do not treat PCT as a typo or silently rename it.
- Use **GPT + Gemini** as the author only when both agents genuinely contributed to the log; otherwise identify the actual author.

### Documentation updated

- Updated `README.md` with the AI authorship requirement and revised trigger definitions.
- Updated `docs/RDK-PROTOCOL.md` to define PCT/HSK as equivalent manual triggers, explain the GPT–Gemini handshake, and require accurate author attribution.
- Existing RDK boundaries remain unchanged: automatic capture and response-delivery gating are not deployed.

### Verification and scope

The documentation changes were committed to the repository's `main` branch. No existing historical entries were retroactively attributed, because their authorship should not be guessed. This entry is explicitly attributed to GPT.



## HSK execution — Chronicle catch-up

**Date:** Friday, January 1, 2027  
**Trigger:** HSK  
**Authoring AI:** GPT

- Inspected the current `README.md`, `docs/RDK-PROTOCOL.md` and this ISO-week archive on `main`.
- Confirmed the documented HSK/PCT equivalence and GPT/Gemini authorship rules.
- No protocol correction was required during this invocation; the existing archive already contains the earlier HSK definition update.
- Recorded this invocation as a concise workflow audit, without copying the full conversation into the public repository.
- Automatic RDK capture remains undeployed; this was a manual Chronicle check and archive update.


## Gemini handoff created

**Date:** Friday, January 1, 2027  
**Authoring AI:** GPT

- Created `docs/GEMINI-HANDOFF.md` as an onboarding and collaboration brief for Gemini.
- Covered Chronicle triggers and authorship, user workflow preferences, CYW product decisions, CYW Mail/Greensphere context, Oz/Desktop Commander constraints, design direction, technical defaults and safe operating boundaries.
- Added a link to the handoff in `README.md`.
- Kept credentials, private account identifiers and confidential transcripts out of the handoff because the repository was previously documented as public; confirm current repository visibility before adding any sensitive material.
- Re-read the handoff and README from GitHub after committing. Gemini has not yet independently read or acknowledged the document.
