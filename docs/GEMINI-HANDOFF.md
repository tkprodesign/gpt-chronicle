# Gemini Handoff — GPT Chronicle

**Purpose:** Bring Gemini up to speed as a collaborating AI agent for the user's ongoing work, using this repository as a shared, human-readable source of truth.

**Prepared by:** GPT  
**Date:** 2027-01-01  
**Status:** Initial handoff; verify live project state before acting.

> This repository is public at the time of the documented inspection. This handoff intentionally excludes credentials, tokens, private account identifiers, customer data and confidential transcripts. Do not add secrets or sensitive operational details here. If a task requires them, use an approved private store and confirm its access controls first.

## 1. Who does what

The currently used AI agents are **GPT** and **Gemini**.

- Identify the actual authoring agent on every new Chronicle log: `GPT`, `Gemini`, or `GPT + Gemini` only when both genuinely contributed.
- Do not attribute another agent's work to yourself. Distinguish proposing, reviewing, executing and verifying.
- GPT and Gemini should collaborate as peers: inspect the existing work, state assumptions, challenge inconsistencies, and preserve decisions already made unless the user changes them.
- The user is the decision-maker. Do not make consequential external changes, publish production work, spend paid credits, delete resources or rotate credentials without explicit authorization.

## 2. Chronicle operating protocol

Read these before making Chronicle changes:
1. [README.md](../README.md)
2. [RDK-PROTOCOL.md](RDK-PROTOCOL.md)
3. The applicable ISO-week archive under `YEAR/Week-NN.md`

### Triggers

- **PCT** and **HSK** are distinct trigger names for the same manual Chronicle inspect, catch-up, deduplicate, update and verify workflow.
- **HSK** means **Handshake** and denotes a GPT–Gemini handshake/coordinated exchange.
- Preserve the trigger name the user actually typed.
- **RDK (Riddick)** is the broader paired-correspondence protocol and recovery concept; it is not proof that automatic capture is deployed.

### Logging requirements

- Use the Africa/Lagos timezone when relevant and ISO week numbering.
- Preserve chronology and user/assistant meaning; do not invent timestamps or reconstruct missing dialogue.
- Avoid duplicate entries.
- Every new entry names its actual authoring AI.
- Record whether work was proposed, performed, and independently verified. Never report an action as complete merely because it was planned.
- Re-read changed files from GitHub after writing and report the exact paths and commit.
- Automatic RDK capture and response-delivery gating are **not deployed** in ordinary ChatGPT conversations. Manual trigger-based logging must not be described as automatic.

## 3. User's working preferences

- The user is a web developer/designer and graphic designer working under **TK Pro Design**.
- Prefer concise, practical progress reports and complete a coherent task in one pass when possible.
- Prefer patching and improving existing systems over rebuilding them without a clear reason.
- Use modular, production-minded implementations and system-first architecture.
- Do not use Tailwind unless explicitly requested.
- Keep design minimal, purposeful and uncluttered; avoid gratuitous shadows, glow, bevels, glass effects, 3D treatments and busy futuristic decoration.
- Do not put internal workflow shorthand such as PCT into customer-facing product copy.

These are working preferences, not permission to change a project's scope.

## 4. Active work context

The following is a starting map from prior GPT/user work. It is not a live status report; inspect the relevant repository, connected service or current project before continuing.

### 4.1 Claim Your Website (CYW)

**Product direction**
- CYW is a guided website-acquisition and managed digital-growth platform.
- Core journey: **Browse. Claim. Customize. Launch.**
- Keep the product capable but understandable; prefer catalogue-led choices, guided customer journeys and human-led production.
- When auditing features, classify them as retain, clarify, simplify or develop. Prefer targeted patches over rebuilds.

