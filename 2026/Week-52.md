# 2026 — Week 52

**Period:** Monday, December 21 – Sunday, December 27, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)

---

## Conversation: NovaByte — brand discovery and logo direction

**Date:** Monday, December 21, 2026  
**Topic:** Recording company information, existing-asset audit and agreed logo exploration routes.

### User-provided company information

The company name was confirmed as **Novabyte Tech and Energy Nigeria Limited**.

The owner listed these services:
- Computer sales and repairs
- POS software solutions
- CCTV installation solutions
- Network and server solutions
- Solar and energy solutions
- ICT consultant/consultancy
- General contractor

The user explained that the objective is to understand the company and define its brand identity before creating a logo. The logo should be simple; it should not be rushed or generated solely from initial suggestions.

### Existing asset audit supplied by the user

The user supplied a written transcription of a Gemini audit covering a T-shirt mockup, business card and flyer. The audit identified inconsistent naming/descriptors, three different logo treatments, email formatting drift, crowded business-card imagery, repetitive/clipped T-shirt marks and a flyer block that mixes brand values with service categories.

The detailed audit and asset-specific observations are preserved in [the NovaByte brand discovery document](../docs/projects/NOVABYTE-BRAND-DISCOVERY.md). The original images were not attached here; this record is based on the user's transcript.

### Logo direction discussion

The user initially discussed a simple N monogram or wordmark. The client then clarified that a standalone N would not be acceptable and that a monogram, if used, must combine **N and B**. A subsequent accidental “NP” reference was corrected by the user: **NB is correct**, representing N for Nova and B for Byte.

The two routes now in scope are:
1. **NB monogram** — a simple, distinctive combined N/B mark.
2. **NovaByte wordmark** — clean, simple typography using the brand name.

The user expressed interest in blue, a near-black/charcoal rather than pure #000000, and possibly white. These are exploratory preferences, not an approved palette.

### Assistant guidance and agreed process

The agreed sequence is brand discovery, brand strategy/positioning, visual direction, logo concept development and then consistent application to the existing assets. The logo should represent the company as a whole, not depict every service.

The assistant recommended comparing both logo routes only after obtaining further owner input and defining the identity. No logo has been generated or approved.

### Current status

- Company name and service list recorded.
- Existing asset audit recorded from transcript.
- Logo exploration narrowed to NB monogram and NovaByte wordmark.
- Blue/charcoal/white remain exploratory.
- Awaiting further information from the owner.
- Brand positioning, audience, ambition, differentiators, personality, final palette and logo route remain undecided.

### User's latest instruction

The user requested that the NovaByte work be documented in the GPT Chronicle repository and that the ongoing NovaByte project record be updated. This Week 52 entry and the dedicated project document record the progress to date.

---

## Conversation: Clarifying RDK and PTC responsibilities; DC Tray Controller inspection scope

**Date:** Tuesday, December 22, 2026  
**Topic:** Correcting the distinction between the RDK correspondence protocol and the PTC manual Chronicle recovery trigger; preserving the requested DC tray-controller inspection scope.

### User's request and clarification

The user asked whether the assistant understood what RDK and PTC meant after repeatedly invoking the terms. The user then asked for the Chronicle document to be updated so the distinction would be clear.

### Corrected interpretation

- **RDK (Riddick):** The broader conversation-wide correspondence protocol. It defines paired user/assistant capture, verification, chronology, idempotency and recovery. RDK is also a manual recovery trigger.
- **PTC (PROTOCOL):** The manual Chronicle recovery/logging trigger. It directs the assistant to inspect the current conversation and weekly archive, identify missing exchanges, append them to the correct ISO-week archive without duplication, and verify the GitHub update.
- The Week 51 archive documents **PROTOCOL/PTC**, **ATTACK/ATK** and **PLAY/PLY** as interchangeable manual Chronicle triggers. **PTC** is the canonical spelling; **PCT** should be understood as a transposition when used in this context.
- **RDK PTC together** requests both the RDK recovery/correspondence checks and the PTC Chronicle catch-up workflow. Merely acknowledging the keywords is insufficient.

### Related DC Tray Controller requirements retained for the next RDK inspection

The user clarified that the custom Git Bash tray launcher should run the Desktop Commander remote launch command and then send Git Bash to the system tray. It must adopt an already-running Git Bash session that is running the DC launch command rather than creating an unnecessary duplicate. Tray controls must support Stop, Restart, Maximize, Minimize back to tray and Exit. All actions and state changes must be logged, including manual exit, with the exit event written before shutdown.

The user separately instructed that the next RDK run must begin with a full inspection of the existing DC Tray Controller: project files and source, executable and launcher, running processes, tray behaviour, existing-session adoption, every tray control and logging. Verify actual behaviour where possible, distinguish confirmed functionality from unverified behaviour, and report findings before making changes. This is an inspection-first instruction; it does not authorize premature modifications.

### Assistant correction

The assistant acknowledged that it had previously conflated RDK and PTC. The Chronicle documentation is being corrected to keep their responsibilities distinct.

### Archive handling

This public repository entry is a concise work summary, not a verbatim transcript. No credentials or private account data are included. The protocol and README updates must be re-read after writing, and the weekly entry must be checked for correct placement and duplication.

---

## Conversation: RDK inspection run — DC Tray Controller live audit attempt

**Date:** Tuesday, December 22, 2026  
**Topic:** User requested one complete RDK run to inspect the existing DC Git Bash Tray Controller, then update Chronicle with the findings.

### Scope requested

The requested inspection covers the complete project tree and source, launcher and executable, live process/session ownership, existing-session adoption and duplicate prevention, system-tray behaviour, Stop/Restart/Maximize/Minimize/Exit controls, logging (especially write-before-exit), error handling and recovery. The instruction is inspection-first: report evidence and gaps before changing the controller.

### Confirmed live findings on Oz

- The intended device **Oz** was online in the selected ALT DC account; Desktop Commander reported version **0.3.9** and Windows x64.
- Desktop Commander reported **no active managed terminal sessions** at the time of the check.
- A process inventory did show Git Bash-related processes (`git-bash.exe`, `mintty.exe`, multiple `bash.exe` processes) and several Node processes. Their actual command lines and parent-child relationships were not obtained, so it is **not confirmed** which, if any, is the controller-managed DC Remote session.
- The initial process inventory alone cannot establish whether the tray controller is running, whether its icon is present, or whether any tray action works.

### Blocker and unverified areas

The project-tree listing, launcher read, executable metadata lookup and a read-only PowerShell inventory were started but did not return. A subsequent remote tool operation reported that its PowerShell blocked-command check could not get a response within 15 seconds and therefore **nothing was run**. No controller files were changed.

Consequently, the following remain **not inspected / not verified** in this run:
- Complete project file tree, source code, configuration, dependencies and build scripts.
- Launcher contents and executable metadata/behaviour.
- Exact Git Bash/DC Remote process command lines, ownership and adoption logic.
- Whether the tray icon appears and whether Stop, Restart, Maximize, Minimize and Exit work.
- Logging paths, event coverage, error handling, manual-exit detection and write-before-shutdown ordering.
- Unexpected-termination recovery and orphan/duplicate handling.

### Outcome and next step

This was a **partial, blocked inspection**, not a completed audit. No code, configuration, process or session was modified or restarted. Do not describe the controller as working or broken based on this evidence. Resume with a lightweight read-only inspection when Oz's remote PowerShell/command execution is responsive; inspect the source and launcher before attempting any UI behaviour tests. Preserve the user's requirement to report findings before proposing or making fixes.

---

## Conversation: Full DC Remote Tray Controller inspection

**Date:** Tuesday, December 22, 2026  
**Topic:** Full read-only inspection of controller source, launcher, builds, process state, logs, controls and recovery behaviour.

### Inspection completed

The controller project on Oz was accessible through Desktop Commander's direct file tools. The complete source files (`Program.cs`, `RemoteWorker.cs`, `TrayApplicationContext.cs`), project file, README, VBS launcher, packaged runtime manifests and project tree were inspected. The VBS launches `app\\DCTrayController.exe` hidden. The source is a .NET 8 Windows Forms tray app.

### Principal findings

- The installed design differs from the requested workflow: the tray app starts DC Remote only after the user clicks Start; it does not automatically launch Git Bash/DC Remote from the VBS.
- **Existing-session adoption is absent.** Start checks only this controller instance's worker field. The mintty window detector is not DC Remote session detection and does not inspect process command lines.
- There is no global single-instance lock, so separate controller instances or an already-running independent DC Remote session are not protected against duplicate launch.
- The tray menu has Start, Stop, a Git Bash Hide/Restore toggle, Open log folder and Exit. It has no Restart item and no dedicated Maximize action. Hide/Restore is implemented with window hide/show calls, not a standard minimize-to-tray/maximize pair.
- The worker launches hidden `bash.exe` directly, while the window toggle searches for `mintty.exe`; therefore the toggle may target a separate interactive Git Bash window rather than the controller's own hidden worker.
- Exit refuses to close while its own worker is running, but the Exit path and disposal path do not log a controller-exit event before shutdown. Logging failures are silently swallowed.
- No crash recovery, orphan-worker reconciliation, parent-death handling or durable session ownership record exists. Windows Run-key registration relaunches the tray app at sign-in; it does not recover DC Remote.

### Runtime and log evidence

- The live process command-line query found a Bash launch chain invoking `npx @wonderwhy-er/desktop-commander@latest remote`, while no `DCTrayController.exe` process was present. The active DC Remote chain was not owned or adopted by the tray controller.
- Desktop Commander's managed terminal-session list returned no active managed sessions; this does not negate the independently observed Bash/npx DC Remote command line.
- The persistent log contained 621 lines and was about 7.56 MB, last modified December 16, 2026. Historical entries record Start reaching a DC Remote ready/connected state and Hide, Restore and Stop events. These are historical records, not fresh UI tests.
- A targeted search found no manual controller-exit event. The source confirms that no such event is written before Exit shutdown.
- The tray icon is created and made visible in source, but no live controller instance was running, so the icon and menu were not freshly exercised.

### Outcome and boundary

This was a **completed source/configuration/log audit with limited live-process evidence**, not a full interactive acceptance test. No source, executable, registry entry, process or session was changed or started/stopped. The controller is materially incomplete relative to the requested design. Full findings and the control-by-control matrix are in the [full DC Tray Controller audit](../docs/projects/DC-REMOTE-TRAY-CONTROLLER-AUDIT.md).

---

---

## Conversation: DC Tray Controller deployment verification and icon direction

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Deploying the corrected DC Remote tray controller on Oz, verifying fail-closed multi-session handling, and defining its application icon.

### Deployment and verification

The user authorized the necessary safe deployment work in one run, with the standing constraint that active Desktop Commander Remote connections must not be interrupted.

- A Release publish completed into the staging directory `app-next\\`.
- The previous live application was backed up to `app-backup-20261222-050933`.
- Only the old tray-controller process (PID **10564**) was stopped; the two active DC Remote roots were not stopped.
- The staged build was copied into the live `app\\` directory and launched as controller PID **6468**.
- The Windows startup Run entry was updated and read back, pointing to the live `app\\DCTrayController.exe`.
- The new controller's log recorded startup registration, controller start, and `MULTIPLE_SESSIONS_BLOCKED`.
- A fresh scan identified two distinct DC Remote roots: `mintty.exe` PID **6932** and `bash.exe` PID **5844**. Because two roots were present, the controller selected neither and disabled destructive session controls. This is the intended fail-closed behaviour.
- A separate verification process confirmed the live executable, startup entry and log evidence. The deployment was verified; the actual tray Stop/Restart actions and manual Exit menu action were deliberately not exercised against live DC connections.

### Icon request and design brief

The user requested a distinctive icon for the controller, to be used in the Windows system tray and wherever else the application needs an identity. Image generation was unavailable because of the current plan's image-generation usage limit. The assistant supplied a Gemini prompt for a square, symbol-only icon: deep matte black, crisp white geometric mark, one orange accent (`#FF6A00`), minimal industrial-tech styling, strong silhouette at 16×16 through 32×32 pixels, transparent outside the icon shape, and no text, shadows, gradients, glow, bevel, glass, 3D or clutter. The concept combines terminal/command-line language with a subtle remote-connection/control cue; no final icon has yet been generated or approved.

### Current status and safety boundary

- Corrected tray controller is deployed and running on **Oz** as PID **6468**.
- Startup registration is verified.
- Two DC Remote roots remain detected; the controller correctly blocks ambiguous session controls rather than choosing one.
- Previous build backup and staging output remain available.
- Actual Stop/Restart and manual Exit menu behaviour remain unverified in live operation; do not risk the active DC Remote connections merely to test them.
- The application icon remains a design task, not an implemented asset.

### RDK/PTC recovery note

This is a concise recovery summary, not a verbatim paired-message capture. The ordinary ChatGPT interface did not provide an external delivery gate or automatic paired-message persistence; this manual Chronicle update must not be represented as proof that automatic RDK capture is operational.



---

## Conversation: NorthfieldCrest — browser-session recovery and login setup

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recovering the NorthfieldCrest browser workflow after a session was created without persistent browser-profile generation.

### User request and session state

The user wanted a fresh browser session opened on the NorthfieldCrest **login** page and a link to open it. The earlier session was on the signup page. Its ID was `pbs_610884064651081964`; the session link was `https://app.skyvern.com/browser-session/pbs_610884064651081964`.

The browser provider reported that this session had been created with profile generation disabled and that the setting cannot be changed after creation. The account's saved-profile list was empty, so no reusable authenticated profile had been saved.

### Recovery finding

The connected Skyvern session-creation action exposed no profile-generation option. Creating another session through the same action without that option would repeat the known failure. No replacement session was created and no new login link was generated. The old signup link must not be presented as the requested new login session.

No verified NorthfieldCrest account credentials were available. Previously mentioned sample credentials were not verified and must not be represented as working login details. Do not invent credentials or expose passwords through browser automation arguments.

### Recommended next route and user preference

The assistant recommended switching to the user's TK Pro TinyFish account for a dedicated browser context/profile setup: open a setup session, let the user sign in manually, and save the profile before later automation. This was a recommendation only; no TinyFish session or saved profile was created in this exchange.

The established NorthfieldCrest workflow preference is to use a dedicated named browser context profile, have the user manually sign in and save it, then reuse that authenticated profile for future automation. For every new signup attempt, use a fresh unique username and email; never reuse either from an earlier attempt.

### Outcome and privacy

No new browser session, login link, account, or credentials were created or verified. This entry is a concise operational summary for the public Chronicle, not a verbatim transcript. It excludes credentials and private account data. No NorthfieldCrest website data or account settings were changed.

### RDK/PTC recovery note

The user invoked **Rdk ptc** to request the combined RDK recovery checks and PTC archive catch-up. The README, protocol and current Week 52 archive were reviewed. This entry records the missing exchange once; the repository remains public, so only a non-sensitive work summary is included. This manual archive update does not mean automatic RDK capture is deployed.

---

## Conversation: NorthfieldCrest — short-link recovery and authenticated QA profile

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recovering the NorthfieldCrest staging short link and completing reusable authenticated browser-profile setup.

### User and assistant exchange

The user clarified that the short link being sought was not the bank's root or login URL. The exact link was supplied by the user:

**https://nfs.22web.org/?i=1**

This is the NorthfieldCrest test/staging short link. Do not substitute the root-domain login URL when the user asks for this short link.

The user had configured Skyvern's Bitwarden integration using credentials entered directly in the provider interface, not in ChatGPT. A configuration check reported the Bitwarden integration as configured and valid. The saved vault item for NorthfieldCrest was located by title and URL; its secret fields were not exposed in the conversation.

A Skyvern login action using the saved Bitwarden item completed and navigated to the authenticated **Verify your Account** dashboard page. The page showed that account verification/KYC remained pending; no verification documents or personal details were submitted.

A reusable authenticated browser profile named **NorthfieldCrest QA Login** was subsequently created successfully. The browser session was closed after profile creation. Future QA sessions should reuse this saved profile where supported, rather than asking the user to disclose credentials in chat.

### Outcome and constraints

- User-confirmed short link: `https://nfs.22web.org/?i=1`.
- Bitwarden integration: provider check reported configured and valid.
- Login: automation reported completion; authenticated dashboard/verification page was observed.
- Reusable authenticated profile: created successfully.
- Account verification/KYC: still pending; do not imply it was completed.
- No passwords, API keys, client secrets, or other vault secrets are included in this public archive entry.
- Do not repeat or expose credentials in future chat messages. Keep secrets inside the user's password manager and provider's secure credential interface.

### RDK/PTC recovery note

The user invoked **RDK PTC** to request the combined correspondence/recovery checks and manual Chronicle catch-up. The current Week 52 archive and governing protocol were reviewed. This entry records the additional short-link and authenticated-profile progress without duplicating the earlier NorthfieldCrest session-recovery entry. The repository is public, so this is a concise operational summary rather than a verbatim transcript. This manual write does not establish that automatic RDK capture or response-delivery gating is deployed.
---

## Conversation: DC Tray Controller — new-PC launch test and proposed controller workflow

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Testing Desktop Commander Remote from a fresh Git Bash terminal and defining the next tray-controller design.

### New-PC DC launch test

The user stopped the prior terminal, closed it, opened a fresh Git Bash terminal and ran the exact command:

`npx.cmd --yes @wonderwhy-er/desktop-commander@latest remote`

The command launched successfully from Git Bash under the Windows account folder `C:\\Users\\Other Users` on device `Atajit-38Q0EU4`. The displayed output confirmed that the Desktop Commander package started and was connecting to the local Desktop Commander MCP. The captured output ended before the remote connection confirmation, so the transcript alone establishes a successful launch/startup attempt, not final remote-connected status.

### Wi-Fi recovery context

The Wi-Fi adapter and available networks were visible through `netsh wlan show interfaces` and `netsh wlan show networks mode=bssid`, while the Windows Wi-Fi tray failed to open. The user wanted command-line connection to an already-saved, available network. The suggested commands were `netsh wlan show profiles` followed by `netsh wlan connect name="NETWORK_NAME"`, with `netsh wlan show interfaces` to verify connection. A power outage then shut down the weak-battery PC; the user deferred the Wi-Fi task.

### Requested DC Tray Controller behaviour

