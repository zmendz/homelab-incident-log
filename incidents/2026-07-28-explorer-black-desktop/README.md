# Black desktop at logon — `explorer.exe` shell hang

**Date:** 2026-07-28
**System:** HP All-in-One 22-df0xxx, Windows 11 Home (build 26200)
**Status:** Resolved
**Author:** zmendz

---

## Summary

At every logon, the desktop rendered as a black screen with icons and taskbar
present but the shell otherwise unusable. The cause was OneDrive Known Folder
Move: the Desktop shell folder had been redirected into the OneDrive sync root,
so `explorer.exe` attempted to enumerate it at logon before the sync engine was
ready and blocked. Disabling Desktop backup in OneDrive returned the folder to a
local path and the shell has initialized normally since.

## Symptom

At every logon the desktop rendered black across both monitors. Desktop icons
and the taskbar were present and drawn correctly, but the background never
loaded and the shell was otherwise unresponsive. Opening Task Manager and
restarting `explorer.exe` restored the desktop fully, with no other change —
and the same thing happened again on the next boot.

![Desktop at logon: icons and taskbar present, wallpaper absent, shell unresponsive until explorer.exe restart](images/01-symptom-black-desktop-dual-monitor.png)

## Impact

Single-user workstation, no other systems affected. Every boot required opening
Task Manager and manually restarting `explorer.exe` to reach a usable desktop —
roughly two minutes lost per boot, plus the ongoing assumption that the machine
was failing in some larger way. Recurring on every logon, not intermittent.

## Environment

| Item | Value |
|------|-------|
| Model | HP All-in-One 22-df0xxx |
| OS | Microsoft Windows 11 Home |
| Version | 10.0.26200 (build 26200) |
| Displays | Dual monitor |
| Sync client | OneDrive, running at logon |
| Relevant state | Desktop redirected via OneDrive Known Folder Move |

## Timeline

All times local (MST), 2026-07-28. Boot times from System event log ID 12;
remaining times from screenshot metadata.

| Time | Event |
|------|-------|
| 22:36:51 | System boot (Event ID 12) |
| 22:52 | Black desktop observed after the last reboot; screenshot captured |
| ~22:55 | Initial hypothesis: wallpaper cache / OneDrive-hosted wallpaper file |
| ~23:00 | Hypothesis rejected — shell recovers on `explorer.exe` restart, so this is a shell init failure, not a wallpaper failure |
| 23:01 | Registry query returns `C:\Users\<USER>\OneDrive\Desktop` — root cause identified |
| ~23:05 | OneDrive Desktop backup disabled via OneDrive settings |
| 23:09 | Fast Startup disabled (`powercfg /h off`) as a contributing factor |
| 23:09 | `powercfg /a` confirms Fast Startup unavailable |
| 23:11:05 | Reboot (Event ID 12) |
| 23:11+ | Desktop draws normally with no manual intervention |
| 23:10 | Post-fix registry query confirms local Desktop path |

Note: Event ID 12 appears in pairs a few seconds apart (22:36:51 / 22:37:01,
23:11:05 / 23:11:12). This is normal — more than one provider logs a startup
event — and does not indicate a double boot.

## Investigation

### Hypothesis 1 — wallpaper rendering failure (rejected)

The initial read of the symptom was a wallpaper problem: black background with
icons and taskbar intact matches a wallpaper that failed to load. Candidate
causes considered were a wallpaper file stored in OneDrive and dehydrated by
Files On-Demand, a corrupted `TranscodedWallpaper` cache, or the "show desktop
background image" visual effect being disabled.

**Rejected** on a single detail: the desktop stayed broken until
`explorer.exe` was manually restarted from Task Manager, after which it rendered
correctly with no other change. A wallpaper cache problem does not resolve on a
shell restart. That behavior pointed at `explorer.exe` failing to complete shell
initialization at logon, not at the wallpaper itself.

This is worth recording because the visible symptom and the actual failure were
in different subsystems. The symptom described what the screen looked like; the
recovery behavior described what was actually broken.

### Hypothesis 2 — shell blocked on a redirected Desktop folder (confirmed)

If the shell hangs during initialization but succeeds on a later restart, a
likely cause is that it is waiting on something not yet available at logon —
commonly a network path, a mapped drive, or a sync provider. With OneDrive
present on this system, the Desktop shell folder location was the first thing to
check:

```powershell
(Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders").Desktop
```

Returned:

```
C:\Users\<USER>\OneDrive\Desktop
```

![Registry query returning the OneDrive Desktop path](images/02-registry-desktop-redirected-to-onedrive.png)