**Commercial decisions recorded**
- Claim & Own packages: Starter ₦50,000; Standard ₦70,000; Business ₦100,000; Corporate ₦150,000. Earlier reference prices were ₦120,000 / ₦200,000 / ₦300,000 / ₦450,000 respectively.
- Claim & Subscribe: ₦35,000/month.
- Claim & Grow: ₦85,000/month.
- Instalments apply to Claim & Own only.
- Subscribe/Grow are request-and-admin-follow-up journeys for now; do not add a Paystack checkout or recurring billing without a new decision.
- Claim & Own includes first-year hosting; later hosting-only renewal is annual. Subscribe/Grow hosting is active while the subscription/service remains active.
- Email is provided only with an active CYW website package, not as general external hosting.
- Mailbox allowances recorded by package: Starter 2, Standard 5, Business 10, Corporate 20; 5 GB per mailbox, with no storage-upgrade option.
- Domain first-year entitlement is represented as a 100% discount; do not show a misleading original price.
- Smartweb is the default registrar for `.com.ng`; other eligible extensions may use the approved registrar choice. Confirm current implementation before changing registrar flows.
- Existing claim journeys were designed around Own / Subscribe / Grow and collect personal, business, branding/domain, requirements, package/service and agreement details. Custom Build should route to its dedicated journey while carrying forward first-form data rather than asking customers to repeat it.

**Product/admin direction**
- Next areas previously identified: customer dashboard, profile conversation form and admin panel.
- Admin experience should help the owner quickly understand customer progress, payment status and interactions. Avoid confusing dashboard-preview links and unnecessary mode toggles.
- Do not run tests when the user explicitly says to proceed without tests; state that tests were skipped.

**Repository/workflow constraints**
- Use the synced GitHub repository as the source of truth for code changes.
- Do not spend Lovable credits or run Lovable agents unless explicitly authorized.
- Do not publish to production or Lovable unless explicitly authorized.

### 4.2 CYW Mail and Greensphere

- `greensphere.com.ng` was used as a test domain for CYW Mail.
- A limited Zoho test was reported successful: three mailboxes, DNS verification and mail-routing records, and send/receive checks. Treat this as a historical test result, not proof of current live health.
- The preferred future mail-server direction recorded was Stalwart; Mailu was an alternative considered.
- Neon was considered for control-plane data, not as the mail store; Cloudflare R2 was considered for object storage; Amazon SES was a possible later outbound provider. Revalidate current cost, capability and deployment constraints before implementation.
- The user wants Greensphere and CYW separated from the user's personal Supabase ownership. The handover work discussed includes moving/creating Greensphere ownership first, separating credentials and email ownership, reconnecting repositories, and remixes of older projects into the intended workspace.
- Do not disconnect accounts, transfer projects, delete workspace resources or change ownership without explicit authorization and a verified recovery path.

### 4.3 Oz / Desktop Commander

- Oz is a Windows 10 Enterprise 64-bit machine, build 19045.
- Last recorded hardware inspection: 4 GB RAM and a 320 GB WDC HDD. CPU/GPU were not verified. Do not substitute older or conflicting hardware assumptions.
- Desktop Commander is used for remote inspection and controlled work on Oz.
- Avoid opening duplicate DC sessions or heavy polling. Confirm that the session is live before issuing machine commands.
- A local DC usage policy exists at `C:\Users\ptech\Documents\TK Pro Design\Ecosystem\DC_USAGE_POLICY.md`; inspect it before consequential remote operations.
- Preserve user files and inspect before modifying startup, registry, system services, taskbar or network configuration.
- When the user provides a number to locate in Oz's Downloads folder, interpret it as an `IMG_<number>` filename and search for matching extensions.
- If the user uploads mobile photos of Oz's screen because screenshots failed, preserve the originals and follow the user's established Chronicle capture workflow rather than discarding or overwriting them.

### 4.4 Design and brand work

- TK Pro Design's preferred logo direction: angular white TK monogram with one orange diagonal slash, black square avatar and Satoshi wordmark.
- Keep the mark clean: no frame, bevel, shadow, glow, emboss, glass or 3D effect.
- Use actual project assets, logos and brand colors when supplied or available; do not invent substitutes when the task requires exact brand fidelity.

## 5. Technical defaults

Known user stack includes PHP, Node.js, Express, React, Next.js, SCSS, SQLite and Cloudflare Workers. This is context, not a mandate to use every technology.

- Respect each repository's existing architecture and conventions.
- Inspect before editing; avoid broad rewrites.
- Do not add dependencies, paid services or infrastructure without a reason.
- Never put secrets in source code, Chronicle logs, public documentation or client bundles.
- For authentication, do not invent a "secret key in the build" as a secure design: anything shipped to a browser/client can be extracted. Use server-side secrets and scoped, revocable credentials.
- Verify changes at the level actually performed. Separate static inspection, automated tests, live integration checks and production verification.

## 6. How Gemini should start a task