The user proposed a Windows tray program with this startup and management behaviour:
- On launch, detect existing terminal windows/processes and determine whether the exact DC Remote launch command is already running in Git Bash, PowerShell or CMD.
- If a DC session exists, adopt and manage the existing session rather than launching a duplicate; if no DC session exists, launch specifically Git Bash and run the tested command.
- Confirm the DC run is active before sending the relevant terminal window to the system tray.
- Allow the user to restore the terminal to the taskbar or send it back to the tray on demand.
- Provide controls to stop/end a DC run, close its managed terminal, restart the run and exit the controller, while distinguishing controller exit from stopping DC.
- Provide a desktop shortcut/icon and reliable status/logging, including safe handling of sessions that predate the controller.

The assistant supplied a proposed algorithm and staged implementation/testing plan. No code, process, terminal session, registry entry or PC configuration was changed in this conversation. The user has not yet approved implementation; the next step is to inspect the current PC's environment and agree the detailed design before building.

### RDK/PTC recovery and archive handling

The user invoked **RDK PCT**. Per the governing protocol, PCT is interpreted as the documented **PTC** trigger: perform the broader RDK correspondence/recovery checks and the PTC manual archive catch-up. The README, RDK protocol and current Week 52 archive were reviewed. This concise entry captures the new-PC DC launch test, Wi-Fi recovery context and tray-controller requirements without reproducing private transcript details. The repository is public; no credentials or passwords are included. This manual update does not mean automatic paired-message capture or response-delivery gating is deployed.


---

## Conversation: Northcrest signup/KYC — end-to-end delivery phases

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming the complete sequence from database audit through production release.

### User request and response

The user requested a short list of all phases/stages from the start of the Northcrest signup/KYC project to completion. The assistant supplied this ten-phase sequence:

1. **Database Audit** — inspect the live database and confirm existing tables.
2. **Database Preparation** — finalize and create the additive KYC migration.
3. **Account Registration** — build signup, login credentials and email verification.
4. **Five-Stage KYC Form** — Personal, Employment, Address, Next of Kin and Documents.
5. **Autosave & Resume** — persist progress and allow users to continue later.
6. **Submission & Confirmation** — review details and submit the application.
7. **Admin Review** — provide the review queue and approval/rejection process.
8. **User Status & Corrections** — show application status and support requested corrections.
9. **Account Opening** — create the banking account only after approval.
10. **Testing & Deployment** — test security, validation, responsiveness and the complete journey before release.

### Constraints carried forward

- The existing signup system is to be set aside for the Northcrest KYC redesign, not deleted or overwritten.
- Keep Northcrest's UUID-based schema and VLG's separate signup/login system isolated.
- The actual live database inventory remains pending; no migration has been applied.
- No production changes or deployment are authorized by this phase list.

### Archive handling

The user invoked **PCT**, interpreted according to the Chronicle convention as **PTC (PROTOCOL)**. This entry records the current exchange once as a concise, non-sensitive summary. The repository is public; no credentials or private account data are included. This manual update does not establish automatic RDK capture or response-delivery gating.

---

## Conversation: CYW Mail — independent email hosting vision and grand roadmap

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Clarifying that CYW is intended to operate its own multi-tenant email hosting service for external website owners, with a future paid subscription model.

### User's clarified product vision

The user clarified that the objective is not merely to improve CYW's existing customer email interface or connect more third-party mail providers. The actual goal is to establish **CYW Mail**, an email hosting platform operated by CYW that other website owners can connect to and eventually pay to use.

The intended customer experience is for a website owner to connect a domain they own (for example, `theirbusiness.com`), create mailboxes such as `hello@theirbusiness.com`, send and receive email, and manage mailboxes through CYW. The platform must support multiple unrelated customers, domains and independently isolated mailboxes.

### Existing foundation versus target service

The Phase 0 audit found existing CYW mailbox UI, customer email records, outbound sending through Resend, and inbound integrations involving Zoho and Resend. These are useful foundations, but they do **not** constitute a complete CYW-owned independent-domain email hosting service.

Stalwart Mail Server was discussed as a candidate for the core mail-server role, not as a final technology decision. Supporting infrastructure, storage, DNS, security, deliverability, operations and costs still require evaluation during architecture design.

### Canonical grand roadmap

The user confirmed this 10-phase structure as the canonical CYW Mail project roadmap:

0. **Existing System Audit** — completed; understand current features, infrastructure, database, integrations and reusable components.
1. **Architecture & Technology Design** — design multi-tenant hosting, select server software, storage, security and supporting services.
2. **Core Email Server Setup** — deploy and configure the mail server, SMTP, IMAP, DNS, TLS and deliverability foundations.
3. **Multi-Tenant & Domain Management** — domain ownership verification, customer separation and mailbox provisioning.
4. **Mailbox & Webmail Development** — inbox, sent, drafts, attachments, contacts, search and mailbox management.
5. **CYW Platform Integration** — connect CYW accounts, website-owner dashboards, domain management, notifications and administration.
6. **Security, Reliability & Deliverability** — spam and abuse controls, tenant isolation, backups, monitoring, recovery and sender reputation.
7. **Testing & Pilot Launch** — validate sending, receiving, security, performance and recovery with CYW-owned domains and selected website owners.
8. **Billing & Subscription System** — plans, mailbox limits, storage quotas, usage tracking, payments and subscription management.
9. **Public Launch & Continuous Operations** — customer onboarding, monitoring, support and ongoing service improvement.

### Current status and boundaries

- Phase 0 is marked **completed**.
- Phase 1 is the next phase.
- The roadmap is a plan, not evidence that the server or supporting infrastructure has been deployed.
- No production infrastructure, DNS, database, code, server or Lovable changes were authorized or made as part of this roadmap discussion.
- Existing email functionality should be preserved where useful; the audit should be completed only far enough to inform safe architecture and migration decisions.
- Future subscription pricing and service guarantees must be based on validated operating costs, capacity, deliverability and support readiness.

### Archive handling

This is a concise, non-sensitive project summary for the public Chronicle repository, not a verbatim transcript. The user invoked **PCT**, interpreted according to the documented rule as the transposition of **PTC (PROTOCOL)**. The current Week 52 archive was inspected and contained no prior entry for this CYW Mail roadmap exchange; this entry is added once. No automatic RDK capture or response-delivery gate is implied.

---

## Conversation: TK PRO DESIGN CUSTOM TASKBAR — faithful parallel clone requirement

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Starting the custom taskbar project by cloning the existing Windows taskbar without replacing it.

### User's instruction

The user clarified that the first deliverable must be a genuine, independent clone of the current Windows taskbar—not a dock or a strip that merely displays temporarily open windows. The clone should behave as a complete taskbar, with the native taskbar's core functionality and interaction model, while the original Windows taskbar remains untouched and visible. The clone must run alongside the original for testing; **do not replace, disable or remove the original at this stage**.

### Project direction

- Project name: **TK PRO DESIGN CUSTOM TASKBAR**.
- Initial stage: inspect the actual Windows taskbar and desktop environment on **Oz**, then reproduce its taskbar behaviour in a separate companion application.
- The clone must cover real taskbar functions, including Start access, pinned applications, running-app/task switching behaviour, notification/system tray area, clock/date and relevant taskbar interactions. A visual imitation alone is insufficient.
- Keep the original Windows taskbar operational throughout development and side-by-side testing. Any eventual replacement decision is explicitly deferred until the clone is proven.
- The user specifically distinguished actual taskbar cloning from simply cementing or listing temporarily opened windows in a taskbar-like bar.

### Live environment check and limitations

- Desktop Commander device **Oz** was confirmed online under the ALT DC account; the agent configuration eventually returned Windows x64 and Desktop Commander **0.3.9**.
- A remote PowerShell inspection was attempted to identify the Windows build, display configuration, Explorer process and taskbar registry settings. The first command was malformed by command-string quoting and did not return the intended system information. A second read-only inspection remained slow and did not yield a usable result in this run.
- No taskbar source, executable, registry setting, Explorer process, Windows taskbar setting or startup configuration was changed. No clone was created or launched.

### Current status

**Requirements captured; environment audit and implementation remain pending.** Continue with a lightweight, read-only inspection of Oz and identify the Windows version, display metrics, native taskbar configuration and available development/runtime options. Then build and test the independent clone alongside the original. Do not treat a static mockup or open-window list as completion, and do not replace the native taskbar without a separate later decision.

### Archive handling

This is a concise, non-sensitive project record for the public Chronicle repository, not a verbatim transcript. No credentials or private account data are included. PTC was invoked as the manual Chronicle recovery trigger; this entry is appended once after checking the existing Week 52 archive.

---

## Conversation: Northcrestbank — Phase 2 database preparation and deployment checkpoint

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the additive KYC migration preparation and confirming the remaining safety gate before execution.

### Work completed

The user asked for the next step after the live database compatibility preflight. The assistant checked the latest staging deployment runs in `tkprodesign/ups-logistics`, branch `staging/northcrest-preview`:

- Run **26** (`51153694128`): explicit `applied_at` timestamp in the KYC migration — **success**.
- Run **27** (`51153703333`): updated Phase 2 database-preparation report — **success**.

The prepared MySQL-compatible migration creates seven additive KYC tables. The migration and rollback scripts are stored under the protected private migration directory; direct HTTP access to the scripts was previously confirmed blocked. The migration has not been executed.

### Current position

- Phase 1 database audit: complete.
- Phase 2 migration design, implementation and live compatibility preflight: complete and deployed to staging.
- Backup creation and restore verification: still outstanding.
- Live database migration: **not run**; no live tables or customer records were changed.

The live preflight confirmed MariaDB 11.8.10, PHP 8.4.29, the expected Northcrest database identity, and the existing InnoDB/utf8mb4 table structure. The server's default charset is latin1, but the migration explicitly sets utf8mb4 on each new table. The migration marker explicitly supplies its timestamp.

### Required next step and safety boundary

A verified database backup and a demonstrated restore path are still required before any DDL is executed. ByetHost's terms place backup responsibility on the account holder and do not promise free database restores. Do not run the migration or rollback script until backup/restore safety is established and the user explicitly authorizes migration execution.

### Archive handling

This is a concise, non-sensitive operational summary, not a verbatim transcript. It records the latest deployment status and remaining gate without credentials or private account data. Manual PTC logging does not imply automatic RDK capture or response-delivery gating is operational.


---

## Conversation: CYW Mail — correcting the initial operating model and returning to product intent

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Clarifying the initial free, controlled-scale email service and the future paid expansion model.

### User's clarification

The user restated the intended operating model: establish a **free email server initially** to house CYW's own operational email and its clients' email systems at a controlled scale. In the future, introduce paid plans for clients so the service can scale as demand and capacity requirements increase.

This is the product and commercial direction being discussed—not a decision that any particular server software, hosting provider, infrastructure architecture or deployment method has already been finalized. The assistant should listen to the user's direction rather than repeatedly introducing unsolicited implementation routes.

### Conversation correction

The assistant had drifted into local Windows tooling, Podman/Docker installation and remote-execution details, distracting from the product objective. The user explicitly asked to return to the drawing board and to listen without suggestions. The assistant acknowledged that instruction. The user then clarified that **PCT** is the Chronicle manual recovery trigger, not a casual acknowledgement.

### Current position

- Product intent: CYW-operated email hosting for CYW operations and client domains.
- Initial operating model: free infrastructure/service at a controlled scale.
- Future commercial model: paid client plans to support growth and scaling.
- No new implementation decision, deployment, production change or infrastructure purchase was made in this exchange.
- Continue listening to the user's requirements before proposing or selecting implementation details.

### Archive handling

This is a concise, non-sensitive project summary for the public Chronicle repository, not a verbatim transcript. No credentials or private account data are included. This manual PTC update does not mean automatic RDK capture or response-delivery gating is deployed.

---

## Conversation: CYW Mail — DNS authentication and deliverability discussion

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Discussing how customer-domain DNS records authenticate CYW Mail and improve inbox placement.

### User's question and current concept

The user asked how DNS can give hosted email domains authentication and reduce the likelihood of messages being classified as spam. The discussion remains exploratory; no implementation or architecture decision was finalized.

The user is considering running the initial mail service through the CYW Lovable project and using Neon rather than the project's existing Supabase database. They also raised the possibility that each customer domain could connect to its own Cloudflare account to simplify DNS management. These are proposals under discussion, not approved technical decisions.

### Authentication and DNS concepts explained

- **SPF:** identifies which sending systems are authorized to send for a domain.
- **DKIM:** lets receiving systems verify a cryptographic signature attached to outgoing messages.
- **DMARC:** tells receiving systems how to handle messages that fail authentication and provides reporting; alignment with the visible From domain matters.
- **MX:** directs incoming mail for a domain to its mail service.
- **A/AAAA:** maps the mail hostname to its server address.
- **PTR/reverse DNS:** is configured by the IP/network provider and should correspond to the mail hostname, with matching forward DNS.

Cloudflare is not mandatory: customers can publish the required records with their existing DNS provider. If later supported, a customer-authorized Cloudflare connection could automate record creation and verification; otherwise CYW can display the records for manual setup.

### Deliverability qualification

Correct DNS authentication is important but cannot guarantee inbox placement. Sending IP/domain reputation, TLS, gradual sending warm-up, abuse prevention, recipient consent, complaint rates and bounce handling also affect delivery. Gmail and Yahoo publish sender requirements that include authentication and valid DNS; bulk-sender requirements are stricter and include DMARC and alignment, with additional unsubscribe requirements for applicable mail.

### Current position

- DNS authentication concepts have been explained.
- Neon, Lovable hosting and per-customer Cloudflare connections remain exploratory ideas.
- No server software, database, hosting topology, DNS automation, or migration decision was approved or implemented.
- Continue the drawing-board discussion at the user's pace; do not treat this exchange as authorization to build or change the existing CYW email system.

### Archive handling

This is a concise, non-sensitive project summary for the public Chronicle repository, not a verbatim transcript. No credentials or private account data are included. Manual PTC logging does not establish automatic RDK capture or response-delivery gating.

---

## Conversation: CYW Mail — four-phase Greensphere pilot setup

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Narrowing the initial CYW Mail build to one Greensphere test domain and separating mail infrastructure from the Lovable dashboard.

### User's clarified scope

The user narrowed the immediate test to **one site only: `greensphere.com.ng`**. The objective at this stage is to establish a complete email server, not to launch multi-customer hosting or build the central management dashboard immediately.

The user wants the setup to be **remote and free**, with no physical server hardware and no paid VPS if a genuinely suitable free option exists. This is a requirement to investigate, not a confirmed hosting solution. A full mail server needs persistent services and working SMTP, IMAP, POP3 and TLS; free hosting availability and provider network restrictions remain unresolved.

### Lovable and infrastructure boundary

The user's original concept placed the server on the CYW Lovable project. The clarified arrangement is:

- **CYW Lovable project:** the future central CYW Mail dashboard.
- **Separate dedicated mail-server environment:** runs the actual mail services.
- **API connection:** the CYW dashboard communicates with the mail server through its API.

The actual mail server cannot run inside the normal Lovable-hosted application environment. Lovable remains the intended home of the management application; this does not mean the original dashboard concept has been abandoned.

### Four agreed working phases

1. **Dedicated Mail Server Setup** — establish and configure the actual mail server.
2. **CYW–Mail Server Connection** — connect the CYW project to the server through its API.
3. **Connection Testing** — verify that the integration communicates correctly before designing the management interface.
4. **Central CYW Mail Dashboard** — only after the connection is confirmed, plan and build customer management, mailbox management and administration.

The user explicitly wants the server and its connection established before planning/building the central dashboard. This four-phase sequence is the current working plan for the one-domain Greensphere pilot.

### Technical discussion and unresolved items

- Stalwart Mail Server was proposed as a possible integrated SMTP/IMAP/POP3 server, but **not finally selected**.
- Stalwart can use its own storage options; a separate Neon or Supabase database is not automatically required for the mail server. CYW's application database remains a separate concern.
- A remote VPS is not inherently free. The user is seeking a genuinely free remote hosting route capable of supporting a complete mail server.
- No hosting provider, server software, database, DNS configuration, deployment method or API contract has been finalized.
- No server, DNS, Lovable project or production email system was changed or deployed.
- The first milestone is a functioning dedicated mail server; Greensphere domain connection and end-to-end mail tests follow the server setup.

### Interaction correction

The assistant initially answered as though a physical self-hosted computer were intended, then corrected course after the user clarified the desired remote/free setup. The user asked for concise, direct responses and requested that the assistant demonstrate understanding of the current stage rather than over-expand the plan.

### Archive handling

This is a concise, non-sensitive project summary for the public Chronicle repository, not a verbatim transcript. No credentials or private account data are included. This manual PTC update does not mean automatic RDK capture or response-delivery gating is deployed.

---

## Conversation: Northcrestbank — backup task closed; next step is KYC migration review

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Closing the database backup work and returning to the prepared Phase 2 migration.

### User's update and decision

The user completed the phpMyAdmin SQL export and produced a third export after making two small export-setting adjustments. Export 3 was inspected as a ZIP archive and confirmed to open, contain the SQL dump, identify the expected database `b4_41126489_nfc`, and include definitions for all 12 existing tables. INSERT statements were present for two tables; the others may be empty.

The user explicitly stated that the database backup part was concluded and asked to move on. The backup task is therefore treated as closed for the current workflow. This record does not claim that a separate-database restore test was performed.

### Agreed next step

Return to **Phase 2 — KYC Database Migration**:

1. Review the final prepared migration SQL and its seven additive KYC tables.
2. Present the migration for the user's explicit approval.
3. Only after approval, execute it on Northcrest staging and verify the new tables and foreign-key relationships.

The seven planned tables are `kyc_applications`, `kyc_personal_details`, `kyc_employment_details`, `kyc_addresses`, `kyc_next_of_kin`, `kyc_documents` and `kyc_review_events`.

### Safety and status

- The migration remains prepared; it has **not** been executed.
- The existing 12 tables and customer records have not been changed by this exchange.
- No raw SQL backup was committed to the public code repository.
- The user invoked **PCT**, the manual Chronicle recovery trigger. This entry records the current update once as a concise, non-sensitive summary.
- This manual archive update does not imply automatic RDK capture or response-delivery gating is deployed.


---

## Conversation: CYW Mail — selecting Oracle Always Free + Stalwart for Greensphere pilot

**Date:** Tuesday, December 22, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Comparing real-world $0 mail-server deployments, resolving SMTP port restrictions, and selecting the initial hosting/software combination.

### Discussion and decisions

The user asked whether Oracle's default outbound SMTP port 25 restriction could be bypassed by using another port. The assistant explained that ports 465/587 can be used for authenticated client/application submission, but they do not replace port 25 for normal server-to-server SMTP delivery. A complete directly connected mail server still needs inbound port 25 and a working outbound delivery route; an external SMTP relay is a possible fallback for outbound traffic.

