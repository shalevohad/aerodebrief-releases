# AeroDebrief — Unified DCS World Tactical Flight & Radio Debriefing

> **Applicable Release:** `v1.0.11` (`beta` channel) • **Updated:** `2026-12-07T20:19:11Z`

**AeroDebrief** is an all-in-one tactical post-flight and live debriefing suite built for **DCS World** pilots, flight leads, tactical controllers (AWACS / GCI / ATC / JTAC), and virtual squadrons. It runs as a self-contained Windows application that synchronizes **3D Tacview flight telemetry**, **multi-channel SimpleRadio Standalone (SRS) radio communications**, **live DVR time-shift**, and **RF spectrum & dogfight analytics** in one unified workspace—without requiring any server-side recording mods.

[![Release Version](https://img.shields.io/badge/Version-v1.0.11-0284C7)](#direct-downloads--checksum-verification)
[![Distribution Channel](https://img.shields.io/badge/Channel-beta-22C55E)](#joining-the-beta-team)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A)](#system-requirements)
[![User Wiki](https://img.shields.io/badge/Docs-User%20Wiki-38BDF8)](https://github.com/shalevohad/aerodebrief-releases/wiki)
[![Buy Me a Coffee](https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/shalevohad)

---

## What AeroDebrief Does

- **2D Military Radar Scope, True 3D Globe & Mapterhorn DEM Tacview Engine:** Replay `.acmi`, `.zip.acmi`, and `.aerodebrief.zip` sorties—or stream live Tacview telemetry—with **True 3D Globe Projection** (seamless zoom from `1 NM` tactical view to orbital Earth with Light/Dark atmospheric sky and far-side horizon occlusion culling), a hard **`2D` / `3D` separation** (`2D + Scope` clean default with zero auto-switch on pitch, unified Left-Drag Pan / Right-or-Middle-Drag Orbit & Tilt, `WASD`/`Q/E`/`R/F` camera navigation, compact `0°/35°/55°/75°` 3D Tilt presets, altitude-aware 3D target follow/zoom pivot, and click-to-3× North Arrow), **Mapterhorn 3D DEM across 13 `pydcs` theaters**, **4 independent DCS Aviation overlays** (`Airports`, `Heliports`, `Runways`, `Navaids`), **23 lightweight 3D DCS aircraft/helicopter silhouettes** plus **6 authentic 3D weapon silhouettes** colored by launcher coalition with `[Launcher]` labels & smoke trails, **3D SAM threat domes**, **borderless DTM-draped 2D SAM footprints** & in-zone hostile threat veil, **DTM-draped Bullseye** with live **cursor Lat/Lon + Bullseye BRAA HUD** and right-click editable Bullseye, a **zero-overlap single-row bottom HUD** with translucent BiDi live captions, `Free Orbit` / `Follow Unit` / `Cockpit (F5)` / `Dogfight` (`Swap Pri/Sec` `X`) cameras, a **2D/3D Tactical BRAA / Slant-Range Ruler**, **`Shift` Laser Pointer & Attention Ping**, **Heading** / **Velocity** / **Pilot LOS** vectors, **Altitude History** curtains, **90° G-vectors**, a **Primary vs Secondary** engagement HUD, and one-click **`Sync Tacview`** bidirectional pairing with native Tacview Desktop.
- **Multi-Channel SRS Audio Studio, Comms Log & DVR:** Capture and replay every radio frequency and multi-crew aircraft intercom simultaneously. Pin priority networks, inspect **pilots-per-frequency chips** with right-click mixer actions, isolate speakers with **`Solo Comms`** allow-list filtering, access **`Radio FX`** and **`Settings`** directly from the top bar, follow transmissions on the **Comms Log vertical time rail & page-jump Auto-Scroll**, inspect stepped-on transmissions (`Clash Radar`), and scrub a color-coded multi-peak DVR waveform with live spectral analysis.
- **Multi-Server Live Recording & Scheduled Sorties:** Supervise up to **8** live DCS/SRS servers at once from the Windows System Tray (ED Server Browser sign-in with 5-minute auto-refresh and rate-limit protection, plus Direct IP/LAN). Time-shift live missions with DVR rewind while recording continues in the background, or schedule automated squadron mission recordings in advance.
- **Unified Radio Recording Privacy & Opt-In Local AI:** Automatically honors each pilot's SRS recording-consent preference (`AllowRecord`) with **fail-closed unified opt-out redaction** across live/replay audio, Comms Log, waveforms, map speech bubbles, subtitles, and Whisper Speech AI (`NO-REC` / `MASKED`). **Tactical AI** is 100% opt-in (disabled by default to save disk space, with hardware-tailored Recommended Starter Models).
- **Zero-Dependency Single Executable & Opt-In Local HTTPS Trust:** Ships as a single self-contained `AeroDebrief.exe` with SHA-256 verified idle auto-updates—no external runtimes, codecs, or database installers required, and no startup HTTPS popups (optional 1-click **`Trust Certificate`** in `Engine Settings → Health` uses per-user X.509 Name Constraints restricted exclusively to `localhost`/`127.0.0.1`/`::1` with 1-click **`Remove Trust`**).

---

## System Requirements

| Component | Requirement |
| :--- | :--- |
| **Operating System** | Windows 10 (version 1903+) or Windows 11 (**64-bit / x64**) |
| **Browser** | Modern Chromium-based browser (Microsoft Edge, Google Chrome, Brave) or Firefox with WebGL 2 enabled |
| **Memory & Disk** | 8 GB RAM minimum (16 GB recommended for large multi-hour 3D sorties); 500 MB free disk space plus archive storage |
| **External Runtimes** | **None required** — `AeroDebrief.exe` is 100% self-contained |

---

## Direct Downloads & Checksum Verification

### Stable Release (`releases` channel)
- **Latest Stable `AeroDebrief.exe`:** [Download Latest Stable Release](https://github.com/shalevohad/aerodebrief-releases/releases/latest/download/AeroDebrief.exe)
- **Stable SHA-256 Checksums:** [`SHA256SUMS.txt` (Latest Stable)](https://github.com/shalevohad/aerodebrief-releases/releases/latest/download/SHA256SUMS.txt)
- **All Releases Page:** [Browse All Releases](https://github.com/shalevohad/aerodebrief-releases/releases)

### Rolling Beta Build (`beta` channel)
- **Latest Beta `AeroDebrief.exe`:** [Download Rolling Beta (`beta-latest`)](https://github.com/shalevohad/aerodebrief-releases/releases/download/beta-latest/AeroDebrief.exe)
- **Beta SHA-256 Checksums:** [`SHA256SUMS.txt` (`beta-latest`)](https://github.com/shalevohad/aerodebrief-releases/releases/download/beta-latest/SHA256SUMS.txt)

### Verify Your Download (PowerShell)
Before first launch, you can verify the integrity of `AeroDebrief.exe` against `SHA256SUMS.txt` in PowerShell:

```powershell
Get-FileHash .\AeroDebrief.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Confirm that the 64-character SHA-256 hash printed by `Get-FileHash` matches the hash listed in `SHA256SUMS.txt`.

---

## Installation & Quick Start

1. **Place the Executable:** Create a dedicated folder (for example `C:\AeroDebrief\`) and move `AeroDebrief.exe` into it.
2. **Launch AeroDebrief:** Double-click `AeroDebrief.exe`. If Windows SmartScreen prompts on a newly published build, click **More info** -> **Run anyway** after verifying the SHA-256 checksum above.
3. **System Tray & Dashboard:** AeroDebrief starts its local background daemon in the **Windows System Tray** (radar icon near your system clock) and automatically opens the **AeroDebrief Web Dashboard** in your default browser.
4. **Start Flying or Debriefing:**
   - Open **Connect Hub** to browse online DCS servers, connect to a live SRS/Tacview server, or import existing `.acmi` / `.zip.acmi` / `.aerodebrief.zip` recordings.
   - Right-click the **AeroDebrief System Tray icon** anytime to reopen the Web Dashboard, check for updates, toggle **Start with Windows**, or exit cleanly.

---

## Joining the Beta Team

Early-access builds and live recording capabilities during the Beta program use transparent workstation enrollment initiated directly from `AeroDebrief.exe`:

1. **Download & Launch `AeroDebrief.exe` First:**
   - Download `AeroDebrief.exe` above, place it in a permanent folder (such as `C:\AeroDebrief\`), and launch it so the System Tray daemon opens the **Workstation Beta Enrollment** screen in your browser.
2. **Submit Enrollment from AeroDebrief:**
   - Enter your **Full Name**, **Email**, and **Squadron / Unit** directly inside AeroDebrief and click **`Submit Enrollment`**—or click **`Open Registration Page`** inside AeroDebrief to complete your enrollment in the **[AeroDebrief Beta Enrollment Portal](https://aerodebrief-licensing.shalev-ohad.workers.dev/)** with your workstation token attached automatically.
3. **Approval Workflow:**
   - Your workstation starts in **`Pending`** status while reviewed by the AeroDebrief team. The dashboard checks automatically—or click **`Refresh Status`** once approved to unlock full access immediately.
4. **Switching Between `Release` and `Beta` Channels:**
   - Approved Beta testers can switch update channels anytime in **Daemon Manager / Settings** inside the Web Dashboard or from the **System Tray** update menu (`releases` for verified stable builds, `beta` for early-access features).

---

## Built-In Auto-Updates

AeroDebrief checks your selected distribution channel (`releases` or `beta`) at startup and periodically in the background:

- **Autonomous Silent Updates When Idle:** With **`Auto-Update When Idle`** enabled (available in the **Windows System Tray** checkmark menu and **Engine Settings**), AeroDebrief automatically downloads verified updates, validates the **SHA-256 checksum**, and applies the update with a silent background restart once the workstation is idle—never interrupting an active recording, archive save, scheduled sortie window, Whisper transcription, or open Debrief Studio session (deferring cleanly to **`Waiting for Idle`** until activity finishes).
- **Manual Update Control:** You can also check or trigger updates anytime from the **Windows System Tray** or Web Dashboard (**`Update & Restart Now`** or **`Later`**), with live download progress, SHA-256 verification before touching your installation, and automatic version confirmation after restart.

---

## Support AeroDebrief

If AeroDebrief helps your virtual squadron debrief missions and train sharper together, you can optionally support ongoing development on **[Buy Me a Coffee](https://buymeacoffee.com/shalevohad)**.

---

## End-to-End User Wiki Guides

Explore the complete operational documentation in the **[AeroDebrief User Wiki](https://github.com/shalevohad/aerodebrief-releases/wiki)**:

1. **[Wiki Home & Operational Overview](https://github.com/shalevohad/aerodebrief-releases/wiki/Home)** — How the System Tray Daemon, Connect Hub, and Debrief Studio fit together for pilots and instructors.
2. **[Installation & Beta Program Enrollment](https://github.com/shalevohad/aerodebrief-releases/wiki/Installation-and-Beta-Program-Enrollment)** — Step-by-step setup, app-initiated Beta enrollment, workstation approval states, and switching Release/Beta channels.
3. **[Live SRS & Tacview Recording](https://github.com/shalevohad/aerodebrief-releases/wiki/Live-SRS-and-Tacview-Recording)** — Connecting via Server Browser or Direct IP, multi-server recording, live DVR rewind, `Stop & Save` archiving, and illustrated Native Desktop Tacview Live Radio HUD sync.
4. **[Scheduled Recordings](https://github.com/shalevohad/aerodebrief-releases/wiki/Scheduled-Recordings)** — Automating squadron mission recordings with start/end windows in Connect Hub.
5. **[3D Tacview Debrief & Tactical Vectors](https://github.com/shalevohad/aerodebrief-releases/wiki/3D-Tacview-Debrief-and-Tactical-Vectors)** — Illustrated guide to the 2D Military Radar Scope, 3D DTM Terrain & Elevation Contours, 2D/3D Tactical BRAA/Slant-Range Ruler, `Shift` Laser Pointer, cameras, vectors, curtains, SAM domes, and Dogfight HUD.
6. **[Audio Studio & Radio Consent](https://github.com/shalevohad/aerodebrief-releases/wiki/Audio-Studio-and-Radio-Consent)** — Pinned Mix, auto-pinned control channels, `Mute All` & `SOLO`, Active Now vs History roster, DVR waveforms, and `NO-REC / MASKED` privacy protection.
7. **[Auto-Updates & Troubleshooting](https://github.com/shalevohad/aerodebrief-releases/wiki/Auto-Updates-and-Troubleshooting)** — Managing updates, `%APPDATA%\AeroDebrief` logs and archive folders, port/firewall tips, and FAQ.
8. **[Questions & Answers (Q&A)](https://github.com/shalevohad/aerodebrief-releases/wiki/Questions-and-Answers)** — Common questions about Beta enrollment, multi-user SRS & Tacview connections, voice privacy masking, archive sharing, and support.

---

*AeroDebrief `v1.0.11` (`beta`) — Last updated `2026-12-07T20:19:11Z`.*
