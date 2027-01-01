# RDK (Riddick), PCT and HSK — Correspondence and Recovery

**Status:** Protocol specification drafted; automatic capture is not yet implemented.

## Keep the two responsibilities distinct

### RDK — Riddick

RDK is the conversation-wide correspondence protocol. It defines how an enrolled conversation should be captured and verified as paired user and assistant messages. **RDK** is also a manual recovery trigger when the protocol needs to be invoked or recovered; it is not the normal activation method. The intended state is that every enrolled chat recognises the protocol at the beginning without requiring the user to type the trigger.

RDK's required capture behaviour is:
1. **Recognition:** An enrolled conversation recognises RDK at its start.
2. **First-reply acknowledgement:** The first assistant reply ends with a concise acknowledgement that RDK is recognised and that the conversation is subject to the logging protocol.
3. **Resolve before logging:** The assistant first resolves the user's current request and prepares its complete response.
4. **Capture both sides:** Before the response run is considered complete, preserve the user's exact message and the assistant's complete response as one paired record.
5. **Verify:** Confirm that both message bodies were persisted and that the record is associated with the correct conversation and sequence.
6. **Recovery:** If a run is interrupted, preserve any captured user message and any available partial assistant output as an explicitly incomplete record. Never label an incomplete record complete.
7. **Final acknowledgement:** After successful persistence and verification, the only user-facing follow-up is a concise confirmation that both sides were logged. If logging fails, report the failure honestly; never claim success.
8. **Idempotency:** Retries must not create duplicate records.
9. **Chronology:** Preserve original message order and timestamps when available. Do not invent timestamps.
10. **Scope:** Only conversations deliberately connected to or enrolled in an RDK-capable interface can be guaranteed to pass through an external RDK controller.

### PCT = HSK — one upgraded manual Chronicle workflow

**PCT and HSK are exactly the same trigger and workflow.** PCT was the original trigger. The user coined **Handshake (HSK)** as an addition/upgraded name for that same process; it did not create a second workflow. Either trigger invokes the same Chronicle inspection, catch-up, append and verification procedure. Preserve the exact trigger the user used when acknowledging or describing the run, but never treat them as different processes.

The upgrade includes explicit authorship attribution on every log: **GPT**, **Gemini**, or **GPT + Gemini** only when genuinely co-authored. HSK/Handshake does not itself imply joint authorship.

When **PCT or HSK** is invoked, the assistant should:
1. Inspect the current conversation and applicable Chronicle protocol, README and weekly archive.
2. Identify exchanges or important work updates missing from the archive.
3. Append the missing material to the correct ISO-week document, preserving chronology and avoiding duplicates.
4. Attribute every new log entry to the actual authoring AI/agent: **GPT**, **Gemini**, or **GPT + Gemini** only when genuinely co-authored.
5. Respect repository privacy and avoid publishing sensitive transcript content to a public repository; use a safe work-summary record or stop and report the privacy limitation where necessary.
6. Re-read the changed document and verify the GitHub update before claiming completion.
7. Report accurately what was added, already present, or blocked.

Do not reinterpret PCT as a typo for PTC. Do not invent additional active agents: the currently used AI agents are GPT and Gemini.

## How RDK, PCT and HSK work together

- **RDK** names the broader correspondence protocol and its paired-message capture/verification requirements.
- **PCT = HSK**: either name invokes the one upgraded manual Chronicle archive audit and catch-up workflow, including accurate AI/agent authorship attribution.
- When the user invokes **RDK + PCT** or **RDK + HSK**, perform the RDK recovery/correspondence checks and that same Chronicle catch-up workflow. Preserve the trigger name used.
- Neither trigger makes automatic capture operational in an ordinary ChatGPT chat. Be truthful about what was actually persisted and verified.

## Critical platform boundary

A normal ChatGPT conversation does not expose a supported hook that lets an external service intercept every user message and hold the assistant's generated response until a remote log write has succeeded. ChatGPT memory and custom instructions can help a chat recognise RDK, but they do not provide this delivery gate or guarantee automatic logging.

