# Tagmata Shizuku fork

This repository is a fork of [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)
based on v13.6.0 (Apache-2.0). It keeps the upstream package name
`moe.shizuku.privileged.api`, server, API, and rish helper so existing apps and
the Termux rish helper work unchanged.

## Changes

- Adds **Settings → Startup → Auto-resume (wireless debugging)** (off by default).
  When enabled, the manager self-starts Shizuku after boot or when Wi-Fi returns
  without opening the app: it waits for Wi-Fi, re-enables Wireless debugging
  through `WRITE_SECURE_SETTINGS`, discovers the fresh ADB TLS port via mDNS,
  and starts the server over localhost ADB using the stored pairing key.
- A foreground watcher (`AutoResumeService`, `specialUse`) plus a 15-minute
  JobScheduler watchdog (`AutoResumeJobService`) keep the enabled toggle working
  if the service is interrupted. The notification includes a Turn off action.
- Adds an explicit `moe.shizuku.manager.action.SET_AUTO_RESUME` broadcast
  receiver accepted only from `com.holybits.termuxdesktop`, Shizuku itself, the
  system, or the ADB shell so Termux Console can drive the same toggle.
- Adds connect/read timeouts to the local ADB client used for self-start.
- Uses the fork's own signing key; builds are produced by the `App` workflow.

Upstream's root boot start remains intact. The old unguarded wireless ADB boot
attempt (which did not toggle Wireless debugging and only waited 3 seconds) is
replaced by the opt-in auto-resume service.
