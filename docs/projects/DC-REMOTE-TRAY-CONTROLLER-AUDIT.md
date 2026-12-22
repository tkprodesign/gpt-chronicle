# DC Remote Tray Controller — Source and Runtime Audit

**Inspection date:** Tuesday, December 22, 2026  
**Device:** Oz (Windows x64)  
**Project:** `C:\Users\ptech\Documents\TK Pro Design\Apps\DC Remote Tray Controller\`  
**Inspection mode:** Read-only. No source, build, registry, process, or session changes were made.

## Executive finding

The installed controller is **not the controller behaviour originally requested**. It is a tray-based launcher for a separately elevated, hidden Bash worker. It does not adopt an already-running Desktop Commander Remote session, has no Restart action, has no dedicated Maximize action, and does not log controller exit before shutdown.

The source and launcher were successfully inspected. The current UI was not freshly exercised because the controller was not running and launching it would register a Windows startup entry. Existing log records provide historical evidence for some actions, but not a current end-to-end test.

## Files and build layout inspected

The project tree contains:

- `Start DC Tray Controller.vbs`
- `README.md`
- Source project `DCTrayController\`
  - `DCTrayController.csproj`
  - `Program.cs`
  - `RemoteWorker.cs`
  - `TrayApplicationContext.cs`
  - NuGet/MSBuild `obj\` and Release build output
- Packaged runtime directory `app\`, containing the executable, DLL, PDB, dependency manifest and runtime configuration.
- A second packaged directory `app-next\` with corresponding runtime artifacts but no matching source project in this tree.

The VBS launcher points only to `app\DCTrayController.exe`; it starts that executable hidden and passes no arguments. The project is a .NET 8 Windows Forms `WinExe` project. The runtime configuration targets .NET 8 and Windows Desktop runtime; the README says the .NET 8 Desktop Runtime and Git for Windows must already be installed. The published `app\DCTrayController.exe` is 151,552 bytes. `app-next\` has a same-sized executable, but binary identity was not hash-verified. No test project or automated test suite was present in the inspected tree.

## What the code actually does

### Startup and launch flow

- The VBS launcher starts the tray controller, not Git Bash directly.
- On tray-controller startup, `RegisterStartup()` writes a value under the current user's Windows Run key. The value starts the controller with `--background`.
- `Program.Main` does not implement special handling for `--background`; any argument other than `--worker` starts the tray UI.
- The controller explicitly does **not** start DC Remote automatically. The user must choose **Start DC Remote** from its tray menu.
- Start asks Windows for elevation (`runas`), then launches a hidden worker process.
- The worker starts `C:\Program Files\Git\usr\bin\bash.exe` with `-lc` and `exec npx @wonderwhy-er/desktop-commander@latest remote`. It uses `CreateNoWindow` and redirects stdout/stderr. It does not start `git-bash.exe` or `mintty.exe`.

The README matches this click-to-start design, which differs from the requested automatic Git Bash/DC Remote launch-and-tray workflow.

### Existing-session adoption and duplicate prevention

**Not implemented.**

- `StartRemote()` checks only whether this tray-controller instance's own `_worker` field is still running.
- It does not search process command lines for `npx @wonderwhy-er/desktop-commander@latest remote`, attach to an existing Bash/Node process, or adopt its lifetime.
- There is no global single-instance mutex or cross-instance lock.
- Therefore, another manually started DC Remote session—or a worker started by another controller instance—is not recognised. Clicking Start can create a second session.
- `FindGitBashWindows()` is not session adoption: it enumerates windows of class `mintty`, checks that the process is Git for Windows' `mintty.exe`, and offers a window hide/restore toggle. It does not inspect the command line or establish that the window hosts the DC Remote session.
- If more than one eligible mintty window is found while no window is already tracked, the toggle is disabled as ambiguous.

### Tray menu and requested controls

The source constructs a visible `NotifyIcon` with a generic application icon and this menu: status, Git Bash status, a Hide/Restore Git Bash toggle, Start DC Remote, Stop DC Remote, Open log folder, and Exit.

| Requested control | Source finding | Evidence / status |
|---|---|---|
| Stop | Implemented for the worker started by this controller. It signals a named event; the worker logs the signal and kills its Bash process tree. | Historical log records show a tray Stop request and worker stop signal. Not freshly tested in this run. It does not stop an unrelated adopted session because adoption is absent. |
| Restart | Missing. There is no Restart menu item or restart method. | Confirmed by full source and content search. |
| Maximize | Missing as a dedicated action. | No maximize command or menu item. The restore path uses `SW_RESTORE` and `SW_SHOW`, not `SW_MAXIMIZE`. |
| Minimize to tray | Not implemented as a standard minimize action. The menu uses `SW_HIDE` on a detected mintty window and later shows/restores that window. | Historical log records show Hide and Restore actions. This hides a window; it is not a standard minimize operation. |
| Exit | Present, but guarded: it refuses to exit while its own worker is running. If allowed to exit, it disposes the icon and exits the message loop. | Source inspected. It does not write a controller-exit event before shutdown. |

A key mismatch: the worker-launched Bash is hidden and does not create a mintty window, while the hide/restore feature only searches for mintty windows. Therefore, the toggle can target a separate interactive Git Bash window rather than the hidden worker that owns the controller-launched DC Remote process.

The tray icon's creation and visibility are present in source. However, no `DCTrayController.exe` process was present in the live process inventory, so there was no running controller icon to inspect or click during this audit. No UI controls were freshly exercised.

## Logging audit

**Log path:** `%LOCALAPPDATA%\TK Pro Design\DC Tray Controller\dc-remote.log`

The log existed and was readable. At inspection it contained 621 lines and was approximately 7.56 MB; its last modification was December 16, 2026. It includes timestamped controller events and captured worker stdout/stderr.

Confirmed strengths:
- Controller startup and Windows Run-key write attempts are logged.
- Start requests, elevation cancellation/failure, Stop requests, worker stop signals, worker exit codes, Git Bash window detection, Hide and Restore actions are logged.
- Worker stdout and stderr are appended with `[OUT]` and `[ERR]` prefixes.
- Historical entries show Start reaching a DC Remote ready/connected message and record Hide, Restore and Stop actions.

Defects and gaps:
- **Manual controller Exit is not logged.** `ExitController()` has no exit log before stopping the monitor, hiding/disposal of the icon, and `ExitThread()`. The disposal path also writes no exit event. A targeted search of the existing log found no controller-exit/manual-exit event.
- Both controller and worker logging helpers swallow all write exceptions silently. A failed log write can therefore go unnoticed.
- There is no log rotation or retention policy. The file has grown to several megabytes, largely because complete CLI output is retained.
- The message “Windows startup entry verified” is written immediately after setting the Run-key value; the code does not read the value back to verify it.
- The controller does not consistently log process IDs, process ownership, adoption decisions, or a structured state transition for every UI action.

## Recovery, shutdown and orphan handling

**Not implemented / unsafe under unexpected termination.**

- No recovery scan runs at controller startup to locate a previously launched worker or DC Remote process.
- No global lock prevents two tray-controller instances.
- No parent-process watchdog, Windows Job Object, or equivalent lifecycle mechanism ties the elevated worker and Bash tree to the tray controller.
- The worker waits for either its Bash process to exit or its named stop event. If the tray controller crashes or is forcibly terminated, the worker can remain alive and continue running; there is no controller-restart adoption/reconciliation path.
- If the worker or controller is terminated unexpectedly, there is no durable state record to identify and reconcile the orphaned process.
- The Windows Run-key entry can relaunch the tray controller at a later user sign-in, but this is not DC Remote recovery and does not reconnect to an already-running process.
- A normal Exit click is blocked while the controller's own worker is running, but this does not protect against crashes, forced termination, sign-out, or power loss.

## Live process/session observations

- Oz was online and Desktop Commander reported version 0.3.9 on Windows x64.
- Desktop Commander’s managed terminal-session list returned “No active sessions.” This list is not proof that no independent DC Remote CLI process exists.
- A read-only Windows process-command-line query found a Bash process chain invoking `npx @wonderwhy-er/desktop-commander@latest remote`, along with the local Node-based Desktop Commander process. This was an independently running DC Remote launch chain; the controller did not own or adopt it.
- The process inventory contained no `DCTrayController.exe` process at the time of inspection.
- The interactive Git Bash/mintty processes and the DC Remote Bash command chain were visible as separate process entries. Their exact ownership relationship was not treated as established beyond the command-line/parent-PID output.

## Final status matrix

| Area | Finding |
|---|---|
| Project tree, source, project configuration | Inspected |
| VBS launcher and target executable metadata | Inspected |
| Runtime/dependency manifests | Inspected |
| Existing-session adoption | Missing |
| Duplicate prevention | Missing |
| Tray icon | Defined in source; no live instance to inspect |
| Stop | Implemented; historical log evidence only |
| Restart | Missing |
| Maximize | Missing |
| Hide/restore (not true minimize) | Implemented; historical log evidence only |
| Exit | Implemented with running-worker guard; no exit event logged |
| Persistent logging | Implemented, but silent write failures and no rotation |
| Manual-exit logging before shutdown | Missing |
| Crash/orphan recovery | Missing |
| Fresh end-to-end UI tests | Not performed; no controller instance running and no process/UI actions were changed |

## Inspection boundary and recommendation

This audit was read-only. No controller files, registry entries, processes, or sessions were changed, and no process was started or stopped for testing.

The controller should be treated as **partially functional but materially incomplete relative to the requested design**. Before any fixes, preserve the source and published build, then redesign the lifecycle around identifying/adopting the exact DC Remote process tree, preventing duplicate launches, and logging state changes—including a durable exit event—before shutdown. Do not use the current mintty-window detector as a substitute for DC Remote session ownership.
