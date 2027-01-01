# GPT Chronicle

A chronological archive of ChatGPT conversations, organised by ISO year and week.

## Structure

```text
gpt-chronicle/
├── README.md
├── docs/
│   ├── RDK-PROTOCOL.md
│   ├── GEMINI-HANDOFF.md
│   └── projects/
│       └── NOVABYTE-BRAND-DISCOVERY.md
├── 2026/
│   ├── Week-51.md
│   └── Week-52.md
└── 2027/
    └── Week-01.md
```

## Logging convention

- Every new log entry must identify its authoring AI/agent as **GPT**, **Gemini**, or **GPT + Gemini** when genuinely co-authored. Do not infer or misattribute authorship.
- Use ISO weeks: Monday through Sunday.
- Store each week's conversations in `YEAR/Week-NN.md`.
- Record the conversation date and title, then preserve user and assistant messages in their original order.
- Keep entries chronological. Add a clear separator between conversations.
- Do not invent timestamps. Use a date when an exact time is unavailable.
- Avoid duplicate entries when adding later updates.
- Preserve wording faithfully; only add headings and formatting needed for readability.

## RDK, PCT and HSK

- **RDK (Riddick)** is the broader conversation-wide correspondence protocol. It defines paired user/assistant capture, verification, chronology, idempotency and recovery. RDK can also be invoked as a manual recovery trigger.
- **PCT = HSK (Handshake):** exactly the same upgraded manual Chronicle logging/recovery workflow. PCT was the original trigger; the user coined Handshake/HSK as an addition to that process, not as a separate workflow.
- Either trigger requests inspection of the current conversation and applicable protocol/archive, appending missing material to the correct ISO-week file without duplication, accurate GPT/Gemini authorship attribution, then re-reading and verifying the GitHub update.
- HSK/Handshake does not imply joint authorship. Identify each entry's actual author as **GPT**, **Gemini**, or **GPT + Gemini** only when genuinely co-authored. Do not silently rename PCT to PTC or treat it as a typo.
- When both GPT and Gemini materially collaborate on a log, identify the author as **GPT + Gemini**. Otherwise identify the actual author as **GPT** or **Gemini**.
- **RDK + PCT** or **RDK + HSK** means perform the RDK recovery/correspondence checks and the same Chronicle catch-up workflow. Do not merely acknowledge the keywords.

The detailed specification and platform limitations are documented in [docs/RDK-PROTOCOL.md](docs/RDK-PROTOCOL.md).

**Implementation status:** Protocol specification drafted; automatic capture and response-delivery gating are not deployed. A normal ChatGPT chat does not expose a supported hook for an external service to intercept every message and hold each response until logging succeeds. Only conversations routed through an explicitly integrated RDK interface can be covered by an external controller.

## Capture status and privacy

This repository is currently public. Change its visibility to **Private** before adding personal, confidential, or sensitive conversation content.

This repository is an archive destination, not an automatic ChatGPT history feed. Until a capture mechanism is implemented and tested, entries must be deliberately added; do not assume every chat is being logged automatically.

## Current archive

- [2027 — Week 01](2027/Week-01.md): December 28, 2026 – January 3, 2027.
- [2026 — Week 51](2026/Week-51.md): December 14–20, 2026.
- [2026 — Week 52](2026/Week-52.md): December 21–27, 2026.
- [NovaByte brand discovery](docs/projects/NOVABYTE-BRAND-DISCOVERY.md): company profile, supplied asset audit, current logo routes and open identity decisions.