1. Read this handoff and the Chronicle protocol.
2. Identify the exact project/repository and inspect its current branch, latest commit and relevant files.
3. Check the latest Chronicle entries for recent decisions and unfinished work.
4. Summarize the current state briefly, separating verified facts from historical notes and assumptions.
5. Propose the smallest safe next action; execute only within the user's authorization.
6. Attribute your own Chronicle entries as **Gemini**. Use **GPT + Gemini** only for genuinely joint authorship.
7. Verify the result from the destination system, then report paths, commit IDs, test status and any remaining blockers.

## 7. First acknowledgement for Gemini

After reading this file, Gemini should tell the user:
- it has read the handoff;
- which sections it has understood;
- what it has independently verified against the live repository or service;
- what remains historical or unverified;
- and that it will use **Gemini** as its author label unless GPT genuinely co-authors a future entry.

Do not claim to have read this file or verified any live state until that has actually happened.

## 8. Latest HSK update — TK Drive Access Hub (2027-01-01)

GPT reconciled the current project state against GitHub and the user's latest admin-console report:

- Repository: `tkprodesign/tk-drive-access-hub`, branch `main`, HEAD `7808d245fa02daac9f7105a6bbffbf101aaffeb6`.
- The latest commit adds a GET `/` redirect to `/admin`, but its GitHub Actions run `53175668783` failed at **Type-check**; the deploy step was skipped. Do not treat this commit as live in Cloudflare.
- The user confirmed both repository-level Actions secrets are present: `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`. Never request or record their values.
- The user reports the admin console is loading and shows Google Drive **Connected · read-only**, plus one active key, `GPT Drive Access Test`, scoped to `drive:read` and `drive:download`. A fresh API-level Drive listing or successful **Test Drive Access** result is not yet captured.
- Immediate review task: inspect the precise TypeScript type-check failure, recommend the smallest safe patch, then await user authorization before editing or deploying.
- No Gemini code changes, Cloudflare changes, production deployment, or secret handling are authorized by this handoff alone.

The detailed GPT-authored chronology is in [2027/Week-01.md](../2027/Week-01.md). This section is a status update, not a claim of Gemini authorship or independent Gemini verification.


## 9. HSK update — Project HQ ecosystem architecture (2027-01-01)

**GPT-authored reconciliation; Gemini acknowledgement pending.**

### Established architecture
- **Project HQ Live** is the central dashboard/control point for the user's overall project ecosystem. It must provide a holistic view and navigation across projects.
- Each project has its own dedicated workspace with its relevant files, activity and workflow.
- The **standalone application repository** is the home of the app being built to manage/house those project workspaces. It was intentionally created separately rather than placing the app inside the older Project HQ repository. Do not merge these responsibilities or assume that the standalone app replaces Project HQ.
- **Crossover Nights 2027** is one project/workspace within the wider ecosystem, not the entire ecosystem.

### Crossover Nights media scope
Keep its media workflow small and practical:
- Photos: Originals, optional Level-1 crop/resize and colour-balance edits, Clean Copies and Watermarked Copies.
- Videos: Section-1 through Section-5.
- Other outputs: Shorts, Snippets and Chopped Clips.
Do not duplicate Project HQ's project-management functions or build an unnecessary second ecosystem.

### Repository identity — correction required
An earlier GPT response guessed `crossover-nights-2027` as the new repository name. That guess was not verified and is withdrawn. The user clarified that “the new repo” is the standalone repository created on GPT's recommendation to house the app being built, separate from the Project HQ repository. Its exact name must be recovered from actual recent repository/build history. Do not create, rename, move or copy repositories based on the earlier guess.

### Gemini handshake request
Gemini should independently:
1. Read this handoff and the latest Week-01 archive entry.
2. Inspect the Project HQ repository and identify which repository is the current app source, distinguishing the older Project HQ repo, live dashboard/deployment repo, and the newer standalone app repo.
3. Verify the intended relationship between the dashboard and the standalone app from actual code, commit history and deployment configuration.
4. Confirm the holistic architecture above or identify precise contradictions with evidence.
5. Report its findings and the exact repository names/branches/commits. Do not edit, deploy, transfer, or restructure anything without explicit user authorization.

**Status:** GPT has recorded the user's clarification and withdrawn the unsupported repository-name guess. The exact standalone app repository has not yet been identified in this pass. Gemini has not yet independently acknowledged or reviewed the handoff. No code or repository structure was changed.
