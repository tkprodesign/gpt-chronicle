# 2026 — Week 53

**Period:** Monday, December 28, 2026 – Sunday, January 3, 2027  
**Timezone:** Africa/Lagos (WAT, UTC+1)

---

## Conversation: ChatGPT Library — media inventory and uploaded/generated separation

**Date:** Friday, January 1, 2027  
**Topic:** Inventorying the user's ChatGPT Library by file type, folder location, origin and recorded storage to support a future media-transfer and retrieval archive.

### Library inventory

A fresh recursive scan of the ChatGPT Library returned **1,146 files** across the Library root and six named folders. The scan included both uploaded and model-generated files.

- **675 uploaded files** (58.9%).
- **471 model-generated files** (41.1%).
- **1,693,704,554 bytes** of recorded storage (approximately **1,693.70 MB / 1.69 GB**).
- Two PNG files have missing size metadata; the recorded total may therefore be slightly understated.
- All 1,146 files were marked as native Library files by the provider metadata.

### Folder distribution

| Location | Uploaded | Generated | Total files | Recorded size |
|---|---:|---:|---:|---:|
| Library root (outside folders) | 479 | 270 | 749 | 1,090.48 MB |
| IZY TECHNOLOGIES GLOBAL SERVICES LIMITED | 135 | 183 | 318 | 562.54 MB |
| TK Pro Design | 21 | 10 | 31 | 10.73 MB |
| TK Pro Design — Operations & Automation HQ | 14 | 8 | 22 | 23.94 MB |
| Uploads To Transfer | 1 | 0 | 1 | 0.063 MB |
| Velmora | 25 | 0 | 25 | 5.95 MB |
| HMG Projects | 0 | 0 | 0 | 0 MB |
| **TOTAL** | **675** | **471** | **1,146** | **1,693.70 MB** |

### File-type inventory

The preceding inventory grouped uploaded and generated files together by extension. It identified PNG, ZIP and PDF as the largest storage categories. The user then requested that the next inventory split file-type counts and sizes by origin (uploaded versus generated), and retain folder location as a separate dimension. That origin-specific file-type/storage breakdown remains pending; do not infer it from the combined totals.

### Archive and safety decisions

- The folder-level scan is the current baseline and supersedes earlier rough inventory estimates.
- The `Uploads To Transfer` folder contains only one file; most files remain in the Library root or existing project folders.
- No Library files were moved, renamed, downloaded, backed up, or deleted during this inventory.
- Do not delete any Library item until a backup has been completed and independently verified, and the user explicitly approves deletion.
- The longer-term goal is a provider-independent image archive with a searchable catalogue and a dependable retrieval workflow, so future AI sessions can check for relevant prior images rather than relying on conversational memory alone.
- Any future retrieval integration must be transparent when unavailable or not checked; it must not silently imply that no reference image exists.

### Outcome and next work

The complete folder-level inventory and uploaded/generated split are recorded. Next inventory step: calculate file-type counts and storage separately for uploaded and generated files, ideally within each folder as well as across the whole Library. Then assess a no-additional-cost backup and retrieval architecture. No external Google Drive connection or completed backup was established in this exchange.

---

## Conversation: Free standalone Google Drive file-access utility

**Date:** Friday, January 1, 2027  
**Topic:** Clarifying whether a free web app can access a user-selected Google Drive folder and retrieve files without using Drive as the app's own workspace or storage.

### User's intended workflow

The user asked about a script/web app that can select one directory in Google Drive, recursively access its nested folders and files, and retrieve files from it when needed. The user clarified that Google Drive is **not** the directory or storage system for the app's UI; Drive is only an optional source from which the user can obtain files.

### Clarified architecture

- The web app has its own independent interface and workspace.
- Google Drive is connected only when the user wants to retrieve source files.
- The user authorises access and selects a folder.
- The app enumerates accessible files and subfolders recursively, then allows selected files or folders to be downloaded.
- A manifest can record file IDs, names, relative paths, sizes, and download status/errors to preserve mapping and support verification.
- Google-native Docs, Sheets and Slides require export handling; inaccessible items must be reported rather than silently treated as downloaded.
- Access is limited to the permissions granted by the user and Google Drive's API.

### Cost discussion and current status

The assistant said the utility could be built using free hosting and Google's free Drive API quota, with no paid backend required for a basic implementation. This is subject to provider quotas, file-size and export limits, hosting constraints, and the actual chosen implementation; “free” does not mean unlimited usage or guaranteed unrestricted access.

The user has **not** yet selected whether to build the utility inside an existing repository or in a separate repository. No code, Google OAuth client, Drive connection, download, or deployment has been created in this conversation.

### Change boundary

This was architecture and cost clarification only. No Google Drive content was accessed or modified, and no repository or external account was changed.

---

## Conversation: GitHub organization setup for TK Drive Access Hub

**Date:** Friday, January 1, 2027  
**Author:** GPT  
**Topic:** Creating a GitHub organization to hold TK Pro Design repositories and configure organization-level deployment secrets for TK Drive Access Hub.

### Current decision

- The user chose **TK Pro Everything** as the proposed GitHub organization name.
- GitHub asked whether the organization belongs to the user's personal account or to a business/institution.
- No registered-company or formal-entity ownership status for TK Pro Everything is established in the available context.
- GPT recommended **“My personal account”** if the organization is owned and managed by the user as an individual; “A business or institution” should be selected only if it legally belongs to an established business or institution.
- Organization creation is not yet confirmed complete.

### Deployment-secret context

The organization is being created to support organization-level GitHub Actions secrets for `tk-drive-access-hub`:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID` (Cloudflare account ID; not a secret credential, but stored as an Actions secret for workflow consistency).

The intended access scope is **Selected repositories**, initially only `tk-drive-access-hub`. The Cloudflare token must be entered directly into GitHub's secure secret UI and must never be pasted into ChatGPT or Gemini.

### Outcome and next work

Ownership selection is guidance only; the user has not yet confirmed the selection or organization creation. Once created, continue with organization Actions secrets and verify repository access. No repository, Cloudflare resource, or secret was changed in this exchange.



---

## Conversation: GTL Digital — remove unused GitHub Actions auto-deployment

**Date:** Saturday, January 2, 2027  
**Author:** GPT  
**Topic:** Reverting the attempted GitHub Actions deployment automation and restoring the established Cloudflare Pages Direct Upload process.

### User decision

The user clarified that the YAML reference `apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}` was understood as a way for the workflow to consume a GitHub Actions secret, but did not want to add or configure that credential. The user explicitly chose to remove the automation and continue with the existing deployment method.

### Repository changes

- Removed `.github/workflows/deploy.yml` from `tkprodesign/gtl-digital` on `main`.
- Removal commit: `dc8d0e87f10dc99b1b9d6fea93780efe1a2aa56c`.
- Updated `README.md` to document Cloudflare Pages Direct Upload as the established manual deployment process, and to state that no GitHub Actions auto-deployment workflow or Cloudflare API token secret is required.
- README update commit: `c002b7a619a63197b7f64300fb37da6cf2a6fa79`.
- No Cloudflare credentials, account settings, Pages environment variables, or live deployment were changed.

### Outcome and boundary

The GitHub Actions auto-deployment setup has been removed from the repository. GitHub `main` remains the source of truth; publication continues through the established manual Cloudflare Direct Upload process when authorised. The existing Events API deployment prerequisites remain outstanding and were not changed by this cleanup.