That confirmed OneDrive Known Folder Move was active on the Desktop folder.

## Root cause

OneDrive Known Folder Move had redirected the Desktop shell folder into the
OneDrive sync root. At logon, `explorer.exe` enumerates the Desktop folder as
part of building the shell. Because that path was owned by the OneDrive sync
provider, enumeration depended on the sync engine being initialized. Explorer
reached that folder first, blocked waiting on a provider that was not ready, and
never finished drawing the shell — leaving the black desktop.

Manually restarting `explorer.exe` succeeded because by that point OneDrive had
finished initializing, so the same enumeration returned immediately.

**Contributing factor:** Fast Startup was enabled. Fast Startup resumes a saved
kernel session rather than performing a cold boot, which changes service and
provider start ordering and can widen the window where the sync provider is not
yet ready. It was disabled as part of remediation.

*Evidence: the registry query above is direct evidence of the redirect. The
blocking behavior is inferred from the symptom pattern (hang at logon, immediate
success on shell restart) rather than observed directly in a trace.*

## Resolution

**1. Disable Desktop backup in OneDrive.**

OneDrive settings → Sync and backup → Manage backup → toggle **Desktop** off.

This was done through the OneDrive UI rather than by editing the `User Shell
Folders` registry value directly. Editing the registry would repoint Windows at
the local path while leaving the files in the OneDrive folder, stranding the
desktop contents. The OneDrive UI handles the folder contents as part of
stopping the backup.

**2. Disable Fast Startup.**

```powershell
powercfg /h off
```

Note: in PowerShell this must be written with a space before the slash.
`powercfg/h off` fails, because PowerShell parses the whole token as a single
command name rather than splitting on the slash the way `cmd.exe` does.

![powercfg hibernate disabled](images/03-powercfg-hibernate-disabled.png)

**3. Reboot.**

## Verification

**Fast Startup is off, normal sleep preserved:**

```powershell
powercfg /a
```

```
The following sleep states are available on this system:
    Standby (S3)

The following sleep states are not available on this system:
    ...
    Fast Startup
        Hibernation is not available.
```

![powercfg /a showing Fast Startup unavailable](images/04-verification-fast-startup-unavailable.png)

Standby (S3) remains available, confirming that disabling hibernation did not
remove normal sleep.

**Desktop shell folder is back on a local path:**

```powershell
(Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders").Desktop
```

```
C:\Users\<USER>\Desktop
```

![Registry query returning the local Desktop path](images/05-verification-desktop-path-local.png)

**Behavioral verification:** system rebooted at 23:11. The desktop drew normally
with no manual `explorer.exe` restart. Confirmed across 4 subsequent boots.

## Prevention

- Do not place user shell folders (Desktop, Documents, Pictures) behind a
  network-dependent sync provider. Anything the shell enumerates at logon should
  resolve locally without waiting on an external service.
- Keep git repositories on local paths for the same reason. A sync client and
  git both managing the same `.git` directory is the same class of problem.
- Leave Fast Startup disabled on this system. The boot time cost is small
  relative to having predictable service start ordering.

**Residual risk, accepted:** Documents may still be redirected into OneDrive via
Known Folder Move. This was not remediated during this incident because it is
not implicated in the shell hang — Explorer does not enumerate Documents to draw
the desktop. Verified:

```powershell
(Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders")."Personal"
```

Confirmed still redirected: `C:\Users\<USER>\OneDrive\Documents`

Left in place. Documents is not enumerated during shell initialization, so it
does not reproduce this failure, and sync is wanted for that folder. Revisit if
any logon-time delay appears that traces back to it.

## Lessons learned

- The most useful diagnostic information came from a question about *when* the
  symptom resolved, not from a command. "It stays that way until I restart
  Explorer" eliminated an entire category of causes in one sentence.
- A symptom's appearance and its actual subsystem can be unrelated. A black
  background looked like a wallpaper problem and was a shell initialization
  problem.
- Fixing shell folder redirection through the owning application rather than the
  registry avoids stranding data. The registry value is the symptom of the
  configuration, not the configuration itself.
- `powercfg /h off` needs the space in PowerShell. PowerShell does not split a
  token on a forward slash the way `cmd.exe` does.
- Two changes were made before rebooting (KFM and Fast Startup), so this incident
  does not isolate which one was sufficient. The registry evidence points to KFM
  as the root cause, but that was not proven independently. Changing one variable
  at a time would have produced a cleaner result.

---

*Usernames redacted in screenshots.*