# Custom Taskbar for Oz

**Status:** Project opened — requirements and implementation scope not yet defined.
**Started:** 2027-01-01
**Target machine:** Oz (Windows 10 Enterprise, 64-bit; build 19045).

## Purpose

Create a custom taskbar experience for Oz. This document is the dedicated project record for requirements, design decisions, implementation, testing, and future changes.

This is a separate working document. It does **not** replace or exempt the project from the main GPT Chronicle weekly archive. When the user invokes **RDK** or **PTC** (including the recognised **PCT** transposition), the applicable weekly archive must still be inspected and updated with the relevant conversation and project progress, without duplication.

## Known environment

- Machine name: Oz.
- Operating system recorded in the existing device notes: Windows 10 Enterprise 64-bit, build 19045.
- Hardware recorded previously: 4 GB RAM and a 320 GB WDC WD3200BEVT-22ZCT0 HDD. These details are historical notes and should be rechecked before making performance-sensitive decisions.
- Desktop Commander device: Oz; remote connection was confirmed online on 2027-01-01.
- Current Desktop Commander connection is a means of inspecting and managing Oz, not a requirement that the taskbar itself depend on Desktop Commander.

## Scope and requirements

To be defined with the user before implementation. Do not assume that this project is the same as the existing DC Remote Tray Controller or reuse/replace that controller without explicit review.

Capture decisions here as they are made, including:

- Taskbar layout, appearance, position, sizing, and interaction.
- Required Windows features and custom controls.
- Startup behaviour and persistence across sign-in/restarts.
- Resource usage and compatibility with Oz's hardware.
- Accessibility, recovery, and safe exit behaviour.
- Whether any existing Windows taskbar features should remain available.

## Implementation log

| Date | Update | Status |
|---|---|---|
| 2027-01-01 | Dedicated project document created. Requirements and design are pending. | Open |

## Decisions and constraints

- Preserve existing system functionality unless a change is explicitly agreed.
- Prefer a lightweight implementation suitable for Oz's recorded 4 GB RAM environment; verify current hardware before final technical choices.
- Inspect existing taskbar-related tools and the separate DC Remote Tray Controller before making changes.
- Do not modify the Windows shell, registry, startup configuration, or existing controller until the proposed approach and rollback path are clear.

## Verification checklist

- [ ] Agree on the desired taskbar experience and exact feature set.
- [ ] Inspect Oz's current Windows taskbar and related utilities.
- [ ] Choose the implementation approach based on compatibility and resource use.
- [ ] Preserve a rollback path before system-level changes.
- [ ] Implement in small, reversible steps.
- [ ] Test normal use, startup, restart, recovery, and exit behaviour.
- [ ] Record final files, locations, configuration changes, and verified results here.
- [ ] Include meaningful progress in the main Chronicle weekly archive when RDK/PTC is invoked.

## Related project record

- [DC Remote Tray Controller — Source and Runtime Audit](DC-REMOTE-TRAY-CONTROLLER-AUDIT.md) — a separate audit of the existing Git Bash/DC tray controller. Its findings are relevant background, but this custom taskbar project has its own scope.