The user corrected the discussion when the assistant prematurely treated Oracle as already selected. The user wanted real-world use cases, deployment examples and user testimonies compared before choosing a provider.

### Real-world examples reviewed

The assistant presented community reports and deployment write-ups covering:
- Oracle Always Free with Stalwart, including a user's report of successful mail-flow testing.
- Oracle free-tier Stalwart clustering, with a user report of successful inbound/outbound testing after deployment.
- Oracle-hosted Stalwart with an external relay, as a way to retain self-hosted mailboxes while routing outbound delivery separately.
- Other paid VPS or home-lab examples were discussed for comparison, but they were not $0 remote-hosting matches.

Relevant sources reviewed:
- [Stalwart on Oracle free tier — deployment discussion](https://www.reddit.com/r/stalwartlabs/comments/1jem1ub/)
- [Free, high-availability Stalwart on Oracle — user guide and discussion](https://www.reddit.com/r/stalwartlabs/comments/1p4rpis/)
- [Oracle Always Free mail-server deployment write-up](https://www.ivanmelnyk.com/free-mail-server-on-oci-oracle-cloud-account/)
- [Oracle Always Free resource limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)

These are individual reports and provider documentation, not independent guarantees of deliverability, uptime or future free-tier availability.

### User's selection

After reviewing the $0 candidates, the user explicitly selected:

- **Hosting:** Oracle Cloud Always Free.
- **Mail-server software:** Stalwart Mail Server.
- **Pilot domain:** `greensphere.com.ng`.
- **Target cost:** $0, subject to staying within Always Free resource limits.
- **Required services:** SMTP, IMAP, POP3 and TLS, with mailbox storage and administration.

This is the selected architecture for the one-domain Greensphere pilot. It supersedes the earlier open question of which provider/software combination to investigate.

### Important qualification and next step

Oracle's official Always Free documentation confirms eligible compute, storage and networking resources, and states that outbound TCP port 25 is blocked by default for Free Tier tenancies unless an exemption is requested. A community deployment report indicates that at least one user succeeded with an Oracle free-tier Stalwart setup, but this does not guarantee the same port access or capacity for this tenancy.

The selection is **not** evidence that an Oracle account, VM, IP address, mail server or DNS configuration has been created. No infrastructure, account, firewall, DNS or production mail setting was changed.

Before installation, verify account eligibility and available Always Free capacity, reserved public IP, inbound TCP 25, outbound TCP 25 exemption, configurable reverse DNS/PTR, required listener ports, and persistent storage. If outbound port 25 cannot be enabled, evaluate an external SMTP relay without confusing that fallback with direct server-to-server delivery.

### Archive handling

The user invoked **PCT**, interpreted as the documented transposition of **PTC (PROTOCOL)**. The existing Week 52 archive was fetched and checked before appending this non-sensitive summary. No credentials or private account data are included. This manual archive update does not imply automatic RDK capture or response-delivery gating is deployed.


---

## Conversation: Oz — TK PRO DESIGN CUSTOM TASKBAR environment audit, Part 1

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the first read-only environment audit using Desktop Commander without relying on the unresponsive PowerShell route.

### Execution and method

- Oz was confirmed online through the ALT DC account; Desktop Commander version **0.3.9**.
- The first PowerShell-based inspection did not complete. Desktop Commander reported that its blocked-command check could not get a PowerShell response within 15 seconds; it confirmed that nothing from that command was run.
- A better method was used: Desktop Commander's direct configuration inspection plus a short read-only CMD query. No duplicate PowerShell command was launched, and no settings or files were changed.

### Verified Part 1 results

- Device name: **Oz**.
- Operating system: **Windows 10 Enterprise**.
- Windows version: **10.0.19045**.
- OS build: **19045.6456**.
- Architecture: **64-bit / x64**.
- Display resolution: **1366 × 768**.
- Display adapter reported by Windows: **Microsoft Basic Display Adapter**.
- Desktop Commander: **0.3.9**.
- Node.js available: **24.21.0**.
- Python available: **3.14.7**.

### Interpretation and limits

The Basic Display Adapter result is a finding to investigate during the hardware/graphics review; it does not by itself establish which physical GPU is installed or whether a vendor driver is available. CPU, physical RAM, disk, and display scaling were not measured in Part 1 and remain for later audit sections.

### Outcome
**Part 1 — Windows environment: complete.** All checks were read-only. The next planned task is Part 2 — hardware capacity, to be performed separately and with clear verified results.

### Archive handling

This is a concise, non-sensitive operational summary, not a verbatim transcript. No credentials or private account data are included. PTC/PCT was invoked as the manual Chronicle catch-up trigger; this entry is appended after checking the current Week 52 archive for duplication.

---

## Conversation: Oz — TK PRO DESIGN CUSTOM TASKBAR environment audit, Part 2

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the second read-only audit section: Oz hardware capacity for the independent TK PRO DESIGN CUSTOM TASKBAR.

### Execution

- Confirmed **Oz** online through the ALT DC account; Desktop Commander **0.3.9**.
- Checked that there were no active managed terminal sessions before running the inventory.
- Used short, read-only CMD/WMIC queries rather than PowerShell. Both queries completed successfully.
- No files, settings, drivers, applications, processes or taskbar configuration were changed.

### Verified hardware findings

- **CPU:** Intel Celeron N3060 @ 1.60 GHz; 2 cores / 2 logical processors.
- **RAM:** 4 GB Samsung memory module, part number M471B5273DH0-CK0, rated at 1600 MHz.
- **Available physical memory at the time of the check:** 853,316 KB (approximately 0.81 GiB); total visible memory reported as 4,039,024 KB.
- **Storage:** WDC WD3200BEVT-22ZCT0, 320,070,320,640 bytes (approximately 320 GB), fixed hard disk, IDE interface.
- **C: volume:** 320,071,782,400 bytes total; 99,593,056,256 bytes free (approximately 99.6 GB).
- **Display device:** Windows reports Microsoft Basic Display Adapter. Its PnP hardware ID is `PCI\\VEN_8086&DEV_22B1&SUBSYS_81F1103C&REV_35`, indicating an Intel graphics device; the vendor driver/model is not confirmed. WMIC reports adapter RAM as 0, which is not a reliable measurement of shared/integrated graphics memory.

### Engineering implications

Oz is a constrained target: a dual-core Celeron, 4 GB RAM and a mechanical HDD. The custom taskbar should be a lightweight native Windows application, with minimal background work, low memory use, restrained animation and no unnecessary browser runtime. The native Windows taskbar must remain operational during development and testing.

### Outcome and remaining work

**Part 2 — Hardware capacity: complete.** The CPU, RAM module, current available memory, HDD and C: free space were verified directly. The exact Intel graphics model and a working Intel display driver remain unverified. Proceed to **Part 3 — Existing Taskbar and Windows Explorer** only as a separate read-only audit.

### Archive handling

This is a concise, non-sensitive operational summary, not a verbatim transcript. No credentials or private account data are included. This PTC update records the Part 2 findings once; it does not imply automatic RDK capture or response-delivery gating is deployed.

---

## Conversation: Oz — TK PRO DESIGN CUSTOM TASKBAR environment audit, Part 3

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the read-only inspection of the existing Windows shell, Explorer and taskbar configuration.

### Verified findings

- The active Windows shell is **Explorer**; the Winlogon `Shell` value is `explorer.exe`.
- The live `explorer.exe` process was PID **9500**, using **138,128 KB** of memory at the time of the check.
- The Desktop Window Manager (`dwm.exe`) was also running.
- The current-user Explorer taskbar configuration key `StuckRects3` exists.
- The queried values `TaskbarGlomLevel` and `ShowTaskViewButton` were not found. The earlier `TaskbarAl` query also returned no value. These absent values are recorded as unconfirmed/default-managed settings, not interpreted as particular taskbar behaviours.

### Execution and safety

The follow-up command was approved by the user and ran once on Oz. It completed with exit code 1 because the two optional registry-value lookups returned “unable to find the specified registry key or value”; the Explorer process and Winlogon shell checks succeeded. The inspection was read-only. No settings, files, processes, taskbar configuration or active Desktop Commander sessions were changed.

### Outcome

**Part 3 — Existing Taskbar and Explorer: complete.** The native Explorer shell remains active, supporting development of the custom taskbar as a separate application alongside the Windows taskbar. Parts 1–3 of the five-part environment audit are now complete. Part 4 — Apps and development tools — remains pending the user's instruction.

### Archive handling

This is a concise, non-sensitive operational summary, not a verbatim transcript. No credentials or private account data are included. The manual PTC update does not imply automatic RDK capture or response-delivery gating is deployed.

---

## Conversation: Oz — TK PRO DESIGN CUSTOM TASKBAR environment audit, Part 4

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Read-only inventory of installed applications, development tools, project utilities and current resource use.

### Verified findings

- Development environment includes **Node.js 24.21.0**, **Python 3.14.7**, .NET SDK folders **6.0.400** and **8.0.423**, Git for Windows, Visual Studio Code and a Visual Studio installation directory. Exact Visual Studio workloads and Git version were not validated.
- Existing TK utilities include the **DC Remote Tray Controller**, TK Pro Design Launcher, TK Clipboard Companion, TK Gemini Dictation, TK Intelligent OSK, TK OSK Memory Engine and other project utilities.
- Other installed or present applications include Opera, BlueStacks 5, OneDrive, CorelDRAW, XnView MP, VLC, scrcpy, Vysor and Android-emulator-related entries. Presence in a folder or Start Menu is not proof that every application is currently usable.
- Antigravity IDE usability was not confirmed; its inspected directory contained only a debug log. LDPlayer-related Start Menu entries were present, but a working installation was not established.
- A live resource snapshot showed Opera's largest observed process at approximately **541 MB**, three Node.js processes using approximately **275 MB combined**, the TK DC Tray Controller at approximately **50 MB**, and Windows Defender at approximately **249 MB**. These are point-in-time observations, not fixed application requirements.

### Engineering implications

The existing .NET 8 environment supports a native Windows implementation without introducing a browser runtime. Given the 4 GB RAM limit and already-running applications, the taskbar should avoid heavyweight frameworks, unnecessary background processes and continuous polling.

### Outcome and safety

**Part 4 — Apps and development tools: complete.** The inspection was read-only. No applications were installed or removed, and no processes were stopped.

---

## Conversation: Oz — TK PRO DESIGN CUSTOM TASKBAR environment audit, Part 5

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the five-part read-only audit and assessing implementation readiness.

### Readiness assessment

- Oz runs Windows 10 Enterprise x64 and has .NET SDK **8.0.423** available, making a native Windows application a practical implementation route.
- The machine is constrained by its Intel Celeron N3060 dual-core CPU, 4 GB RAM and mechanical HDD. Lightweight architecture and incremental testing are important.
- The project directory review found existing TK utilities and tray-controller code, but no dedicated custom-taskbar project under the inspected Projects directory. This is a scoped directory finding, not proof that no related files exist anywhere on the device.
- The native Windows Explorer shell remains active. The custom taskbar is to be developed and tested as an independent application alongside it; replacing or disabling Explorer is not authorized.

### Recommended technical direction

The assistant recommended **C# + .NET 8 + WinForms with native Windows API integration** as a lightweight starting point. The proposed feature areas are the taskbar shell, Start access, pinned applications, live running-window detection and switching, system-tray integration, clock/date, settings and recovery handling. These are proposed architecture and scope, not implemented or tested functionality.

### Outcome and boundary

**Part 5 — Implementation readiness: complete. The five-part environment audit is complete.** The recommendation is to proceed with architecture definition and a minimal native prototype, then add features incrementally. No implementation files were created or modified, no software was installed, and no Windows settings or native taskbar configuration were changed during the audit.

### Archive handling

This is a concise, non-sensitive operational summary, not a verbatim transcript. It records the completed Part 4 and Part 5 findings once. Manual PTC catch-up does not establish automatic RDK capture or response-delivery gating.


---

## Conversation: CYW Mail — GratisVPS selected as the current free-hosting candidate

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Replacing the earlier Oracle-first direction with a strictly $0 hosting search and selecting GratisVPS as the current candidate.

### User's requirements and decision

The user reiterated that hosting must remain completely free: no monthly subscription, paid trial, or mandatory bank-card details. After comparing Oracle and other VPS options, the user selected **GratisVPS** as the current candidate for the Greensphere CYW Mail pilot.

This is a provider selection for further validation, not confirmation that GratisVPS is suitable for production or that an account/server has been created. The earlier Oracle Always Free + Stalwart selection is superseded as the current hosting direction. Stalwart remains the intended mail-server software; the pilot domain remains `greensphere.com.ng`.

### Capacity, expiry and portability discussion

- A 512 MB VPS may be inadequate for a 100-mailbox production service; mailbox count alone does not determine RAM needs. Storage depends on the per-mailbox quota and actual message volume.
- GratisVPS was discussed as advertising a free one-year VPS tier with 2 vCPU, 2 GB RAM and 40 GB NVMe, while its free tier has a shared IPv4 address and stated restrictions on bulk email. The post-year paid continuation price and exact expiry/deletion terms require verification against the provider's current official terms before registration.
- The user wants to be able to take a complete backup before the free period ends and migrate to another provider without clients noticing any mailbox-content loss.
- The intended portability requirement includes messages, attachments, folders, read/unread state and flags, accounts, quotas, domain/server configuration and required keys. Migration should combine verified Stalwart backups with mailbox synchronisation, DNS/MX cutover and a final delta sync.
- The user asked whether card details are mandatory. GratisVPS advertises registration without a card, but the exact signup and verification flow has not yet been tested.

### Critical validation before registration or production use

GratisVPS's shared-IP arrangement and mail/bulk-email restrictions may make it unsuitable for operating a real independent email-hosting service. Before creating an account or deploying anything, verify in the provider's current terms and support response:
1. Whether hosting a full mail server for third-party customer domains and mailboxes is explicitly permitted.
2. Whether inbound and outbound TCP port 25 are available.
3. Whether a dedicated public IPv4 address can be assigned.
4. Whether reverse DNS/PTR can be configured.
5. Whether the advertised one-year free plan is renewable, what happens at expiry, and whether data is deleted immediately.
6. Whether backups can be exported independently and stored elsewhere.

Do not treat a shared-IP VPS or a general prohibition on bulk email as approval for multi-customer mail hosting. If the provider does not explicitly permit the intended use and provide the necessary network controls, do not put client mailboxes there.

### Status and safety boundary

- Current candidate: GratisVPS; target cost: **$0**; card-free registration is preferred.
- Mail software: Stalwart; pilot domain: `greensphere.com.ng`.
- No GratisVPS account, VPS, Stalwart installation, DNS record, mailbox or production data has been created or changed.
- No final production-hosting approval has been established. Provider policy, SMTP reachability, IP/PTR capability, capacity and expiry/backup terms remain unverified.
- The user wants portability designed in from the beginning: provider infrastructure must be replaceable, while client mailbox data remains intact.
- This is a concise, non-sensitive project summary. No credentials or private account details are included. Manual PTC logging does not imply automatic RDK capture or response-delivery gating is deployed.


---

## Conversation: Claim Your Website (CYW) — full product, operational and technical audit

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** User requested a full audit of CYW to identify unnecessary complexity and simplify the product before making changes.

### Agreed product definition

The audit's recommended core positioning is:

**Claim Your Website helps businesses get professional websites without starting from scratch. Customers choose an existing website concept or request a custom build; CYW personalizes, develops, tests and launches the website.**

CYW should be presented primarily as a managed website-development service supported by a website catalogue and customer portal, not as a fully automated website builder or a general business-management SaaS product.

The simplified primary customer journey is:
1. Browse a website concept or request a custom build.
2. Choose a package and submit essential business details.
3. Agree on payment and complete checkout.
4. Work with CYW through customization and review.
5. Approve and launch the website.

### Main simplification findings

- The **Business Solutions** interactive sample covers invoicing, sales, expenses, stock and reporting, but it uses local browser state rather than live business records. It risks positioning CYW as an accounting/inventory platform. Recommendation: move it out of the primary sales journey and present it as an example of bespoke systems available through Custom Build.
- **Claim & Subscribe** and **Claim & Grow** are presented as monthly packages, but online subscription checkout is unavailable and the service scope is not sufficiently defined. Retain optional website care only after clarifying deliverables, boundaries and renewal terms.
- Pricing advertises 2, 5 or 10 business email addresses, while the user agreement says scope, duration and renewal costs must be confirmed separately. The inspected customer-mailbox implementation provisions CYW-domain addresses; the audit did not establish that it fulfils the advertised customer-domain email promise. Reconcile the offer before continuing to advertise those quantities.
- The profile-conversion route is an assisted intake/review service, not automatic document conversion. Uploaded files are stored for team review; the current analysis engine uses entered form details and does not extract document contents. Simplify the public explanation and avoid implying automated document parsing.
- Homepage and Sales page have overlapping content. Keep the Sales page as a focused campaign landing page and reduce duplication.
- The catalogue exposes many filters (category, industry, style, features, availability, price and sorting). Reduce the initial visible filter set.
- Remove the duplicate FAQ navigation item (it points to the FAQ section on How It Works); move Blog to secondary/footer navigation if it is not actively maintained.
- Keep the customer dashboard's Projects, Payments, Quote Requests, Mailbox, Account and Support areas. Keep CYW Mail as a separate service boundary rather than deleting its functionality.
- Keep the core admin operations, but reduce the prominence of infrequently used workspaces and hide disabled archive controls until hosted-login enforcement is complete.
- The main customer-facing proposition should focus on website selection, customization and launch. Custom development and profile-based intake remain secondary routes.

### Production data and operational findings

Read-only snapshot of the connected CYW production database:
- 4 registered auth accounts.
- 14 claims.
- 11 projects, all at 'claim_submitted'.
- 22 saved claim drafts.
- 4 custom quotation requests.
- 0 profile conversions.
- No recorded project domains, deployments, assets or revision requests.
- 11 payment records were pending and 11 invoices were overdue at the time of the audit.
- All 11 invoices had generated PDF paths and PDF-generation timestamps; the PDF jobs/retry records showed successful completion. Only one invoice email-delivery job was recorded as sent. Full email delivery was not verified.
- 10 Paystack payment attempts remained 'initiated' from November 19–20, 2026; one older attempt was marked abandoned. The launch campaign had 10 reservations and reported 90 places remaining, with no successful first payments in the queried records.
- The application checks old attempts against Paystack during a subsequent checkout, but the audit did not find a scheduled reconciliation process for all stale attempts.

These records may include test activity. Their status and ownership must be reconciled against Paystack and operational records before changing, releasing, cancelling or deleting anything. Do not assume they are genuine customer orders or test data based only on age/status.

### Public site and analytics findings

- The live sitemap contained 46 URLs; the catalogue listed 34 website concepts across nine categories.
- /home-demo-1 returned 404 despite appearing in analytics with five pageviews; correct the old link or add an appropriate redirect.
- The Sales page is separate from the homepage and can serve campaign traffic.
- Contact currently exposes email addresses but no visible phone/WhatsApp channel.
- Last-30-day analytics snapshot: 118 visitors, 159 pageviews, 72% bounce rate and 19-second average session duration. Traffic was recorded as direct; internal dashboard/admin activity may be included, so this is not a clean customer-acquisition/conversion baseline.
- Visitor split was 61 mobile and 57 desktop. Interactive cross-device acceptance testing was not completed.

### Technical and security findings

- 38 public database tables had Row Level Security enabled.
- All three inspected storage buckets were private.
- 15 active Edge Functions were listed.
- Inspected customer-data policies generally restricted records to their owner, with appropriate admin/production access where configured. This was a focused inspection, not a penetration test.
- Supabase leaked-password protection was disabled.
- Archive functionality was disabled pending hosted-login enforcement; no archived users were found.
- Supabase advisors reported 93 RLS initialization-plan warnings, seven unindexed foreign keys and two overlapping-policy warnings. Ten indexes were flagged as unused; do not remove them without query/workload review.
- The is_user_archived security-definer function accepts an arbitrary user ID and returns archive status; review its access boundary.
- One deployed Zoho test endpoint was admin-protected but not tracked in the repository; bring it under source control or retire it after testing.
- Developer invoice-preview functions were present in production and restricted by an approved developer-email allowlist.
- No automated GitHub Actions workflow/status checks were attached to the latest inspected commit; package scripts did not expose a test or type-check command.

### Recommended work order

1. Reconcile stale Paystack attempts, campaign reservations, pending payments and overdue invoices before altering any customer/financial records.
2. Correct business-email and monthly-care package promises.
3. Move Business Solutions out of the main sales journey.
4. Simplify homepage, navigation, catalogue filters and duplicated Sales content.
5. Simplify profile conversion messaging and the claim intake experience.
6. Hide or complete disabled archive functionality.
7. Address password security, RLS/index performance and automated test coverage.
8. Perform full interactive desktop/mobile QA before deployment.

### Outcome, decision boundary and status

The audit recommends **simplifying the existing product, not rebuilding CYW**. Retain the website catalogue, packages, claims, project tracking, Paystack, invoices and admin operations. Move secondary or unfinished concepts away from the main customer journey.

The audit was read-only. No code, database records, payment attempts, settings, customer accounts or deployments were changed. No removal or production implementation was authorized by the audit request. The next step is a page-by-page **Keep / Simplify / Merge / Remove** blueprint, followed by review before any production changes.

This is a concise, non-sensitive work summary, not a verbatim transcript. Do not treat the audit recommendations as approved implementation instructions.


---

## Conversation: CYW — refined operating direction and patch-only agreement

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Refining the CYW simplification recommendations into two connected workstreams and explicitly rejecting another redesign or rebuild.

### Agreed direction

The user accepted a grouped direction for the existing CYW product:

**A. Business model & customer experience**
1. Position Business Solutions from the Business tier through Corporate, with Custom Build for requirements beyond standard offerings. Removing Business Solutions from the main sales journey does **not** mean deleting the service.
2. Keep Custom Build as the specialised service for unique requirements.
3. Keep Claim & Own as the standard customer journey, guiding customers through Starter, Standard, Business and Corporate. Claim & Own is not a separate paid plan.
4. Clarify package pricing, deliverables and expectations.
5. Keep email and monthly maintenance optional, with clearly defined scope and costs.

**B. Platform experience & operational reliability**
6. Reduce clutter across the homepage, client, admin and developer areas while preserving useful functionality.
7. Patch confusing workflows, payment reconciliation and security weaknesses without disrupting working systems.

### Explicit implementation approach

The user rejected repeating product redesigns, architecture resets and planning exercises already completed. The instruction is to **patch the existing CYW**, not rebuild or restart it. Preserve the current architecture, working features, production data and established workflows. Inspect the specific issue, make the smallest effective change, test it, and proceed in small verified batches. Avoid scope creep and do not remove working functionality merely to simplify the interface.

### Guiding principle

**Sophisticated capabilities, straightforward experiences. Preserve what works, simplify what overwhelms, and patch what causes friction.** The seven-point direction is a working guide for targeted improvements, not blanket authorization to remove systems or make production changes.

### Status and boundary

This exchange records an agreed product/operational direction only. No CYW code, database records, customer accounts, payment records, settings or deployments were changed or authorized by this discussion. This is a concise, non-sensitive summary, not a verbatim transcript.


---

## Conversation: CYW — Group A implementation approach

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Explaining how the agreed Group A business-model and customer-experience improvements will be implemented in the existing CYW production project.

### Implementation sequence explained

The assistant proposed a controlled, patch-only sequence:
1. **Package foundation:** verify the actual Starter, Standard, Business and Corporate deliverables; position Business Solutions from Business through Corporate; define Custom Build as quotation-based for requirements beyond standard offerings; clarify optional email and monthly maintenance; correct misleading price displays.
2. **Customer-facing pages:** update the existing shared pricing/package components and then the Homepage, Sales, Pricing, Website Details, Custom Build and How It Works pages so they communicate one consistent offer.
3. **Claim and legal alignment:** adjust Claim Website descriptions and the User Agreement only where required, preserving existing registration, claim and payment functionality.
4. **Supporting areas:** inspect the customer dashboard, Admin, developer invoice preview and Sales Review, changing only demonstrably outdated or confusing information.
5. **Verification:** test desktop/mobile presentation, package prices and descriptions, Custom Build quotation requests, Claim & Own, optional services, and existing payment/customer workflows.

### Control and approval boundaries

The assistant recommended completing the package foundation before changing multiple pages, because all customer-facing explanations must derive from one accurate definition of package scope and pricing. Work is to proceed in small batches: inspect first, make the smallest targeted patch, test it, report the exact changes and results, and seek approval before production deployment. Preserve existing architecture, customer data and working features; do not unnecessarily alter the claims, payments or backend systems.

### Status

This was an implementation explanation and sequencing recommendation only. No CYW source code, database records, customer accounts, settings, payment records or deployments were changed. Group A implementation has not started, and the proposed sequence is not blanket authorization for production changes.

This is a concise, non-sensitive work summary, not a verbatim transcript.

---

## Conversation: CYW — Business Solutions as website-integrated business tools

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Clarifying how CYW should offer business-management capabilities inside clients' websites and how these capabilities should be positioned across website tiers.

### Corrected service interpretation

The user clarified that CYW can offer the following as functional systems integrated directly into a client's website—not merely assess them as abstract ideas or present them as external standalone products:

1. Invoicing and billing.
2. Sales and transaction management.
3. Income and expense tracking.
4. Inventory and stock management.
5. Financial reporting and business insights.

The intended model is a client-facing website with a secure, private Business Management Dashboard for the business owner and authorised staff. The website can therefore serve both public-facing customer needs and internal business operations.

### Agreed tier-positioning direction

The user approved the proposed progressive positioning, subject to accurate scope and delivery confirmation:

- **Starter:** Standard website functionality; no business-management module by default.
- **Standard:** Basic enquiry, order or transaction-management capabilities where relevant.
- **Business:** Highlight invoicing, sales management, and income/expense tracking.
- **Corporate:** Highlight broader business management, inventory, and financial reporting.
- **Custom Build:** Tailored combinations, integrations and advanced workflows.

These are capabilities CYW can develop and integrate, not automatic inclusions in every package. A capability should only be advertised as included in a specific package when its implementation scope and delivery are confirmed. The positioning should give clients a credible upgrade path without implying that every module is already built or included by default.

### Agreed positioning message

**“Choose a website that can grow into a business-management platform as your needs evolve.”**

The service proposition is that CYW can build business-management functionality into the client's own website, rather than only offering a website or a separate generic management product.

### Status and boundary

The user agreed with this tier-positioning direction. This is a product-positioning decision for the CYW package foundation; it does not confirm that all five modules are currently implemented or authorize changes to production pages, code, database records or deployments. Existing architecture and working functionality remain protected. Implementation must continue through the previously agreed inspect-first, small-patch, test-and-verify process.

This is a concise, non-sensitive work summary, not a verbatim transcript.



---

## Conversation: CYW — Built Around Your Business Needs section completed

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Building the new homepage journey section with distinctive but performance-conscious scroll reveals.

### User direction

The user asked to build the approved **Built Around Your Business Needs** homepage section. The presentation should feel alive and conceptually woven into the journey of the cards, rather than using generic scroll effects. Mobile performance was an explicit requirement: avoid animation techniques that could freeze or burden visitors' phones.

### Implementation recorded

In the existing `tkprodesign/claim-custom-launch` repository, the section was added to the homepage immediately after the hero. It presents six customer journeys, each with tailored copy and a relevant next-step link. The visual treatment uses an alternating card layout, a central timeline thread, and staggered reveals.

The reveal implementation uses the browser's native `IntersectionObserver` and CSS transitions, with each card unobserved after it enters view. No animation library or continuous scroll-position listener was introduced. A follow-up correction fixed the card layout and enabled the reveal's initial hidden state. Reduced-motion preferences are respected, and browsers without IntersectionObserver receive visible cards as a fallback.

### Mobile behaviour and decision

On mobile, the layout becomes a vertical timeline with individually revealed cards. The motion is intentionally simplified to a fade and slight upward movement; the richer desktop choreography and a travelling progress indicator are not included. The user reviewed this distinction and explicitly accepted the simplified mobile treatment, instructing that the section be marked done.

### Commits and sync verification

- Initial section implementation and homepage integration were committed directly to `main` in the active repository.
- Layout correction: `4b80e4e61e63f5355278557a9929bcc236613b47`.
- Scroll-reveal correction: `553fa6e77e9140c07732c50e805a60c9a879643a` (`fix(cyw): enable journey card scroll reveals`).
- Lovable project `Claimyourwebsite` (ID `4b728a52-31b7-4ef7-a0cc-214f95b9473f`) subsequently reported the same latest commit SHA and status `ready`.

### Verification limits and status

The previous GitHub verification workflow reported TypeScript errors involving `selectedGroup` in the existing `src/routes/_authenticated/admin.tsx`; these were unrelated to the new homepage section. A preview visual inspection could not be completed because the preview required login. No successful full browser/device QA or production build is claimed.

**Section status: COMPLETE by user acceptance.** The latest changes are pushed to GitHub `main` and synced to Lovable. **Production publication was not performed.** Do not describe the section as newly published or live on production.

This is a concise work summary, not a verbatim transcript. It records the accepted mobile behaviour and verification boundaries; it does not authorize unrelated changes.

---

## Conversation: CYW — Custom Build homepage introduction verified

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** User approved a concise Custom Build introduction on the homepage, with the full service details remaining on the dedicated page.

### User direction

The user clarified that the homepage should not contain the content of an entire service page. The homepage section should introduce Custom Build, show a few examples and direct interested visitors to the dedicated page for full details.

### Repository inspection and finding

Before making another change, the current CYW source was inspected. The requested compact section was already implemented in the homepage at `src/routes/homepage.tsx`:

- Headline: **“Your idea doesn't have to fit a package.”**
- Brief explanation of tailored websites, portals, dashboards and connected business workflows.
- Three concise examples: tailored websites; portals and dashboards; business workflows.
- Clear scope and quotation-based pricing notes.
- **Explore Custom Build** CTA linking to `/custom-build`.

The dedicated `src/routes/custom-build.tsx` remains the detailed request page, including the scope explanation, quotation boundary, sign-in requirement and request form. The homepage does not duplicate that full page.

Responsive styles for the introduction are present in `src/routes/homepage.css`, including a single-column layout at narrower widths.

### Commit and sync verification

- The Lovable project `Claimyourwebsite` (ID `4b728a52-31b7-4ef7-a0cc-214f95b9473f`) reports latest commit `ebf19cf1757d25da9f6542677170b5fbb8fa33b3`.
- GitHub identifies that commit as **`style(cyw): add responsive custom build homepage intro`**.
- The current GitHub `main` homepage source contains the Custom Build section and its `/custom-build` link.
- Lovable source contains the responsive section styling.

### Outcome and limits

**Custom Build homepage introduction: already implemented and verified in source.** No additional code change was necessary, so no duplicate section or unnecessary commit was created. The full dedicated Custom Build page and its request flow were left untouched. This verification does not establish successful full browser/device QA or a new production publication.

This is a concise, non-sensitive work summary, not a verbatim transcript.

---

## Conversation: CYW — Commercial package reconciliation and return to the patch-only direction

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recording the user's commercial entitlement decisions and reaffirming the existing-product, targeted-patch boundary.

### Production package audit context

A read-only audit compared the active Starter, Standard, Business and Corporate package records with the pricing component, claim journey, delivery policy, migration records and User Agreement. It found that package prices, page ranges, domains, revision allowances and installment totals were broadly consistent, but email, hosting, SEO and priority-production wording needed clearer alignment. No production records or code were changed by that audit.

### User's commercial decisions and clarifications

- **Business email mailbox limits:** Starter 2, Standard 5, Business 10, Corporate 20. These are mailbox/account counts, not storage allowances per mailbox. Storage, renewal pricing and over-allocation handling still need definition.
- **Hosting:** The user clarified that hosting must be understood through CYW's three service models, rather than being treated as universally optional or as an unconditional package benefit:
  - **Claim & Own:** include a defined initial hosting period; charge for renewal thereafter.
  - **Claim & Subscribe:** hosting is included while the subscription remains active.
  - **Claim & Grow:** hosting is included while the subscription remains active.
  - Distinguish hosting from optional monthly maintenance, additional support and ongoing care.
- **SEO:** Starter has no dedicated SEO package; Standard receives foundational SEO essentials; Business receives basic SEO setup; Corporate receives broader SEO setup.
- **Other distinctions:** Claim & Own remains the standard one-time ownership journey across the four website packages; Claim & Subscribe and Claim & Grow are separate ongoing service arrangements. Business Solutions and Custom Build remain separate, separately scoped offerings rather than automatic inclusions in every package.

### Proposed next commercial step — not yet approved as a final policy

The assistant proposed consolidating package scope and service-model entitlements into one **CYW Commercial Entitlements Policy**, then aligning package data, pricing, checkout, User Agreement, homepage and customer dashboard to that source of truth. This is a proposed coordination method, not an approved production change. The full monthly-service entitlement audit and precise email storage/renewal terms remain unresolved.

### Reaffirmed product direction and implementation boundary

The user explained that CYW's admin processes and client experience had accumulated too much clutter and complexity, and that the developer area must also remain usable. The product objective remains: **a complex product, not a complicated one** — sophisticated capability underneath, straightforward experience across client, admin and developer workspaces.

The user explicitly rejected repeating redesigns, architectural resets or previously completed planning exercises. The standing instruction remains:

**Patch, don't rebuild. Fix, don't reinvent.**

Preserve the existing architecture, working features, production data and established workflows. For each specific issue: inspect the current implementation, identify the actual friction, make the smallest effective change, test and verify it, then proceed to the next issue. Do not broaden scope, repeat completed exercises or remove working functionality merely to make an area look simpler.

The user is deliberately guiding the conversation back through the earlier decisions to maintain a clear track and avoid losing the original direction. Follow the user's sequence and wait for their next instruction; do not independently restart planning or make changes.

### Status and boundary

This entry records decisions and discussion only. No CYW production code, package records, database data, customer accounts, payment records, settings or deployments were changed in this exchange. The commercial policy has not yet been finalised or approved for implementation.

This is a concise, non-sensitive work summary, not a verbatim transcript.

---

## Conversation: CYW — Confirmed working direction grouped into two areas

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Preserve the user's corrected seven-point CYW direction and its agreed A/B grouping.

### Confirmed working direction

The user supplied the following revised direction as the working list going forward:

**A. Business model & customer experience**

1. **Position Business Solutions correctly:** Start at Business tier, expand through Corporate, with Custom Build for requirements beyond standard offerings.
2. **Keep Custom Build as the specialised service** for clients with unique requirements.
3. **Make Claim & Own the standard customer journey**, guiding customers through Starter, Standard, Business and Corporate.
4. **Clarify pricing and deliverables** across packages so customers know exactly what they are buying.
5. **Keep email and monthly maintenance optional**, with clearly defined scope and costs.

**B. Platform experience & operational reliability**

6. **Reduce interface clutter** across the homepage, client, admin and developer areas without removing useful functionality.
7. **Preserve existing working systems** while patching confusing workflows, payment reconciliation and security weaknesses.

**Guiding principle:** **CYW should offer sophisticated services through a straightforward experience.**

The user explicitly clarified that CYW is not changing its business into something else. The purpose is to make the existing business easier to understand, operate and deliver.

### Grouping clarification

The user requested that points 1–5 be grouped together and points 6–7 grouped together because they are related items. The resulting headings are:

- **A. Business model & customer experience** — points 1–5.
- **B. Platform experience & operational reliability** — points 6–7.

The concise guiding principle used with the grouped list is: **“Sophisticated capabilities, straightforward experiences. Preserve what works, simplify what overwhelms, and patch what causes friction.”**

### Status and boundary

This is the user's confirmed working direction, not a request to start implementation in this exchange. Preserve the wording and grouping as the current reference. Continue following the user's sequence and wait for the next instruction; do not independently restart planning, redesign CYW or make production changes.

---

## Conversation: CYW — Group A source implementation saved; verification pending

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recording the targeted GitHub implementation of the agreed Group A business-model and customer-experience changes.

### Work completed in the existing repository

The user asked to complete **Group A (items 1–5)** without restarting the CYW project or redesigning its architecture. The existing GitHub repository `tkprodesign/claim-custom-launch` was used as the source of truth because it is synced with Lovable.

The existing implementation was reviewed and the following changes were saved:

- Positioned Business Solutions from the Business tier through Corporate, with specialised requirements directed to Custom Build. The existing Business Solutions service and page content were preserved.
- Kept Custom Build as the specialised, quotation-based service; no invented starting price was introduced.
- Clarified Claim & Own as the standard one-time customer journey across Starter, Standard, Business and Corporate. Claim & Subscribe and Claim & Grow remain distinct ongoing service models.
- Aligned package descriptions with the agreed hosting, SEO and email terms.
- Kept monthly maintenance/care optional and separate from hosting and package purchase.
- Added the agreed business-email mailbox counts: Starter 2, Standard 5, Business 10 and Corporate 20. These are mailbox counts, not storage allowances.
- Clarified hosting: Claim & Own includes 12 months initially, followed by paid renewal; Claim & Subscribe and Claim & Grow include hosting while the respective arrangement remains active.
- Clarified SEO progression: no dedicated SEO package for Starter; foundational essentials for Standard; basic setup for Business; broader setup for Corporate.
- Corrected package-feature normalisation so legacy hosting/email/SEO/priority-production lines do not create duplicate or contradictory feature descriptions.
- Added the normalised package deliverables to the existing Claim selection screen.

### GitHub commits

The earlier source checkpoint was `9e7e50363c4b0d6e461c6230d4d91024dbdec7bc`. Three additional targeted commits were then saved to `main`:

1. `c8f4f0a5e0d50a715a985bae44ec22d711f62c02` — commercial feature normalisation.
2. `b13ecc755378273f983a83d0de9ae4e94fc0f6fb` — regression test added for duplicate/legacy feature removal.
3. `c92a5183331d292407560bb884559cb348c4d0e2` — package deliverables displayed in the Claim selection journey.

The latest verified `main` head is `c92a5183331d292407560bb884559cb348c4d0e2`. GitHub comparison confirmed three commits ahead of the earlier checkpoint, zero behind, with exactly three additional files changed.

### Verification limits and unresolved commercial details

- A regression test was added but has **not yet been executed**.
- No successful typecheck, test run or production build is claimed. No corresponding CI run was available for the latest commit.
- The source implementation is saved, but full verification remains pending.
- Commercial details still requiring confirmation include hosting renewal price, mailbox storage and renewal/extra-mailbox pricing, monthly maintenance scope and price, and confirmation of the public monthly rates for Subscribe and Grow.
- Business Solutions module entitlements and delivery limits must be confirmed before any module is represented as automatically included in a package.
- No database changes, production deployment or publication were performed.

### Process correction

The user objected when a Lovable agent run was used for inspection despite the repository already being synced, consuming credits without completing verification. The assistant acknowledged the mistake. For future CYW work, inspect and work from GitHub first; use Lovable only when there is a specific reason. Do not spend Lovable credits merely to inspect or audit source.

### Current status

**Group A: implementation saved in GitHub; verification pending.** Do not describe it as fully tested or production-published. The next safe step is focused source/build/test verification without another Lovable run. Group B (platform clutter, workflow, payment reconciliation and security review) has not been started by this work.

This is a concise operational summary, not a verbatim transcript. It records the actual commits and verification boundary without including credentials or private account data.

---

## Conversation: CYW — User clarifies Business Solutions tier discussion is still open

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Preserve the earlier Group A audit and correct the status of the Business Solutions tier proposal.

### Earlier audit context supplied by the user

The user brought forward an earlier read-only Group A audit of the CYW Lovable project and production Supabase package records. That audit identified the main public pages and supporting areas potentially affected, including Homepage, Sales, Pricing, Custom Build, How It Works, Website Details, Claim Website and User Agreement, plus selected dashboard/admin/developer surfaces.

The audit highlighted existing inconsistencies: Business Solutions wording versus package records; business email appearing as package promises; monthly-care descriptions across pages; quote-only Custom Build being displayed from a zero stored price; and limited read-only Admin package information. Its recommended approach was targeted shared-component and page patches, protecting claims, payments, quotations, package records and working workflows. The audit was read-only and reported no changes.

The user then clarified the core Business Solutions concept: CYW can build business-management functionality directly into a client's website, including invoicing/billing, sales/transactions, income/expenses, inventory/stock and financial reporting/insights. The intended product can combine a public-facing website with a secure private dashboard for the owner and authorised staff.

### Important correction: tier proposal is not final

A progressive tier mapping was discussed as an initial way to explore the concept:

- Starter: standard website functionality.
- Standard: basic enquiry/order/transaction capabilities where relevant.
- Business: invoicing, sales and income/expense capabilities.
- Corporate: broader business management, inventory and reporting.
- Custom Build: tailored combinations and advanced workflows.

**The user explicitly corrected the status of this mapping: it is not a final adjustment or final commercial decision.** They are still walking through and refining the concept. Do not treat the proposed tier allocation, module inclusions, package promises or implementation details as approved or settled. Do not rush to implement this mapping or repeat the earlier audit as though it authorises changes.

### Working instruction

Continue the discussion step by step with the user. Listen to the next clarification before drawing conclusions. Keep the existing CYW architecture and functionality protected; no redesign, code edits, database changes or production changes are authorised by this clarification. The user's instruction is to keep working through the concept together, not to finalise it prematurely.

This is a concise correction and context record, not a verbatim transcript.

---

## Conversation: CYW — Phase 1 foundation audit begins; first production findings recorded

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Beginning the agreed Phase 1 foundation audit against the existing published CYW production project, using read-only inspection.

### Starting point and audit boundary

The user confirmed that the existing CYW production project is published, its latest recorded source revision for this audit is `8c07e9bb`, and its Supabase database is enabled. The project was ready for inspection. The user explicitly stated that no changes had been made.

The audit is intended to verify the actual package definitions, homepage components, Convert My Profile journey and Custom Build handoff against that existing revision. This is an evidence-gathering step, not another planning exercise. No source, database, customer records, package settings, payment processes or live pages were changed during the reported inspection.

### First source and production-data findings

**Homepage:** The existing homepage has 11 content sections and does not yet match the approved 13-section sequence. It contains a manifesto section, website-matching tool and existing journey section, alongside profile conversion and package cards. Business Solutions is not currently a dedicated homepage section. Existing useful elements should be retained and reorganised/refined rather than discarded. The repository also contains an earlier Custom Build handoff implementation plan, but the inspected revision does not contain the actual handoff code; implementation status must not be inferred from the plan alone.

**Production packages table:**

| Package | Current price | Scope |
| --- | ---: | --- |
| Starter | ₦50,000 | 1 page |
| Standard | ₦70,000 | 3–4 pages |
| Business | ₦100,000 | 5–6 pages |
| Corporate | ₦150,000 | 7+ pages |
| Custom Build | Quotation | Custom scope |

The four standard packages are active. The former standalone Claim & Own package is inactive; Claim & Own is correctly represented in the shared pricing component as the standard ownership journey, not a separate package tier.

### Confirmed issues requiring reconciliation

- Business email is still listed in three package records, conflicting with the working decision to make email optional.
- Custom Build has a zero-value database sentinel. It must never be displayed as a customer-facing price.
- Website Details currently displays **“Starting from ₦0”** for Custom Build; this is a confirmed defect for a later approved patch.
- The Custom Build claim-wizard handoff exists as a repository plan, but the handoff code is absent from the inspected revision.
- The Business Solutions demonstration uses browser-local sample data; it is not an operational business-management system.

### Convert My Profile findings

The existing journey is more developed than a basic upload form. It already includes authentication before starting, business-information collection and document upload, previous submission history, duplicate-document detection using a file fingerprint, suggested website structure, design selection and project creation.

It still needs the guided intermediate-level experience described in the working scope. The production database currently reports zero profile-conversion records. This is only an observation about that table and does not prove that the feature has never been used elsewhere.

### Business Solutions findings

The five proposed capabilities already appear on the Sales page: invoicing and billing; sales and transaction records; income and expense records; inventory management; and business reporting. The demonstration correctly identifies itself as sample-only and states that it does not save records or connect to a customer's business data. Preserve that distinction; do not present the demonstration as a functioning client system.

### Immediate Phase 1 work remaining

1. Reconcile actual package features and entitlements.
2. Resolve the email-inclusion versus optional-service conflict.
3. Define precisely what Claim & Subscribe and Claim & Grow promise.
4. Finalise the progressive Business Solutions capability matrix.
5. Complete the customer-journey and Custom Build handoff requirements.
6. Consolidate the foundation for Phase 2.

### Status and safeguards

**Phase 1 is underway; these are first audit results, not a completed foundation audit.** The homepage sequence and other previously agreed scope remain the working direction. No production changes were made. Continue from the actual system and verified evidence; do not turn audit findings into implementation without the appropriate approval. Preserve customer data, payment and claim workflows, existing useful features and the patch-only approach.

This is a concise, non-sensitive operational summary, not a verbatim transcript. No credentials or private customer data are recorded.

---

## Conversation: CYW — Phase 1.1 package entitlements and service-model reconciliation

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Reconciling package-level benefits with the three customer service models, and simplifying the commercial rules before any production changes.

### Audit baseline

The user supplied the read-only Phase 1.1 audit comparing active production package records with the pricing component, claim journey, delivery policy, migration records and User Agreement. The four active package prices and most core features were consistent:

- Starter: ₦50,000; 1 page; .com.ng; 1 revision; 3-working-day target; ₦25,000 + ₦25,000.
- Standard: ₦70,000; 3–4 pages; .com.ng; 2 revisions; 5-working-day target; ₦30,000 + ₦20,000 + ₦20,000.- Business: ₦100,000; 5–6 pages; .com; 2 revisions; ₦40,000 + ₦30,000 + ₦30,000.
- Corporate: ₦150,000; 7+ pages; .com; 3 revisions; ₦50,000 + ₦50,000 + ₦50,000.
- Custom Build remains quotation-based.

All four installment schedules add to their respective package prices. The audit identified unresolved or contradictory wording around business email, hosting, SEO and Corporate priority production. Custom Build's zero-value database sentinel must not be exposed as a customer-facing price. No production records or code were changed.

### User's commercial input and clarifications

**Business email allocation:** The user rejected making email wholly optional as the default package position and asked for progressive mailbox limits, starting with two for Starter. The assistant recommended the following tier progression, which the user has not separately disputed:

| Package | Mailbox accounts |
| --- | ---: |
| Starter | 2 |
| Standard | 5 |
| Business | 10 |
| Corporate | 20 |

These are mailbox/account counts, not storage per mailbox. Storage allowance, renewal pricing and treatment of extra mailboxes remain to be defined.

**Hosting:** The user challenged the interpretation that hosting is optional, explaining that Claim & Own is the default one-time build-and-claim route and that two other service models exist. The discussion clarified the distinction:

- **Claim & Own:** hosting included for a defined initial period (the existing working direction is 12 months), with paid renewal thereafter.
- **Claim & Subscribe:** hosting included while the subscription remains active.
- **Claim & Grow:** hosting included while the subscription remains active.

The User Agreement's references to optional hosting should therefore not be removed indiscriminately. The actual issue is to explain the different hosting arrangements across the three models and distinguish hosting from optional maintenance, additional support and ongoing care. The package database not explicitly recording hosting does not, by itself, prove hosting is excluded from the customer journey.

**SEO:** The user explicitly agreed with the proposed progression:
- Starter: no dedicated SEO package.
- Standard: foundational SEO essentials.
- Business: basic SEO setup.
- Corporate: broader SEO setup.

The exact deliverables at each level still need definition. Corporate priority production also needs a concrete operational meaning before it is advertised; no specific faster delivery promise has been approved.

### Simplifying the commercial structure

To reduce confusion, the assistant recommended separating two concepts that had been mixed together:

1. **Packages define what CYW builds:** website scope, page range, features, mailbox allocation, domain, SEO level, revisions and initial hosting entitlement.
2. **Service models define how the customer pays and receives ongoing services:** Claim & Own, Claim & Subscribe and Claim & Grow, including how hosting continues under each model.

The proposed unified source of truth is a **CYW Commercial Entitlements Policy** covering package benefits, service-model benefits, hosting duration/renewal, mailbox limits/storage/renewal, optional maintenance and support, SEO deliverables, payment stages, delivery expectations and separately quoted work. The recommendation is to align the existing database, pricing components, checkout, User Agreement, homepage and customer dashboard to this policy after it is finalised.

### Status, approval boundary and next work

The user invoked **PCT** to archive this exchange. The package/service-model separation and consolidated policy are the assistant's recommended solution; this exchange does not record an explicit final approval to implement or publish a policy. The exact email storage and renewal terms, SEO deliverables, hosting renewal details and priority-production definition remain open for reconciliation.

No CYW production records, source code, settings, customer data, payment workflows or live pages were changed in this discussion. Continue Phase 1.1 from the actual existing system, preserve the three service models and working functionality, and obtain approval before coordinated production updates.

This is a concise operational summary, not a verbatim transcript. No credentials or private customer data are included.


---

## Conversation: CYW Priority 1 checkpoint recovery — automated verification result and PTC archive

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming whether the immediate GitHub checkpoint recovery is concluded, inspecting the final CI result, and recording the exchange through PTC.

### Checkpoint recovery already completed

The targeted User Agreement reconciliation was committed to `tkprodesign/claim-custom-launch` on `main`:

- Commit: `9330214076df2803db7614f19ba565cfddefbdbd`
- Agreement version advanced from `2026-12-v6` to `2026-12-v7`.
- The Agreement now consumes the shared `SERVICE_MODELS` definitions for Claim & Own, Claim & Subscribe and Claim & Grow.
- The commercial policy remained intact; no unrelated file was changed in that targeted correction.
- Lovable's reported latest commit SHA matched the GitHub commit exactly, confirming repository-to-Lovable synchronization.

### Final automated verification

GitHub Actions run **51268553142** (`CYW application verification`) completed with an overall **failure**.

Successful steps:
- Dependency installation.
- Test account welcome and signup.
- Website compilation.

Failed step:
- Static TypeScript checks (`bunx tsc --noEmit`).

The workflow reported four TypeScript diagnostics, all in `src/routes/_authenticated/admin.tsx`:
- Line 498, column 38: `selectedGroup` may be undefined (TS18048).
- Line 504, column 53: an object access may be undefined (TS2532).
- Line 516, column 37: `selectedGroup` may be undefined (TS18048).
- Line 517, column 20: `selectedGroup` may be undefined (TS18048).

These diagnostics were not yet investigated or fixed in this exchange. They are in the admin route, not in the targeted Agreement file, but their origin and relationship to prior code have not yet been established.

### Accurate conclusion

**The code correction, GitHub commit and Lovable synchronization are complete. The immediate checkpoint recovery is not fully closed because the automated verification gate is still failing on the four TypeScript diagnostics above.** Signup tests and compilation passed. Do not report the entire workflow as green.

Next closure action: inspect the affected admin code and its surrounding types, make only a justified targeted correction if appropriate, rerun the checks, and verify the resulting GitHub/Lovable state. Preserve unrelated work.

### PTC archive action

The user invoked **PCT**, understood under the established Chronicle convention as **PTC** (the manual Chronicle catch-up trigger). This exchange and the exact CI outcome are recorded in the Week 52 archive. This is a concise operational record, not a verbatim transcript.


---

## Conversation: CYW — GitHub Actions verification trigger correction

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Correcting the CYW verification workflow so the existing checks run on every push to main.

### Root cause

The existing `.github/workflows/cyw-account-auth-verification.yml` workflow used a restrictive `push.paths` allowlist. The previous TypeScript fix changed `src/routes/_authenticated/admin.tsx`, which was not included in that allowlist, so GitHub did not start a verification run for that commit. The absence of a run was caused by workflow filtering, not by evidence that the TypeScript fix had failed.

### Change made

Updated the existing workflow only; no duplicate workflow was created.

- Removed the restrictive file-path filters.
- Configured the workflow to run on every push to `main`.
- Added `workflow_dispatch` so a manual verification run can be started when needed.
- Preserved the existing verification steps: frozen-lockfile dependency installation, account/signup/transactional-email tests, website build and `bunx tsc --noEmit`.
- Kept read-only repository permissions.

### GitHub result

- Commit: `f10bfdae9ebe0b8340e5c3a17b9d25e421b2ae63`
- Message: `Run CYW verification on every main push`
- GitHub Actions run: `51270250428`
- The new run was confirmed against the exact workflow commit and entered **queued** status at the time of this record. No test, build or TypeScript result is claimed yet.

### Status and boundary

The trigger correction is committed. Automatic verification is now configured for every push to `main`, with a manual dispatch option. The current run still needs to complete and its job results must be inspected before declaring verification green. No application source, database, customer data or production deployment was changed by this workflow correction.

This is a concise operational record, not a verbatim transcript. PTC archive catch-up is recorded once; it does not imply that the queued verification has passed.


### Verification outcome — run 51270250428

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)

The CYW GitHub Actions run `51270250428`, triggered by push commit `f10bfdae9ebe0b8340e5c3a17b9d25e421b2ae63`, completed with **success**.

All steps passed:
- Dependency installation using the frozen Bun lockfile.
- Account welcome, signup and transactional-email tests.
- Website production build.
- Static TypeScript check (`bunx tsc --noEmit`).

This confirms the TypeScript fixes and the configured verification workflow passed on commit `f10bfdae`. The workflow is configured for every push to `main`. Run details: https://github.com/tkprodesign/claim-custom-launch/actions/runs/51270250428

No production deployment or database change was performed by this verification run.

---

## Conversation: CYW — Priority 2 commercial definitions — policy-first working process

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming the policy-first approach for completing CYW commercial definitions.

The user accepted the recommended process: use one **CYW Commercial Entitlements Policy** as the single source of truth for package benefits, service-model benefits and related commercial terms. Work through unresolved definitions step by step, then apply only the terms the user explicitly approves to the existing CYW system.

This confirms the working process, not approval of every proposed commercial term or tier allocation. No source-code, database, customer-data, payment, publication or production changes were authorised or made in this exchange.

The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, to request this archive catch-up. This is a concise operational summary, not a verbatim transcript.

---

## Conversation: CYW — Mailbox entitlement commercial rule agreed

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming mailbox counts, storage allowance, entitlement duration and paid add-ons.

The user agreed to adopt the following commercial rule:

- Starter includes 2 mailboxes.
- Standard includes 5 mailboxes.
- Business includes 10 mailboxes.
- Corporate includes 20 mailboxes.
- Each mailbox has a starting storage allowance of 5 GB.
- Included mailboxes remain available for the duration of the customer's active email entitlement.
- Additional mailboxes are paid add-ons and do not automatically upgrade the customer's package.
- Mailbox renewal and additional-mailbox prices are separate commercial items and must be communicated before purchase.

**Still open:** The actual renewal and additional-mailbox prices have not yet been decided. This agreement defines the commercial rule only; it does not authorise implementation or changes to the live CYW system. Continue settling the remaining commercial terms before preparing approved system changes.

This is a concise, non-sensitive operational summary, not a verbatim transcript.


---

## Conversation: CYW — Corrected email entitlement and package-linked mailbox upgrades

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Correcting the email commercial rule so email is inseparable from the customer's active website package.

### User's definitive clarification

The user clarified and confirmed the following rules, which **supersede the earlier Week 52 entry suggesting independent mailbox renewal or email entitlement**:

- A customer cannot obtain CYW email without purchasing a CYW website package.
- Email is included with the package in its stated limited mailbox quantity: Starter 2, Standard 5, Business 10 and Corporate 20.
- Every mailbox has a strict 5 GB storage cap. There is no mailbox-size/storage upgrade.
- The only email-related upgrade permitted is an increase in mailbox quantity.
- Any mailbox-quantity increase is attached to the customer's currently active website package. It is not a standalone product, subscription or entitlement.
- The quantity upgrade follows the underlying package's validity and has no separate timeframe or renewal.
- When the website package ends, both the included mailboxes and any additional mailbox quantity granted through an upgrade end.
- **Independent email renewal is entirely removed.** There is no standalone email renewal, separate email subscription period or independent email entitlement.

The user explicitly confirmed that this corrected interpretation is the governing commercial rule. Actual pricing and the precise quantity-upgrade structure remain to be settled. No CYW source, database, customer records, payment flow or production settings were changed or authorised in this discussion.

This entry corrects the earlier mailbox-entitlement summary in this file; the earlier reference to separately priced mailbox renewal must not be treated as current policy. This is a concise, non-sensitive operational record, not a verbatim transcript.

---

## Conversation: CYW — Claim & Own renewal clarification and service-model distinction

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming whether Claim & Own customers can continue beyond the initial year and distinguishing annual renewals from monthly service models.

The user asked whether Claim & Own provides a way for customers to extend beyond one year. The assistant clarified that the current CYW commercial wording provides an initial covered hosting period followed by paid annual hosting renewal, so customers are not limited to the first year. The exact hosting renewal price and full renewal terms remain undecided.

The assistant also distinguished the domain from hosting: the domain has its own annual renewal after the first covered year, and the two renewal costs should be treated separately. No renewal prices or final terms were established in this exchange.

In the preceding clarification, Claim & Subscribe and Claim & Grow were identified as the ongoing monthly service models, with hosting included while the subscription remains active. Claim & Own is the one-time ownership package route; any instalment schedule for its package price does not make it a monthly subscription.

**Open commercial item:** The user previously identified an oversight concerning customer-supplied domains versus domains registered by CYW and said they have a solution, but had not yet shared it. Do not infer or finalise that solution. The repository currently does not define a different package price or discount for customers who bring their own domain.

No CYW source, database, customer records, payment flow, settings or production pages were changed or authorised in this discussion. This is a concise operational summary, not a verbatim transcript.

---

## Conversation: CYW — Claim & Own hosting and domain renewal explained from both perspectives

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Explaining the existing Claim & Own renewal structure first as a CYW commercial arrangement, then as a customer's experience.

### 1. Commercial structure — how CYW currently lays it out

Claim & Own is the one-time website ownership purchase, not a monthly subscription. The customer pays the selected website package upfront or through its permitted instalments.

The package currently has two distinct first-year provisions:

- **Hosting:** The first year of website hosting is included. After that, the customer may continue hosting through a paid annual renewal. The renewal price and complete renewal terms have not been finalised.
- **Domain:** One package domain (.com.ng or .com, according to the package), subject to availability, has its first-year cost covered. It is registered in the customer's name or organisation. After the first year, domain renewal is billed annually. A customer may instead connect a domain they already own.

Hosting and domain are separate services and separate renewal costs. Renewing one does not automatically renew the other.

### 2. Customer perspective — how the arrangement plays out

A customer purchasing Starter, for example, pays the ₦50,000 package price and receives the one-page website, the package's agreed revisions and delivery terms, first-year hosting, and the first-year domain cost covered subject to availability. They may connect an existing domain instead.

During the first year, the website is hosted and the domain is active under those included provisions.

At the end of the first year, the customer faces two separate continuation decisions:

1. **Hosting:** Pay CYW's annual hosting renewal fee to keep the website hosted with CYW.
2. **Domain:** Pay the domain's annual renewal fee to keep the domain registered and active.

If hosting is not renewed, CYW's hosting service is not extended. The exact suspension process, grace period, backup arrangements and post-expiry handling still need to be defined. Website ownership itself is distinct from the continued provision of hosting.

### Commercial details still open

- Annual hosting renewal price and full terms.
- Domain renewal pricing and whether it is passed through at registrar cost or includes a service charge.
- Renewal reminders, due dates and grace periods.
- Website suspension, files/backups and handling when hosting is not renewed.

This explanation describes the current wording and identifies gaps; it does not finalise the open terms or authorise implementation. The user's previously mentioned solution concerning customer-supplied domains versus CYW-registered domains remains undisclosed and must not be inferred. No CYW source, database, customer records, payment flow, settings or production pages were changed.

This is a concise operational summary, not a verbatim transcript.

---

## Conversation: CYW — Domain registration capability discussion deferred

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Clarifying whether CYW should eventually provide domain registration services directly or through a registrar partner.

The discussion distinguished a **registrant** (the person or organisation holding the domain registration) from a **registrar** (the accredited provider authorised to register and manage domain names). The assistant outlined possible future routes for CYW, including operating as a reseller through an accredited registrar or pursuing direct accreditation where applicable.

The user explicitly deferred this subject for later. No registrar/reseller route, pricing model, customer-domain policy or implementation decision was made. Do not continue this work or treat any suggested route as approved unless the user reopens the topic.

The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, to request this archive catch-up. This is a concise operational summary, not a verbatim transcript. No CYW code, database, customer records, payment flow or production settings were changed.

---

## Conversation: CYW — Claim & Own domain registration and customer handover

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Establishing a low-friction domain registration and ownership handover process for Claim & Own customers.

### User's direction

The user rejected pursuing a registrar partnership or becoming a registrar for now. The earlier deferral of registrar/reseller capability remains in place; the current discussion is limited to using existing registrar accounts and handing domains to customers.

The user proposed this workflow:

- CYW initially registers the customer's domain through its own existing registrar account.
- After the website setup, CYW asks the customer to create a free account with the same provider.
- CYW transfers domain ownership/account control to the customer's account without charging a transfer fee.
- CYW repeatedly reminds the customer until the handover is completed.
- Once completed and verified, the domain is off CYW's account and ongoing management responsibility.

The reason is central to the **Claim & Own** promise: the customer should ultimately claim and own the domain, rather than leave it held indefinitely in CYW's account. The user considers this simpler than requiring customers to create registrar accounts before the initial registration or share private login credentials with CYW.

### Provider-specific routes under consideration

- **.com:** Use CYW's existing Spaceship account for initial registration, then use Spaceship's internal ownership-transfer process to move the domain to the customer's free Spaceship account. This is the proposed route, subject to verifying the exact current workflow and customer acceptance requirements.
- **.com.ng:** CYW already has a domain registered through Smartweb. The user asked whether Smartweb supports free account-to-account ownership transfers to another Smartweb user. Public information reviewed did not confirm this specific operation; advertised free .com.ng transfers may refer to transfers into Smartweb from another registrar. The user prepared a support enquiry asking whether an internal account push is supported, whether it is free, what the customer must do, whether registrant details can be updated, and whether expiry/DNS are affected. **Smartweb's answer is still pending; do not treat the capability as confirmed.**

### Important boundaries and open points

- Do not ask customers to share registrar passwords, email passwords or verification codes with CYW.
- Customer must be the intended registrant/owner; the handover must result in the domain being in the customer's own account.
- CYW remains responsible for keeping the domain active until the ownership handover is confirmed; reminders alone do not remove that interim responsibility.
- Confirm whether Spaceship supports every required .com extension and whether Smartweb supports internal .com.ng account-to-account transfer before finalising the provider workflow.
- Define the reminder cadence and the process for customers who never complete the handover.
- No registrar partnership, direct registrar accreditation, source-code, database, customer-record, payment or production changes were authorised or made.

This entry records the current direction and unresolved provider checks; it does not claim that either provider's full handover workflow has been tested end-to-end. The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, for this archive catch-up. This is a concise, non-sensitive operational summary, not a verbatim transcript.

---

## Conversation: CYW — Domain handover policy paused; mailbox quantity upgrade pricing next

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Keeping the Claim & Own domain-transfer policy pending while awaiting Smartweb support, and moving to the next commercial-policy item.

### User instruction and current status

The user instructed that the domain-transfer setup policy remain **pending** until Smartweb responds to the question about free internal account-to-account ownership transfers for `.com.ng` domains. Do not finalise, implement or treat the Smartweb handover route as confirmed before receiving and reviewing that response. The previously discussed Claim & Own handover direction remains recorded as a proposal, not a completed policy.

The user also asked to move on to the next item rather than continue discussing domain transfers. The next commercial-policy item identified is **pricing for additional mailbox quantities**.

### Existing email rules retained

- Email is available only with an active CYW website package.
- Included mailbox quantities remain Starter 2, Standard 5, Business 10 and Corporate 20.
- Each mailbox has a strict 5 GB cap; storage upgrades are not permitted.
- The only permitted email-related upgrade is an increase in mailbox quantity.
- Additional mailbox quantity is attached to the active website package, follows its validity and ends when that package ends.
- There is no standalone email product, independent email renewal or separate upgrade validity period.

### Next discussion

Define the pricing basis for additional mailbox quantities. No amount, pricing formula or upgrade increment has yet been approved. This remains policy discussion only; no CYW code, database, customer records, payment flow or production settings were changed or authorised.

This is a concise operational summary, not a verbatim transcript. The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, for this archive catch-up.

---

## Conversation: CYW — Additional mailbox pricing basis clarified

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Clarifying how customers pay when they need more mailboxes than their package includes.

The user clarified that the normal additional-mailbox charge should be calculated **per mailbox**: a customer who needs extra mailbox capacity pays for each additional mailbox required, rather than being forced into a multi-mailbox bundle.

Multi-mailbox offers may still be presented as optional promotions or special offers, but they should not replace the straightforward per-mailbox pricing basis. The actual per-mailbox price, any promotional bundle terms and the method for calculating charges against the remaining active package term are not yet defined.

This clarification remains subject to the existing email entitlement rules: additional mailboxes are available only as an upgrade attached to the customer's active CYW website package; they follow that package's validity and end with it. The 5 GB per-mailbox cap remains unchanged. No standalone email entitlement or independent renewal is introduced.

No CYW source, database, customer records, payment flow or production settings were changed or authorised. This is a concise operational record, not a verbatim transcript.


---

## Conversation: CYW — CYWMail package library and renewal-linked free entitlement

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Replacing the earlier mailbox-quantity-upgrade model with independent CYWMail packages and package-library activation.

### User's clarified commercial direction

The user replaced the previous model of email as a mailbox-quantity upgrade tied exclusively to a website package. CYWMail is to operate as a distinct add-on product with purchasable packages, following the general package-library pattern the user referenced from Spaceship.

- CYWMail has four named package tiers, provisionally aligned with the four Claim & Own website package levels. The user also specified a **single-mailbox** offer. This is a standalone one-mailbox product, not a tier and should not be displayed as one.
- There are no upgrades or tier-overrides. A customer purchasing a CYWMail package receives a separate entitlement added to their package library; it does not replace, modify or override any other free or paid package.
- A separately purchased CYWMail package remains dormant in the customer's library until first connection. Its validity countdown begins when the customer first connects it, not when it is purchased.
- CYWMail packages are to be purchasable monthly or annually. The annual price is calculated as ten monthly payments (two months' worth discounted): monthly price × 10.

### Free CYWMail included with Claim & Own

- At the start of a Claim & Own website package, the corresponding free CYWMail package is automatically added and connected to that project.
- Its validity countdown starts at the same time as the website package, and its initial lifespan matches the website package's active period.
- If the customer renews the Claim & Own project package for one or more additional years, the free CYWMail entitlement is extended by the same paid duration **from the moment the renewal payment is made**, even if the existing project period has not yet expired.
- This continuing free CYWMail benefit is distinct from the domain benefit. The domain's first-year cost is covered from a portion of the website package fee; the user intends that domain subsidy to apply only to the first year, not to continue automatically with project renewals.

### Still to define

The four CYWMail tier names/specifications and mailbox quantities, monthly prices, annual prices in currency terms, exact validity and first-connection handling details, and any package-specific limits/features remain to be settled. Do not carry forward the earlier 2/5/10/20 mailbox mapping or 5 GB limit as final CYWMail package specifications without the user's confirmation.

This clarification supersedes the earlier rule that email is available only with a website package, as well as the earlier model of additional mailbox quantities as upgrades attached to the active website package. The user has explicitly ruled out upgrades; independently purchased packages are separate library entitlements. No CYW source, database, customer records, payment flow or production settings were changed or authorised. This is a concise operational summary, not a verbatim transcript.

---

## Conversation: CYW — Smartweb handover confirmed and registrar selection proposed for domain registration

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recording Smartweb's confirmed .com.ng handover process, clarifying CYWMail's hosting boundary, and proposing registrar selection in the CYW domain-registration form.

### Smartweb .com.ng ownership handover — provider checks resolved

The user received a reply from Smartweb Support confirming the outstanding operational details for an internal account-to-account domain ownership push:

- Internal account-to-account push is supported.
- The transfer is free.
- The customer must first create their own Smartweb account.
- Registrant details can be updated to the customer's details during the process.
- The existing domain expiry date is preserved.
- Existing DNS configuration is unaffected.

This supersedes the earlier Week 52 entry stating that Smartweb's response was pending. The Smartweb-side requirements are now confirmed; CYW should still verify the actual handover for each domain before treating it as completed. The intended Claim & Own workflow remains: CYW initially registers the domain, asks the customer to create their own provider account, pushes the domain to that account, updates registrant details, and verifies the customer's ownership. No registrar passwords or verification codes should be shared. The .com route through Spaceship remains a separate provider workflow and is not confirmed by this Smartweb response.

### CYWMail — clarify domain ownership versus hosting eligibility

The user corrected wording that described external domains as simply allowed. The governing distinction is that Claim & Own customers ultimately own their domains under CYW's handover policy, but CYWMail is tied to websites hosted through CYW. A customer may connect a domain registered with another provider to a CYW-hosted website; CYW can provide DNS guidance and perform permitted connection/configuration steps. A domain connected to a website hosted elsewhere is not eligible for CYWMail. External domain ownership does not remove the CYW hosting requirement for CYWMail.

### Proposed registrar selection in the domain-registration form

The user proposed adding registrar selection to the existing customer domain-registration flow:

- If the selected website package restricts registration to **.com.ng**, Smartweb should be automatically selected and locked as the registrar. The customer should see Smartweb branding/logo; Spaceship should not be displayed as an option.
- For packages without that extension restriction, both Smartweb and Spaceship should be displayed, with an active customer-controlled toggle between the two registrars.
- The selected registrar should be saved with the domain-registration form submission in the database.
- The selected registrar should also be displayed live in the admin panel, consistent with the existing live application-data presentation there.

This is a proposed feature addition, not an implementation approval or a claim that the existing schema has been inspected. Before making changes, inspect the current form, package extension rules, database schema/migrations, submission handling and admin display so the change fits the existing architecture. No source code, database, customer records, payment flow or production settings were changed or authorised in this discussion.

The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, to request this archive catch-up. This is a concise operational summary, not a verbatim transcript.


---

## Conversation: CYW — Smartweb .com.ng handover dependency closed

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Closing the previously pending Smartweb verification item in the Claim & Own domain handover policy.

The user returned to the domain-handover item that had deliberately remained pending while awaiting Smartweb Support. The user confirmed that Smartweb answered **yes to all outstanding questions**. Together with the explicit confirmation that the transfer is free, the Smartweb .com.ng internal account-to-account handover requirements are now resolved:

- Smartweb supports an internal account-to-account domain push.
- The push is free.
- The customer must create their own Smartweb account first.
- Registrant details can be updated to the customer's details during the process.
- The existing expiry date is preserved.
- Existing DNS configuration is unaffected.

**Status correction:** The earlier Week 52 statement that the Smartweb response was pending is superseded. The Smartweb-specific verification dependency is closed, and the .com.ng handover route may now be incorporated into the Claim & Own domain handover policy. For each customer domain, CYW must still complete and verify the actual transfer before marking that individual handover complete.

The agreed operational direction remains: CYW initially registers the domain through its Smartweb account, asks the customer to create their own account, pushes the domain to that account, updates the registrant details, and verifies the customer's control. No passwords or verification codes are to be shared.

**Still separate:** The .com route through Spaceship has not been verified and remains open. The registrar-selection form/database/admin-display feature discussed separately remains a proposed product change requiring inspection of the existing implementation before any code or schema changes. This policy clarification does not itself authorise implementation.

No CYW source code, database, customer records, payment flow or production settings were changed in this exchange. This is a concise, non-sensitive operational summary.


---

## Conversation: CYW — Original business direction and commercial-model audit initiated

**Date:** Wednesday, December 23, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Starting an evidence-based audit of CYW's original business direction before making further commercial or product decisions.

### User's objective

The user wants to audit what the original owner/client had established before the user joined as the onboarding developer. The purpose is to determine whether the client had a coherent business direction, whether the product and commercial model were clearly defined, or whether an ambitious and ambiguous set of offerings had accumulated and become overwhelming. The audit should identify what to retain, what to clarify, and where stronger or bolder new directions may be appropriate. No redesign or implementation is authorised by this audit request.

### Preliminary documentary evidence reviewed

The current production repository `tkprodesign/claim-custom-launch` was reviewed at the known baseline commit `f10bfdae9ebe0b8340e5c3a17b9d25e421b2ae63`, including its original `README.md` specification and project-notes documentation, notably the onboarding/evolution log and reconciliation records.

The original README describes CYW as a digital website marketplace and production platform: customers browse ready-to-customise website concepts, claim a website, provide business information/assets, receive customisation, review and approve the result, and launch/connect a domain. It also describes Profile-to-Website conversion, customer/admin workspaces, domain management and a future AI-assisted production pipeline.

The original specification deliberately allows an MVP with human-assisted/manual domain registration and deployment, and mocked or stubbed AI services where integrations are not yet available. Therefore, the breadth of the vision does not by itself mean every capability was expected to be live at launch.

The December 7 evolution log records that the relationship between the four website packages and the three Claim arrangements needed clarification. It also records open questions about the scope of Subscribe and Grow, ongoing management obligations, ownership, hosting renewals, business-management feature boundaries and the custom-request lifecycle. This is evidence that important commercial definitions were still unsettled during the new-era onboarding.

The reconciliation ledger also distinguishes current production from Pioneer and warns that its recorded comparison is not an exhaustive history of all changes. It should not be treated as proof of the original owner's complete decisions or personal authorship.

### Preliminary assessment — not a final verdict

There was a recognisable strategic direction: make professional websites easier to acquire through a catalogue and managed production process. The original specification was technically ambitious but allowed staged delivery.

However, the commercial model appears less mature than the product vision. Several service lines and ongoing obligations were named before their exact entitlements, boundaries, pricing and fulfilment rules were fully defined. The key audit question is whether the business model was sufficiently settled to guide the platform, or whether the platform and its many proposed services became the place where the business model was still being invented.

### Hosting, domain and package distinction discussed during this exchange

The user asked to formalise four separate policy concepts:

- **Website package:** what the customer purchases for website development and ownership.
- **Hosting entitlement:** the period of hosting included with the service.
- **Domain entitlement:** the domain-registration benefit included in an eligible package.
- **Renewal:** for Claim & Own, the subsequent hosting-only renewal payment, separate from buying the website package again.

The discussion clarified the proposed timing distinction between payment, project commencement and service activation. Payment triggers CYW's fulfilment obligation and prioritisation, but the service activation date need not automatically be the payment date. The working recommendation was to align the included hosting period and domain registration with the agreed activation/launch date, with customer-delay and exceptional-case rules to be defined. The 12-month initial Claim & Own hosting period remains a working direction, not a fully finalised term.

The current working commercial distinction remains:
- Claim & Own includes an initial hosting entitlement, followed by a separately priced hosting-only renewal; the customer does not repurchase the website package merely to continue hosting.
- Claim & Subscribe and Claim & Grow include hosting while their respective subscriptions remain active, subject to final service terms.

The annual hosting-only renewal price, detailed renewal terms and final activation rules remain unresolved. These points are recommendations/working direction, not final approved policy.

### Audit method and next scope

The audit is to proceed without changing the product, database or commercial terms. It should compare:
1. Original business vision and owner decisions.
2. Commercial structure: packages, prices, subscriptions, ownership, hosting, domains, renewals, maintenance and growth services.
3. Actual implementation: customer journeys, database, payments, projects, admin and operational tooling.
4. Customer-facing promises against actual delivery capability.
5. Recommendations: retain, simplify, redefine, discontinue or develop.

Each finding must be classified as established, intended, ambiguous, unverified or recommended. The next evidence pass should examine original package/pricing records, agreements, commercial policy, claim journey and payment-to-project lifecycle together.

### Change boundary

This was a documentary review and audit-planning discussion only. No CYW source code, database, customer records, payment flow, production settings or commercial policy were changed. No new commercial decision was approved by the audit itself.

The user invoked **PCT**, interpreted under the Chronicle convention as **PTC**, to request this archive catch-up. This is a concise operational summary, not a verbatim transcript.


---

## Conversation: CYW — Website package and commercial-policy audit

**Date:** Thursday, December 24, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Auditing the four website packages and the commercial policies governing payments, activation, hosting, domains, email, support and cancellation.

### User instruction

The user explicitly requested that the audit of (1) Starter, Standard, Business and Corporate website packages and (2) CYW's commercial policies be completed in one run, without stopping before both areas were examined. The task was documentary and analytical only; no production changes were authorised.

### Evidence and package findings recorded

The audit used the production repository's recorded baseline `f10bfdae9ebe0b8340e5c3a17b9d25e421b2ae63` and its package definitions, pricing and claim flow, policy helpers, agreement, migrations and project-direction records.

Recorded package figures:
- **Starter:** ₦50,000 launch price; ₦120,000 original reference price; one page; .com.ng; one revision round; three-working-day target; instalments ₦25,000 + ₦25,000.
- **Standard:** ₦70,000 launch price; ₦200,000 original reference price; 3–4 pages; .com.ng; two revision rounds; five-working-day target; instalments ₦30,000 + ₦20,000 + ₦20,000.
- **Business:** ₦100,000 launch price; ₦300,000 original reference price; 5–6 pages; .com; two revision rounds; no fixed delivery target; instalments ₦40,000 + ₦30,000 + ₦30,000.
- **Corporate:** ₦150,000 launch price; ₦450,000 original reference price; seven or more pages; .com; three revision rounds; no fixed delivery target; instalments ₦50,000 + ₦50,000 + ₦50,000.

The audit also recorded the package feature progression: Starter as a basic online presence; Standard as a fuller multi-page business website with gallery/booking or order interaction and foundational SEO; Business as a larger business site with portfolio, testimonials, FAQ, forms and basic on-site SEO; Corporate as a larger organisational site with blog/news, projects/case studies, careers and broader on-site SEO. The repository's older helper still expresses mailbox quantities as 2/5/10/20, but that model conflicts with the later CYWMail package-library direction and must not be treated as final.

Business and Corporate customers are described as eligible for separately scoped Business Solutions; the audit found that eligibility does not mean those tools are automatically included or activated. Business and Corporate delivery timeframes require scope agreement rather than a fixed published target. SEO is on-site setup/support, not a ranking or traffic guarantee.

### Commercial-policy findings

- Payment structure records full payment and instalments, Paystack checkout, server-side verification, payment tracking, invoices and a launch-after-first-confirmed-instalment arrangement subject to completion, approval, testing and deployment. Remaining instalments remain payable after launch.
- Development commencement depends on required payment, complete customer content/assets, confirmed scope and required approvals/access. Delivery targets exclude weekends and Nigerian public holidays; customer delays and third-party dependencies can affect delivery.
- Payment date, development start, completion, activation/launch, domain registration and hosting commencement are distinct events. The working direction discussed is to align domain registration and the included hosting period with the agreed activation/launch date, not automatically with payment date.
- Claim & Own has a 12-month initial hosting period as the current working direction, followed by a separately priced hosting-only renewal. Claim & Subscribe and Claim & Grow include hosting while the respective subscription remains active. Hosting renewal is distinct from domain renewal. Renewal price, notice cadence, grace period, suspension and restoration rules remain unresolved.
- Starter/Standard are recorded with .com.ng and Business/Corporate with .com. One first-year domain benefit is recorded, with subsequent renewals separate. Smartweb's .com.ng account-to-account push is confirmed free, with customer account creation, registrant-detail update, expiry preservation and DNS preservation. Spaceship's .com handover route remains unverified. Agreement wording needs a clearer distinction between registrant details, account control and completed handover.
- The older 2/5/10/20 mailbox policy in production conflicts with the later CYWMail package-library model. The newer direction includes four named tiers provisionally aligned with website levels plus a separate single-mailbox offer; no upgrades/tier overrides; dormant purchased entitlements activated on first connection; monthly and annual purchase with annual price equal to ten monthly payments; and a corresponding free CYWMail entitlement with Claim & Own during the website package period. Exact specifications and prices remain to be defined. CYWMail requires the website to be hosted through CYW, although the domain itself may be externally owned.
- Claim & Own maintenance is optional/separately purchased; Subscribe and Grow are ongoing management/growth arrangements. Exact tasks, limits, response times, support channels, cancellation and recurring billing terms remain insufficiently defined. The agreement contains refund rules, but partial-work, disputed-scope and exception handling need clarification. Recurring subscription checkout was recorded as unavailable, so the monthly offers are not yet equivalent to fully self-service subscriptions.

### User clarification: Claim & Own access to Grow-type services

The user challenged whether maintenance and growth benefits should be treated as exclusive to Subscribe/Grow when a Claim & Own customer owns the website. The assistant clarified the distinction:
- Claim & Own customers can access the same kinds of services offered through Claim & Grow, but purchase them separately/as needed rather than receiving them as an ongoing monthly subscription.
- Claim & Subscribe packages ongoing hosting and maintenance.
- Claim & Grow packages ongoing hosting, maintenance and growth support.
- The distinction is principally packaging, payment and delivery cadence, not an absolute restriction on what services Claim & Own customers may buy.
- Individual one-off availability, prices and delivery terms must be defined before promising every Grow benefit as an à-la-carte service.

This is a clarified service-model direction from the discussion; it does not itself define the service catalogue or approve production changes.

### Overall assessment

The four package tiers have a recognisable progression, but differentiation is still heavily page-count/feature driven and the value proposition between tiers needs strengthening. CYW had a coherent central concept—making professional websites easier to acquire through a catalogue and managed delivery—but commercial obligations across website development, hosting/domains, email, maintenance, business solutions and growth services were not all fully defined.

The audit classified findings as established, intended, ambiguous, unverified or conflicting and recommended retaining the four tiers and instalment model while clarifying Business Solutions boundaries, activation/hosting/domain timing, hosting renewal rules, CYWMail, maintenance/support and subscription obligations.

### Next audit area

The next major audit is the actual customer journey and operational capability: whether claim submission, payment, project creation, domain, hosting, email and admin workflows can fulfil the documented commercial promises. Continue inspection-first; do not redesign or make broad changes.

### Change boundary

The audit and this clarification were discussion/document review only. No CYW source code, database, customer records, payment flow, commercial policy or production settings were changed. This is a concise operational summary, not a verbatim transcript.


---

## Conversation: CYW — original business direction and delivery-capability audit

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing CYW audit tasks 1 and 4: original business direction and customer-facing promises versus actual delivery capability.

### User instruction

The user requested completion of:
1. Audit the original business direction: original intended offering, target customers, value proposition and relationship between services.
2. Audit customer-facing promises against actual delivery capability, including manual work and aspirational functionality.

The user also invoked **PCT**, interpreted under the Chronicle convention as **PTC**, for the archive catch-up. This entry records the audit findings concisely; it is not a verbatim transcript.

### Evidence baseline and method

The production repository `tkprodesign/claim-custom-launch` was re-read on `main`. The latest commit remained `f10bfdae9ebe0b8340e5c3a17b9d25e421b2ae63` (23 December 2026). Inspected material included the original `README.md`, North Star, onboarding/evolution log, reconciliation ledger, route inventory, homepage and sales routes, package/pricing and commercial helpers, claim intake and claim wizard, profile-conversion route and claim-engine service, Custom Build request/quotation functions, Business Solutions demonstration component, pricing UI, delivery-policy component and Paystack/deployment functions.

This was a repository/source audit, not a fresh live-production or full end-to-end acceptance test. The documents distinguish original specification, later working direction, code-level evidence and unverified live operations.

### Task 1 — original business direction

The original README's central proposition is **Browse. Claim. Customize. Launch.** It describes CYW as a digital marketplace plus website production system, not simply a conventional web-design agency or a static template shop.

The intended customer groups include businesses, creators, professionals, churches, NGOs, associations, community organisations and other entities. The platform was intended to serve Nigerian SMEs while remaining suitable for international customers.

The core value proposition was to reduce the effort and uncertainty involved in getting a professional online presence: customers start from a ready-to-customise website concept, provide their actual business information and brand assets, and proceed through guided customisation, review, approval and launch.

The original service paths fit together as:
- Catalogue-led website acquisition and customisation as the main entry product.
- **Convert My Profile** for customers who already have company material and want it turned into a website.
- **Custom Build** for requirements outside the standard catalogue/packages.
- Ongoing management and growth services to extend the relationship after launch.
- Business-management tools and a connected customer workspace as broader expansion directions.

The original specification also anticipated AI-assisted production, domain management, deployment and integrated customer/admin workflows. Crucially, it explicitly allowed an MVP to use human-assisted/manual domain registration and deployment and mocked/stubbed AI integrations. The ambition therefore did not require every proposed automation to exist at launch.

The North Star's operating principle is a hybrid platform/service model: make straightforward activities accessible independently, guide customers where decisions need clarification, and apply professional human expertise wherever creative or technical work requires it. The long-term vision is a broader digital-solutions destination, but the North Star itself says this is not a claim that every service is already available.

**Assessment:** The original strategic idea was coherent. The weaker part was the maturity of the commercial and operational definitions: package tiers, acquisition arrangements, ongoing obligations, Business Solutions, custom work and post-launch services had not all been bounded clearly enough. The issue was less a lack of direction than an ambitious vision whose service boundaries and fulfilment model were still evolving.

### Task 4 — promises versus actual capability

Source-level findings:

- **Website catalogue and demos:** Catalogue-backed browsing and interactive concept previews exist. These previews are demonstrations/design starting points, not proof that every concept is a finished customer website or an automated deployable product.
- **Claim intake:** The claim wizard collects customer/business information, branding, requirements, domain preference and package selection; it supports draft persistence and server-side claim submission. This is a real intake foundation, but fulfilment remains human-led.
- **Payments:** Paystack checkout and payment verification logic exist. Production launch handling requires a verified live first payment. The source supports the workflow design; it does not independently certify current live provider/account operation.
- **Website production and deployment:** Admin/production functions attach preview and production URLs, and the deployment provider is recorded as manual. No autonomous website builder/deployment pipeline was established by the inspected code. This is consistent with the original MVP's explicit manual-deployment allowance.
- **Profile-to-Website:** File upload and private storage, conversion records, suggested structure and design recommendations exist. However, the analysis function does not read/extract the uploaded document. It receives entered business name, industry and description, then returns missing values for most other fields. Structure and design matching are deterministic/rule-based. This is not yet automated PDF/Word profile extraction and conversion.
- **Custom Build:** The request is saved and can be reviewed/quoted by an admin. Quote acceptance changes quote status; it does not itself create a project or collect payment. The flow is an enquiry/quotation foundation, not fully automatic fulfilment.
- **Business Solutions:** The public component demonstrates invoicing, sales, expense, inventory and reporting interactions. Its own disclaimer says the sample runs only in the browser, resets on refresh, does not save records, send invoices, collect payments or connect to customer data. It is a demonstration, not a live business-management product.
- **Subscribe and Grow:** The offers and monthly prices can be displayed, but Paystack checkout code explicitly rejects monthly subscription checkout. The service scope and fee are arranged with the customer. These are manual service arrangements, not complete self-service subscriptions.
- **AI-assisted pipeline:** The service layer describes deterministic stub implementations for analysis, recommendation, content scaffolding, QA and manual deployment preparation. This is an integration-ready foundation, not an autonomous AI production pipeline.
- **Email entitlements:** The production commercial helper still hardcodes the older 2/5/10/20 mailbox counts. This conflicts with the later CYWMail package-library direction discussed in the project. The old helper is not a reliable final specification.
- **Delivery/SEO:** Starter and Standard have stated working-day targets; Business, Corporate and Custom Build require scope assessment. SEO is on-site setup, not guaranteed rankings, traffic or sales. These promises are appropriately qualified when the same precision is preserved across customer-facing pages and agreements.

### Principal conclusions

1. CYW can currently support a structured, catalogue-led claim and payment intake followed by human-led customisation, review and manual deployment.
2. The strongest real capability is the website acquisition and managed production workflow, not automated website generation.
3. Profile conversion is intake plus deterministic recommendations; document extraction is a material capability gap.
4. Business Solutions is currently illustrative only and should not be sold as a live invoicing, inventory or accounting service.
5. Subscribe/Grow require manual scoping and service delivery; monthly self-service billing is not available in the inspected payment code.
6. The original MVP explicitly permitted manual delivery and stubbed AI, so these findings should be described as capability boundaries rather than automatically as defects.
7. No source-level audit can certify actual live production, provider accounts, delivery quality, staff capacity or every end-to-end customer journey without separate operational testing.

### Audit classification and change boundary

- **Established:** original marketplace-plus-production concept, target groups, catalogue-led journey, separate profile-conversion/custom paths, and source-level implementation findings listed above.
- **Intended:** broader digital-solutions ecosystem, AI-assisted production, ongoing management/growth and business tools.
- **Ambiguous / needs definition:** exact service entitlements, operational limits, fulfilment responsibilities and the final email entitlement model.
- **Unverified:** live provider configuration, live domain/email operation, actual delivery capacity and full production acceptance.
- **Recommended:** keep the catalogue-led website offer as the core; describe human-led delivery honestly; do not represent the Business Solutions demo as live software; qualify Profile-to-Website as team-reviewed intake until extraction exists; keep Subscribe/Grow as manually scoped services until recurring billing and operations are ready; reconcile email entitlements before publishing definitive counts.

No CYW source code, database, customer records, commercial policy, payment flow, production setting or deployment was changed during this audit. The work remains analytical; implementation requires a separate decision after the remaining audit tasks and overall direction assessment.

---

## Conversation: CYW — final direction assessment and readable document

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing Task 5 of the six-part CYW audit, then presenting the assessment in a more readable document without removing important detail.

### Task 5 — final direction assessment

The assistant consolidated the findings from Tasks 1–4 and completed the final direction assessment. The conclusion is that CYW has a coherent central business idea, but its commercial model and delivery promises expanded faster than their definitions and operational systems. The recommended positioning is a **guided website-acquisition and managed digital-growth platform**, retaining the central proposition **Browse. Claim. Customize. Launch.** The recommendation is not to reinvent CYW as a fully automated website builder, general-purpose software company or conventional agency.

The assessment organised the direction into five decision categories:

**RETAIN**
- Catalogue-led browse-and-claim as the main entry point and differentiator.
- The website catalogue and guided customisation.
- Human-led production as the dependable delivery model while automation develops.
- Claim & Own, Claim & Subscribe and Claim & Grow as distinct commercial arrangements.
- Convert My Profile and Custom Build as alternative entry paths.
- Instalment payments, with clearer milestone and outstanding-balance communication.
- The existing customer/admin workspace foundation, improved incrementally.
- Automation as a future development ambition, not a present-day guarantee.

**CLARIFY**
- Practical package value beyond page counts and feature lists.
- Business/Corporate delivery expectations or explicit scope-dependent timing.
- Claim & Own's separately purchased service catalogue, prices and request process.
- Subscribe maintenance/hosting/support scope and limits.
- Grow's additional growth deliverables, cadence and reporting.
- Domain registration, activation, account control, registrant details, handover and renewal responsibilities.
- Hosting renewal price, reminders, grace period, suspension and restoration.
- Email entitlements, reconciling older mailbox-count code with the latest commercial policy and package term.
- Revision-round definition, refund edge cases, support boundaries and how accepted Custom Build quotations become funded/tracked projects.

A key service-model clarification was preserved: Claim & Own customers can purchase the same kinds of services offered through Grow separately/as needed; Subscribe and Grow package ongoing services. The distinction is packaging, payment and delivery cadence, not an absolute restriction on service access. CYW must not promise every Grow benefit as a one-off service until its scope and price are defined.

**SIMPLIFY**
- Lead the homepage with claiming a website; present Convert My Profile and Custom Build as alternative routes.
- Make package comparisons outcome- and suitability-led, showing inclusions and extra costs.
- Clearly separate initial payment, remaining balance, completion, activation and renewals.
- Show relevant domain-registration choices only when the customer asks CYW to register a domain.
- Explain email as a website-package entitlement rather than an independent renewal model.
- Explain Own as separately purchased services, Subscribe as ongoing website care and Grow as website care plus growth support.
- Make customer website, payment, domain and service status easier to understand in the existing admin foundation.

**DISCONTINUE AS CURRENT CUSTOMER-FACING CLAIMS**
- Do not present the browser-only Business Solutions demo as live invoicing, inventory or accounting software.
- Do not imply deterministic AI stubs provide autonomous website production.
- Do not imply uploaded business profiles are automatically extracted and converted into complete websites.
- Do not advertise monthly self-service subscriptions as operational while the inspected payment implementation rejects monthly subscription checkout.
- Do not promise SEO rankings, traffic or search-engine performance.
- Do not make broad promises about undefined maintenance, growth, support or one-off services.
- Do not present unconfirmed delivery timelines as guaranteed.
- Do not treat the old mailbox helper as authoritative for current email entitlements.

This category means stopping misleading or premature claims; it does not automatically mean deleting the underlying code or permanently abandoning future capabilities.

**DEVELOP**
1. A dependable fulfilment system covering claim, verified payment, content collection, customisation, review, approval, deployment and launch, with visible stages for customer and admin.
2. One authoritative commercial/service-policy system used consistently by the website, admin and customer documents.
3. A customer delivery workspace for missing content, previews, revisions, approvals, balances and progress.
4. A defined post-launch service catalogue for Own and defined ongoing maintenance/growth deliverables for Subscribe/Grow.
5. Real extraction and structured interpretation of uploaded business documents, with customer confirmation.
6. A complete Custom Build workflow connecting quote acceptance to project creation, payment, milestones, communication and delivery tracking.
7. Gradual automation/AI assistance for proven repetitive workflows, retaining human review where needed.
8. Business Solutions as a real product only after its target users, scope, data requirements and support obligations are defined.

### Recommended strategic structure and immediate priorities

Keep one central proposition, three service models and two alternative starting routes:
- **Claim & Own:** customer owns the website and buys additional services when needed.
- **Claim & Subscribe:** website with ongoing hosting and maintenance.
- **Claim & Grow:** Subscribe services plus growth support.
- **Convert My Profile:** for customers with existing business materials.
- **Custom Build:** for needs outside the catalogue.

Domains, hosting, business email, maintenance, growth services and future business tools should support the main website journey rather than make the core offer harder to understand.

The immediate priorities are to make website claiming/launch dependable; make the three service models commercially unambiguous; align the customer experience with actual fulfilment; define and price post-launch services; and expand automation only where it improves a proven workflow.

**Overall conclusion:** retain the original central vision, narrow the immediate commercial focus, correct ambiguous promises and strengthen delivery before expanding the product ecosystem.

### Task status after this assessment

- Task 1 — original business direction: complete.
- Task 2 — website package audit: complete.
- Task 3 — commercial policy audit: complete.
- Task 4 — customer promises versus delivery capability: complete.
- Task 5 — final direction assessment: complete.
- Task 6 — targeted implementation plan: pending.

Task 6 must translate the decisions into an exact, prioritised plan for the existing production system: what to keep, adjust, stop presenting to customers or develop later; affected pages, components, database structures and workflows; dependencies and verification criteria. Preserve the existing architecture and working features. No implementation was authorised by Task 5.

### Readability/document request

The user explained that the assessment contained important information and should not simply be shortened. The problem was its density and presentation, which made it difficult to read. The user asked for the full assessment to be simplified in wording and arranged as a readable document, with appropriate font, readability and proximity/grouping principles, preferring Google Docs and identifying their connected Google account as `tkprodesign96@gmail.com`.

The Google Drive/Docs connector was checked and found installed but **DISABLED_BY_ADMIN / NOT_AVAILABLE**, so direct creation in the user's Google account was not possible. No Google Doc was created and no Drive file was uploaded. As an alternative, a formatted editable Word document was generated at `/mnt/data/CYW_Final_Direction_Assessment.docx`, suitable for upload and opening in Google Docs. Formatting uses Arial 10.5 pt body text, clear heading hierarchy, consistent spacing, grouped bullet lists, simpler tables, navy/orange accents, page numbers and readable margins. The user was given the download link and steps to upload/open it in Google Docs.

The user-visible document creation did not change CYW production files, data, commercial policy or deployment. The document is an accessible presentation of the assessment, not an implementation approval.

### Archive/change boundary

This entry records the completed assessment and document workflow without reproducing the full assessment verbatim. No CYW production code, database, customer records, payment flow, commercial policy, production setting or deployment was changed. No Google Drive/Docs write occurred because the connector is disabled by the platform administrator.

---

## Conversation: Oz — Apple Devices compatibility check and USB tethering support

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Checking Oz's Windows compatibility for Apple's USB device software, then opening the official Apple Devices listing in Opera through Desktop Commander and checking the installation attempt.

### User request and device inspection

The user asked to verify Apple Devices compatibility with Oz before downloading it, then explicitly directed the assistant to use Desktop Commander (DC) on Oz rather than the Opera browser connector.

DC confirmed that **Oz** was online under the ALT DC account (Desktop Commander 0.3.9). Read-only system inspection returned:

- Windows 10 Enterprise
- Version 10.0.19045 (22H2), build 19045
- 64-bit operating system and x64-based PC

The device therefore meets the Windows 10 64-bit compatibility requirements for the Apple Devices Microsoft Store app.

### Official listing and installation attempt

- WinGet was present (version 1.29.380).
- The Microsoft Store catalogue query resolved **Apple Devices**, product ID `9NP83LWLPZ9K`, publisher **Apple Inc.**, free, distributed through Microsoft Store.
- A WinGet installation was initiated on Oz. It did not return a confirmed installation result during this check.
- A subsequent read-only check found no installed Apple Devices AppX package and still showed a `winget` process running. Therefore installation/download completion is **not confirmed**; do not report the app as installed.
- At the user's explicit direction, DC launched the official Apple Devices Microsoft Store listing in a new Opera tab on Oz: https://apps.microsoft.com/detail/9np83lwlpz9k. The Opera browser connector was not used.

### Current outcome and next step

Compatibility is confirmed. The official Microsoft Store listing was opened in Opera. The install attempt remains unresolved: no installed package was detected and the WinGet process was still present at the last check. Continue by checking that same process and the Store/Opera state; do not start a duplicate installation while the first attempt may still be active.

This was a device inspection and software-installation attempt only. No Windows network reset, driver removal, Apple software uninstall, or other system configuration change was made. The iPhone USB tethering issue remains unresolved.

---

## Conversation: CYW — recovering the assessment document and preparing Task 6

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Recovering the CYW final direction assessment document, confirming its Library status, and identifying the next audit task.

### Document recovery

The user asked to locate the recently generated CYW assessment document in ChatGPT Library. The exact document was identified from prior conversation context as **CYW_Final_Direction_Assessment_with_Summary.docx**, containing the Executive Summary followed by the full readable assessment.

A fresh search of the accessible ChatGPT conversation and Library files did not return that document. The Library results were unrelated design-system spreadsheets. The earlier document had been generated as a downloadable attachment in its original chat; there is no confirmation that it was saved as a Library item or Google Doc. The prior sandbox attachment path was not revalidated in the current runtime, so it must not be reused as a verified current download link. If the user needs the file again, recreate it and verify the new file path before sharing it; upload it to Library only if explicitly requested and confirm the upload succeeds.

### Next CYW task

The user said, “Oya access it let’s know what’s next.” Since the original attachment could not be reopened from the available file surfaces, the assistant used the retained audit and Chronicle context to establish the next step.

Tasks 1–5 of the six-part audit remain complete. **Task 6 — the targeted implementation plan — is next.** It must translate the assessment into a prioritised, implementation-ready plan for the existing production system, identifying affected pages/components/data/workflows, dependencies, and verification criteria. Preserve the current architecture and working features; inspect before proposing code changes; do not redesign or perform implementation without a separate decision.

The recommended planning order begins with:
1. Dependable claim-to-launch fulfilment (claim, verified payment, content, customisation, review, approval, deployment and launch).
2. Alignment of commercial policies across the website, admin and customer documents.
3. Clear customer visibility of progress, balances, revisions, approvals and delivery status.
4. Defined Own add-on services and Subscribe/Grow deliverables.
5. Completion or accurate limitation of Convert My Profile, Custom Build and Business Solutions.

### Change boundary

No CYW production code, database, customer data, commercial policy, payment flow, deployment or settings were changed. No document was recreated, uploaded to Library or written to Google Drive during this exchange. Task 6 remains pending and is the agreed next work item.

---

## Conversation: CYW — GitHub sync verification and credit-free workflow

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Confirming the CYW project/repository sync and setting GitHub as the credit-free implementation route.

### User instructions and decisions

The user explicitly instructed the assistant to stop spending Lovable credits and to perform CYW audits and code work directly against the GitHub repository, because the Lovable project is synced to that repository. Lovable agent runs are not to be used for this work unless the user explicitly authorizes them.

The user then requested a lightweight, smart sync check rather than a file-by-file inspection.

### Sync verification

The assistant checked the Lovable project's recorded latest commit and compared it with the latest commits returned for the GitHub repository:

- **Lovable project:** Claimyourwebsite.
- **GitHub repository:** `tkprodesign/claim-custom-launch`.
- **Lovable latest commit:** `88e801f3ff353ed1f449be54e13c4f580926afb1`.
- **GitHub latest commit:** `88e801f3ff353ed1f449be54e13c4f580926afb1`.
- **Result:** Exact commit match; the project and repository are currently synced.

Lovable separately reports `needs_attention` with reason `out_of_credits`. This is a workspace/agent availability status, not evidence of a repository sync mismatch.

### Working boundary

- Use GitHub as the working source for the next CYW audit and targeted code changes.
- Avoid Lovable credit-consuming agent actions.
- Preserve the existing architecture and established GitHub-to-Lovable sync workflow.
- Do not initiate a production publish as part of this audit/workflow.
- The earlier attempted Lovable implementation did not modify files or create a new commit; the matched commit remains the previously verified `88e801f3ff353ed1f449be54e13c4f580926afb1`.

### Archive handling

This is a concise, non-sensitive summary of the decisions and verified sync result. No CYW source, database, customer data or production deployment was changed during this exchange. Manual PTC logging does not imply automatic RDK capture or response-delivery gating is deployed.

---

## Conversation: CYW — Claim & Own, Claim & Subscribe and Claim & Grow form implementation

**Date:** Friday, December 25, 2026  
**Timezone:** Africa/Lagos (WAT, UTC+1)  
**Topic:** Completing the existing `/claim` journey for the three service models, adding separate Subscribe/Grow service requests, and aligning domain registration and invoice handling.

### User direction and implementation boundary

The user asked for the existing `/claim` form to be perfected in one implementation pass, preserving the established customer journeys and the existing CYW architecture. The user explicitly prohibited spending Lovable credits and directed that the synced GitHub repository be used as the working source. All changes in this implementation were made through GitHub; no Lovable agent credits were used.

### Customer journey changes

The existing claim form now begins with an explicit choice between **Claim & Own**, **Claim & Subscribe** and **Claim & Grow**. The existing seven-stage form structure is retained, with labels and requirements adapting to the selected service model.

- **Claim & Own** retains the existing package-selection, agreement and Paystack payment journey.
- **Claim & Subscribe** and **Claim & Grow** use a separate service-request submission path. They collect the customer's service scope for review and do not create paid claims, activate subscriptions, or initiate recurring payments.
- **Custom Build** remains a separate quotation route. Selecting the quote-only option hands the customer to the existing Custom Build form with claim answers prefilled; it is not introduced as a fourth service model.
- Existing saved drafts without a service-model value remain compatible and default to Claim & Own.

The form retains business details, branding/uploads, website requirements, domain preference and review. Subscribe/Grow use an assessment/service-scope step rather than requiring an Own package selection or the Own agreement checkbox.

### Domain and invoice handling

The domain-registration flow now supports the agreed registrar preference:
- `.com.ng` selects Smartweb automatically.
- Other eligible extensions allow Smartweb or Spaceship.
- Customers who use their own domain do not see an unnecessary registrar choice.
- The registrar preference is retained in the claim data for admin visibility.
- Subscribe/Grow domain preferences are treated as part of the service assessment; submitting a service request does not place a domain order or confirm a price.

Invoice generation now applies the domain benefit only when the requested registration extension matches the package's included extension. For an included domain, the invoice shows the domain registration line with a **100% discount**, without displaying a changing original/slashed domain price. An extension outside the package inclusion is marked for confirmation rather than being assigned an invented price or treated as free.

### Service-request backend and admin workspace

A dedicated `service_requests` pipeline was added for Subscribe and Grow, separate from Own claims and Custom Build quotations. It validates the request, preserves form and uploaded-asset references, uses an idempotency key, and records requests for admin review.

The production database migrations created the service-request table, customer-own-record access, admin-only status management and supporting indexes. The migrations were applied and confirmed in the production migration ledger. The admin workspace now includes a separate **Service Requests** area with service model, customer/business, website, requested scope, status, internal notes, uploaded-asset names and customer status notifications. The existing Custom Build Quotes workflow remains separate.

The invoice Edge Function was updated and deployed to production; the latest observed active deployment was version **v83**.

### Repository and verification

- Repository: `tkprodesign/claim-custom-launch`, branch `main`.
- Final implementation commit: `269d80114dc6a87f7c7abb27fc707e2bee65053a`.
- GitHub Actions workflow: `51746763440` — **success**.
- Passed checks: account welcome/signup tests, website compilation and static TypeScript checks.
- Production database migration records confirmed both service-request migrations.
- Authenticated customer permissions and anonymous-user restrictions were checked; anonymous users cannot select or insert service requests.
- Supabase security/performance advisors were checked after the changes; no service-request-specific security or performance findings remained.

### Verification boundary

The repository verification and backend deployment checks passed. A real service-request submission through a signed-in customer browser session was **not** performed, so end-to-end customer submission and notification delivery through the live UI remain unverified. Do not describe that browser acceptance test as completed.

### Outcome and change boundary

The implementation is saved on GitHub `main`, with the service-request database changes applied and invoice Edge Function deployed. The Claim & Own payment path and Custom Build quotation workflow were preserved. No Lovable credits were used. This is a concise, non-sensitive implementation record, not a verbatim transcript; it contains no credentials or customer records.



---

## 2026-12-25 — CYW profile intake, customer dashboard and owner-centred admin Pass 1

### Profile conversion intake

- Updated the profile-conversion journey to collect business identity, products/services, contact and online presence, branding/materials, website goals, and final review.
- Removed premature customer selection of pages/designs. The submitted profile now goes to CYW review; CYW determines the suitable website structure and next commercial step after assessment.
- Expanded the admin conversion review to expose structured submission details and private attachments.
- Prevented analytics failures from making a successfully saved submission appear failed/retryable.
- Application commits: `ec1434ef6a7730e3d559e0cdb0937ca8b2869f66`, `022107bcd39e4beb9eee5feb9ba4726982747a54`.
- GitHub Actions run `51753617814` passed account/signup tests, production build and static TypeScript checks.

### Customer dashboard alignment

- Renamed the customer dashboard's “Profile conversions” area to **Profile submissions** and aligned it with the CYW-review-first journey.
- Shows recent submissions, readable review status and date; `awaiting_document_review` explains that the customer does not need to act while CYW reviews.
- Only displays an Open project action when a real project is linked; full history remains on the existing profile-conversion page.
- Removed redundant dashboard entry points and repeated Resume controls while preserving existing metrics, project logic, ownership filters and payment safeguards.
- Application commits: `76474a4f2d9251406e1514ce8433a4e16a2aab2d`, `03339a8800f6e434c11889c964e76de1480a7db4`.
- GitHub Actions run `51756683867` passed account/signup tests, production build and static TypeScript checks.

### Admin audit and owner experience

The admin audit found that the existing system already contains the core operational workspaces, but the owner experience was fragmented across many destinations. Customer history is spread across separate records; Zoho mail is read-only; invoice controls are duplicated; and several database query errors could be silently presented as empty datasets. The recommendation was to preserve the existing system and reorganize it around four daily destinations: **Overview, Customers, Work, and Money**, with specialist capabilities retained under **More Tools**. Communication consolidation and a unified customer detail view remain later passes.

### Admin implementation — Pass 1

- Changed the default admin destination from Projects to **Business Overview**.
- Added an owner-facing summary of active customers, projects in progress, profile submissions awaiting review, and verified live Paystack receipts.
- Added a Needs attention area linking to profile submissions, Custom Build quotations, and Claim & Subscribe / Claim & Grow service requests.
- Added recent projects, latest customers and verified-payment summaries. Revenue continues to count only successful live Paystack payments with matching verification records.
- Reorganized navigation into **Overview, Customers, Work, Money, and More Tools** without removing specialist workspaces or changing role restrictions.
- Hardened the shared admin data query: all requested datasets are checked for errors. On failure, the dashboard explains that records could not be verified and offers a retry instead of displaying misleading empty figures.
- No database migration, payment rule, customer workflow, permission or Lovable credit was changed.
- Application commits: `06f4a4d8a7ba6d6a1eeca2d501de4fa0772b6d28`, `6c8c073ee58ec2ae1f17030c1e4a85ee967589af`, `b4fca617a308b49ae13445b06bc978c12400c60a`.
- GitHub Actions run `51758744109` passed account/signup tests, production build and static TypeScript checks. The last follow-up commit only removed an obsolete unused metric helper.
- Project notes updated in `docs/project-notes/CYW-New-Era-Onboarding-and-Evolution-Log.md`, commit `44b9c20a016dc822c3c482b6507e35e2b5107d5e`.

### Verification boundary and next work

- These checks establish repository build and static TypeScript success, not a real signed-in customer or owner browser acceptance test. Live UI verification remains outstanding.
- Next admin pass: create the unified customer detail experience, then consolidate communication and payment context while preserving existing systems.
- All CYW changes were made through the synced GitHub repository. No Lovable credits were used, no broad rebuild was introduced, and no separate production publish/deployment action was initiated.