Therefore, an external RDK web application can enforce the sequence only for conversations generated through that application (or another explicitly integrated client). It cannot guarantee control of unrelated chats opened directly in the ChatGPT app or website.

A direct OpenAI API integration is a possible way to build an RDK-controlled chat interface, but API usage is billed separately from a ChatGPT subscription. A free-tier hosting arrangement does not make model inference free.

## Proposed implementation boundary

- **Chronicle repository:** durable, human-readable archive and protocol source.
- **RDK controller:** receives the user's message, creates a pending record, obtains the model's completed response, persists both, verifies the record, then releases the response.
- **Persistent store:** authoritative pending/completed state, sequence numbers, idempotency keys, and recovery metadata.
- **Chat interface:** the only interface for which the controller can enforce the full protocol.
- **Reconciliation:** detects pending/incomplete records and retries safe writes without duplicating completed entries.

## Current environment inspection (2026-12-16)

- Chronicle repository: `tkprodesign/gpt-chronicle`.
- Repository visibility at inspection: **public**. Do not put private or sensitive conversation transcripts in it until the owner changes visibility or chooses another private destination.
- Primary connected Cloudflare account was inspected read-only. It currently has four existing Workers associated with the user's other work, one KV namespace named `CYW_BRAND_ASSETS`, and no D1 databases.
- Existing Workers and the CYW KV namespace are unrelated production resources and must not be repurposed for RDK.
- No RDK Worker, database, or chat controller has been deployed.
- No OpenAI API credential was supplied or configured. API inference should not be assumed free.

## Acceptance tests before claiming RDK is operational

- A new enrolled conversation recognises RDK without a manual trigger.
- The user message is durably recorded before model generation begins.
- The assistant response is not released until its complete text and paired user message are persisted and verified.
- A failed persistence operation blocks delivery or clearly marks the response as unlogged; it never produces a false success acknowledgement.
- An interrupted run is recoverable and visibly incomplete.
- Repeated retries do not duplicate records.
- Conversations from two separate sessions remain correctly separated and ordered.
- A normal ChatGPT chat outside the RDK interface is explicitly treated as **not covered**.

**Do not describe RDK as guaranteed or fully deployed until these acceptance tests pass in the actual production path.**


## DC Remote Tray Controller inspection (2026-12-22)

The user requested a full read-only inspection of the custom Git Bash Tray Controller on Oz before any fixes. The source, project configuration, launcher, packaged runtime files, live process command lines and persistent log were inspected. No files, registry values, processes or sessions were changed.

Key findings:
- The current VBS launches the tray app hidden; the tray app itself starts DC Remote only after a manual Start action. It does not implement the requested automatic launch flow.
- Existing DC Remote session adoption and global duplicate prevention are absent. The mintty window detector only locates Git Bash windows; it does not identify the DC Remote command or own its process tree.
- The menu has Start, Stop, a Hide/Restore toggle, Open log folder and Exit. Restart and dedicated Maximize actions are missing.
- The worker starts hidden `bash.exe`, while the Hide/Restore feature targets `mintty.exe` windows, so it may act on a separate interactive Git Bash window.
- The controller Exit path does not log a manual-exit event before shutdown. Both logging helpers silently ignore write failures. Crash/orphan recovery and parent-death handling are absent.
- Historical log entries record Start reaching a connected/ready state and Hide, Restore and Stop actions. No manual controller-exit event was found. The live process query found an independent Bash/npx DC Remote command chain and no running tray-controller executable.
- The tray icon is defined in source but could not be freshly exercised because no controller instance was running. No interactive UI acceptance test was performed.

**Audit record:** [DC Remote Tray Controller — Source and Runtime Audit](projects/DC-REMOTE-TRAY-CONTROLLER-AUDIT.md).

Treat the current controller as materially incomplete relative to the requested design. Preserve the existing build and source before any redesign. Do not claim adoption, duplicate protection, Restart, Maximize, write-before-exit logging or orphan recovery until implemented and tested.
