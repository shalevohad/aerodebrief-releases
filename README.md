# AeroDebrief — Unified DCS World Tactical Flight, Cockpit ADVR & Radio Debriefing

> **Applicable Release:** `v1.6.3` (`releases` channel) • **Updated:** `2026-12-30T11:13:05Z`

**AeroDebrief** is an all-in-one tactical post-flight and live debriefing suite for **DCS World** pilots, flight leads, tactical controllers (AWACS / GCI / ATC / JTAC), LSOs, and virtual squadrons. It ships as a single self-contained Windows desktop application (**WebView2 App Shell** + **System Tray Daemon**) that synchronizes **2D/3D flight telemetry** (built-in **Native ACMI 2.2**, **Tacview**, or **Live DCS Olympus**), **Universal Invisible Cockpit ADVR**, **multi-channel SimpleRadio Standalone (SRS) radio comms**, **Collaborative Debrief V2 P2P Swarm**, **live DVR time-shift**, and **optional local offline AI**—with zero server-side mods required.

[![Release Version](https://img.shields.io/badge/Version-v1.6.3-0284C7)](#direct-downloads--checksum-verification)
[![Distribution Channel](https://img.shields.io/badge/Channel-releases-22C55E)](#joining-the-beta-team)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A)](#system-requirements)
[![User Wiki](https://img.shields.io/badge/Docs-User%20Wiki-38BDF8)](https://github.com/shalevohad/aerodebrief-releases/wiki)
[![Roadmap](https://img.shields.io/badge/Roadmap-v1.6.3%E2%86%92v2.2-F59E0B)](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap)
[![Discord Community](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/r4muumhX6)
[![Buy Me a Coffee](https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/shalevohad)

**Quick Navigation:** [Key Capabilities](#what-aerodebrief-does) • [Local AI & Hardware](#local-ai-features--hardware-requirements-whisper--tactical-reasoning-llm) • [System Requirements](#system-requirements) • [Downloads](#direct-downloads--checksum-verification) • [Quick Start](#installation--quick-start) • [Closed Beta](#joining-the-beta-team) • [Roadmap](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap) • [User Wiki](#end-to-end-user-wiki-guides) • [Terms of Service](https://github.com/shalevohad/aerodebrief-releases/wiki/Terms-of-Service) • [Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy)

---

## What AeroDebrief Does

### 1. 2D/3D Debrief Studio, Viewshed SAMs & Sensor Overlays
- **2D Military Radar & True 3D Globe:** Replay `.acmi`, `.zip.acmi`, and `.aerodebrief.zip` sorties—or stream live Tacview / DCS Olympus telemetry—across **13 DCS theaters** with always-on **3D DEM terrain**, **ONC/TPC aeronautical charts**, **Night / NVG / FLIR** debrief vision, **175° unrestricted underground camera**, outer-space starfield, and smooth GPU-draped solar terminator (**Solar lighting OFF by default**).
- **Aviation HUD, Viewshed SAMs & Unified `Display` Menu:** Navigate cleanly with the **Top-Center Aviation HUD Heading Tape** and **Flat-2D Corner HSI Dial**, collision-free **3-Track Bottom HUD**, and unified **3-Tab `Display` Menu** (`Map & SAMs`, `Labels`, `Trails & 3D`) with **`Default` / `Clean` / `Custom` / `MY PRESETS`**. Terrain-masked **Viewshed-Only SAMs** (`Auto (PRI)` / `20k ft`, EWR excluded from WEZ by default) pair with opt-in **Terrain-Draped 3D Dashed Max-Range Rings** and 4 independent DCS Aviation overlays (`Airports`, `Heliports`, `Runways`, `Navaids`).
- **60fps 3D Motion, Optics & F-15E Radar Footprints:** Enjoy **60fps pooled dynamic tactical lines**, **world-anchored altitude curtains**, **orthonormal 3D orientation** (geodetic yaw + weapon terminal AoA), **Close-Up Follow Zoom (`23.5`)** with **DEM Camera Clearance** and seamless **`FOLLOW -> FREE` handoff**, curated `.glb` 3D airframes/ground/naval/weapon models, **TGP FOV / Laser / IR Pointer / Head-Look Ray** overlays, and **F-15E AN/APG-70 SAR & A/G Radar Ground Footprints** (2D/3D + WSO fusion).
- **Carrier LSO Station & Split-with-Map `Brief & Grade`:** Switch seamlessly between **`Tactical Map`**, **`Carrier LSO`** (4-camera PLAT/LSO/ILARTS/Wire PTZ rig, 7-class hull calibration, `Pattern Flow` timeline, safety conflict detectors & persistent Greenie Board), and **`Brief & Grade`** (split-with-map Tactical AI debrief, deterministic kinematics, and **Plan-vs-Actual** comparison against `.dtc` / `.cf` / `.miz` plans and **USMTF `MISREP`**).

### 2. Universal Invisible ADVR & Cockpit Cinema Theatre
- **Zero-Window 2D & VR Capture:** Hardware-accelerated AV1 and H.264 CMAF cockpit display & HMD recording across **2D** (Windows Graphics Capture) and **VR** (opt-in OpenXR) with **Auto-Attach / Auto-Detach Virtual Display** (Smart Free-Edge placement) and **Master Arm auto-record**.
- **Cockpit Cinema Theatre & Multi-PiP:** Review synchronized cockpit MFDs, HUD, and HMD feeds in **`HMD Full`**, **`Cockpit T-Stack`**, **`Multi-Ship Wall`**, **`Floating`**, or **`Split Map`** layouts—plus up to 6 independent PiPs and authentic per-airframe symbolic avionics (`RWR`, `DED`, `Switches`, `Config`).

### 3. Multi-Channel SRS Radio, Audio Studio & Consent Protection
- **Multi-Frequency Studio & 2× Spectral Analyzer:** Capture and replay every radio frequency, **MIDS Link-16**, and multi-crew intercom (`ICS`) simultaneously with `PINNED MIX`, **`Solo Comms`** speaker isolation, **`Cockpit Exclusive`** multi-band listening, live **`Radio FX`**, **procedural RWR audio**, **2× Spectral Analyzer**, **`Clash Radar`**, and **`Skip Gap`** timeline controls.
- **Privacy-First Radio Consent:** Automatically enforces each pilot's SRS `Allow Record` setting with fail-closed `NO-REC` / `MASKED` digital scrambled-radio voice redaction across audio, waveforms, subtitles, and Speech AI.

### 4. Native ACMI 2.2, Live DCS Olympus, Continuous Recording & Collab V2
- **Works Without Tacview Installed:** Built-in **Native ACMI 2.2 Telemetry Recorder** (`Auto` / `Native Always` / `Tacview Only`) plus **Live DCS Olympus + SRS** telemetry streaming (with transient RAM-only Basic Auth unlock) and automatic merged `.zip.acmi` archiving.
- **Continuous Multi-Server Capture & Stitcher:** Supervise up to **8** live DCS/SRS servers simultaneously via the ED Server Browser, **DCSServerBot REST**, or Direct IP/LAN, plus **Scheduled Recordings**. Includes DCS-passworded SRS auto-record, keepalive across briefing/re-slot transitions, empty-fragment suppression, **Audio/ACMI/ADVR Stitcher** dead-time gap compaction, and **Permanent Archive Deletion**.
- **Collaborative Debrief V2 P2P Swarm:** Host or join live group debrief rooms with synchronized studio viewing (**`Collab-Sync-By-Default`**), personal per-pilot `Labels`, **Stage-1 `Free Cam`**, **Stage-2 `Solo Break-Away`**, and automatic wingman cockpit/ADVR layer federation.

### 5. Native Desktop App Shell & Opt-In Local AI Suite
- **Native Desktop App Shell (WebView2) & Silent Auto-Updates:** Single self-contained executable with 60-second onboarding & auto-discovery, **1-Click Discord PKCE SSO**, and SHA-256 verified idle auto-updates (`Auto-Update When Idle`).
- **Whisper Speech AI & Tactical Reasoning LLM:** 100% offline speech transcription (single-model **Vulkan GPU VRAM cap** + automatic **CPU fallback**) and local LLM tactical mission debriefing—both disabled by default and automatically paused whenever you are flying in DCS (**Zero-AI Flight Mode**).

---

## Local AI Features & Hardware Requirements (Whisper + Tactical Reasoning LLM)

Both AI engines are **100% optional, disabled by default, and run completely offline on your PC**—no cloud accounts, subscriptions, or external API keys are required. When enabled, **Zero-AI Flight Mode** automatically pauses AI workloads while you are actively flying in DCS World so your simulator FPS stays untouched.

All AI models can be stored in a **configurable storage folder** and removed anytime with **1-click delete** in `Engine Settings`.

### Whisper Speech AI (Live & Archive Radio Transcription + Subtitles)
Runs locally via **Vulkan GPU** acceleration with a **single-model VRAM cap** and automatic **CPU fallback** on systems without a dedicated GPU or when VRAM is constrained.

| Whisper Model | Disk Space | System RAM | Vulkan GPU VRAM *(Optional)* | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **`Base`** | `142 MB` | `~0.5 GB` | `~0.5 GB` *(or CPU)* | Fast lightweight English comms on any PC |
| **`Small`** *(Recommended)* | `465 MB` | `~1.0 GB` | `~1.0 GB` *(or CPU)* | Best speed/accuracy balance for English brevity |
| **`Medium.en`** | `539 MB` | `~1.5 GB` | `~1.5 GB` *(or CPU)* | Higher-accuracy English-only radio calls |
| **`Large-v3 Q5_0`** | `1.03 GB` | `~2.0–2.5 GB` | `~2.0–2.5 GB` *(or CPU)* | Multilingual squadrons & noisy radio channels |
| **`Large-v3-Turbo` / Hebrew `ivrit.ai`** | `1.55 GB` | `~2.5–3.0 GB` | `~3.0–4.0 GB` *(or CPU)* | High-speed multilingual or native Hebrew transcription |

### Tactical Reasoning LLM (Post-Flight Tactical Analysis)
Local LLM reasoning requires **16 GB total system RAM minimum**. On PCs with **under 16 GB RAM**, AeroDebrief runs **deterministic kinematics analysis only** (`0 MB` extra model storage or VRAM required).

| Tactical AI Model | Disk Space *(incl. 133 MB embedder)* | System RAM | GPU VRAM | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`Qwen3 4B Q4_K_M`** | `~2.6 GB` | `16 GB` min | `4+ GB` VRAM *(or CPU)* | Lightweight starter model for mid-range GPUs or CPU-only |
| **`Qwen3 8B Q4_K_M`** *(Recommended)* | `~5.2 GB` | `16–32 GB` | `6+ GB` free VRAM *(8 GB+ GPU)* | Best tactical debrief quality & speed for most DCS rigs |
| **`Qwen4 35B-A3B MoE Q4_K_M`** *(High-End)* | `~37.5 GB` | `64 GB` | `12–24 GB` VRAM *(hybrid)* | Maximum depth for enthusiast workstations |

---

## System Requirements

| Component | Base App (No AI) | + Whisper Speech AI | + Tactical AI Reasoning |
| :--- | :--- | :--- | :--- |
| **OS** | Windows 10 (1903+) / Windows 11 (64-bit x64) | Windows 10/11 (64-bit x64) | Windows 10/11 (64-bit x64) |
| **Desktop Shell / Browser** | Built-in **WebView2 Desktop App Shell** *(or Edge, Chrome, Brave, Firefox with WebGL 2)* | Same | Same |
| **System RAM** | `8 GB` min (`16 GB` recommended for large 3D sorties & ADVR) | `8–16 GB` (`+0.5–3 GB` active) | **`16 GB` minimum** (`32–64 GB` for 8B/35B) |
| **GPU / VRAM** | Any WebGL 2 GPU *(hardware encoder recommended for ADVR)* | Optional Vulkan GPU (`0.5–4 GB` VRAM cap) or CPU | `4+ GB` VRAM (`8 GB+` GPU recommended for 8B) |
| **Disk Space** | `500 MB` + mission archives / ADVR clips | `+142 MB` to `+1.55 GB` per model | `+2.6 GB` to `+37.5 GB` *(configurable folder)* |
| **External Runtimes** | **None required** — 100% self-contained *(Tacview optional)* | **None required** | **None required** |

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
```powershell
Get-FileHash .\AeroDebrief.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```
Confirm that the 64-character SHA-256 hash matches `SHA256SUMS.txt`.

---

## Installation & Quick Start

1. **Place the Executable:** Create a dedicated user-writable folder (such as `C:\AeroDebrief\`) and move `AeroDebrief.exe` into it.
2. **Launch AeroDebrief:** Double-click `AeroDebrief.exe`. If Windows SmartScreen prompts on a newly published build, click **More info** -> **Run anyway** after verifying the SHA-256 checksum above.
3. **First-Launch Local HTTPS Trust (One-Time Prompt):**
   - On first launch, AeroDebrief automatically installs its per-user localhost-only certificate (`AeroDebrief Local Root CA`) so the desktop shell and local browser open `https://localhost:5001` with **zero security warnings**.
   - Click **Yes** once on the standard Windows certificate confirmation prompt. It requires **no administrator rights**, is cryptographically restricted via **X.509 Name Constraints** exclusively to `localhost`, `127.0.0.1`, and `::1` (cannot sign any external website), and can be revoked anytime in 1 click via **`Remove Trust`** in `Engine Settings → Health`.
4. **60-Second Onboarding & Native Desktop App Shell:** AeroDebrief opens directly inside its **Native Desktop App Shell (WebView2)** while running its background recorder in the **Windows System Tray**. Follow the guided **60-Second Onboarding** wizard to auto-discover your DCS World folders, optional Tacview installation, storage location, and optional Native ACMI 2.2 / ADVR hooks.
5. **Start Flying or Debriefing:** Use **Connect Hub** to browse live DCS servers, connect via Direct IP/LAN (SRS, Tacview, or Live DCS Olympus), host/join a **Collaborative Debrief V2** room, or open `.acmi` / `.zip.acmi` / `.aerodebrief.zip` recordings.

---

## Joining the Beta Team

Joining the AeroDebrief Closed Beta uses **1-Click Discord PKCE SSO** combined with mandatory administrator approval through the official **[AeroDebrief Discord server](https://discord.gg/r4muumhX6)**:

1. **Join the AeroDebrief Discord Server:** Open **[https://discord.gg/r4muumhX6](https://discord.gg/r4muumhX6)** and run **`/apply-beta`** in **`#beta-onboarding`**.
2. **Launch `AeroDebrief.exe` & Click `Sign in with Discord`:** Complete the 1-click **Discord PKCE SSO** sign-in directly from the app.
3. **Wait for Admin Approval (`Pending` → `Approved`):** New enrollments immediately display the **"Waiting for Beta Program Approval"** screen until reviewed by an administrator. Once approved, you receive a private **Discord DM** and AeroDebrief unlocks automatically (or click **`Refresh Status`**).
4. **Switching Channels:** Approved Beta testers can switch anytime between **`releases`** (stable) and **`beta`** (early access) in **Engine Settings** or the **System Tray** menu.

---

## Discord Community & Support Channels

Join the official **[AeroDebrief Discord](https://discord.gg/r4muumhX6)** for updates, support, and squadron feedback:

- **`#releases`** — Official stable release announcements & changelogs
- **`#beta-releases`** — Closed Beta build updates & changelogs
- **`#roadmap`** — Live development progress tracker linked to release changelogs
- **`#beta-onboarding`** — Run `/apply-beta` to join the Closed Beta
- **`#bug-reports`** — Forum for beta bug reports & troubleshooting
- **`#feature-requests`** — Suggest and vote on upcoming tactical debrief features
- **`#faq`** — Frequently asked questions and quick setup answers

---

## Built-In Auto-Updates

- **Autonomous Silent Updates When Idle:** With **`Auto-Update When Idle`** enabled (default), AeroDebrief downloads verified updates, validates the **SHA-256 checksum**, and applies them silently once your PC is idle—deferring cleanly to **`Waiting for Idle`** if a recording, archive save, scheduled sortie, Whisper job, or Debrief Studio session is active.
- **Manual Control:** Check or trigger updates anytime from the **Windows System Tray** or Desktop Dashboard (**`Update & Restart Now`** or **`Later`**).

---

## Support AeroDebrief

If AeroDebrief helps your virtual squadron debrief missions and train sharper together, you can optionally support ongoing development on **[Buy Me a Coffee](https://buymeacoffee.com/shalevohad)**.

---

## End-to-End User Wiki Guides

Explore the full operational documentation in the **[AeroDebrief User Wiki](https://github.com/shalevohad/aerodebrief-releases/wiki)**:

1. **[Wiki Home & Operational Overview](https://github.com/shalevohad/aerodebrief-releases/wiki/Home)** — How the Native Desktop App Shell, System Tray Daemon, Connect Hub, Debrief Studio, ADVR Cinema, Carrier LSO, and Collab V2 fit together.
2. **[Installation & Beta Program Enrollment](https://github.com/shalevohad/aerodebrief-releases/wiki/Installation-and-Beta-Program-Enrollment)** — Native Desktop App Shell (WebView2), 60-second onboarding & auto-discovery, 1-Click Discord PKCE SSO + Admin Approval (`Pending` → `Approved`), Virtual Display/ADVR setup, and channel switching.
3. **[Live SRS & Tacview Recording](https://github.com/shalevohad/aerodebrief-releases/wiki/Live-SRS-and-Tacview-Recording)** — Native ACMI 2.2 Recorder (no Tacview required), Live DCS Olympus + SRS merged archiving, continuous server recording continuity, Audio/ACMI/ADVR Stitcher, Permanent Archive Deletion, Universal Invisible ADVR, and Native Desktop Tacview Sync.
4. **[Scheduled Recordings](https://github.com/shalevohad/aerodebrief-releases/wiki/Scheduled-Recordings)** — Automating unattended squadron mission captures in Connect Hub with continuous recording continuity.
5. **[3D Tacview Debrief & Tactical Vectors](https://github.com/shalevohad/aerodebrief-releases/wiki/3D-Tacview-Debrief-and-Tactical-Vectors)** — Top-Center HUD Heading Tape & Corner HSI Dial, Viewshed-Only SAMs & Terrain-Draped 3D Dashed Rings, 3-Track Bottom HUD & Unified 3-Tab `Display` Menu + Presets, 60fps tactical lines & altitude curtains, TGP/IR/Head-Look & F-15E SAR/A-G Radar footprints, ADVR Cockpit Cinema Theatre, Carrier LSO Station, `Brief & Grade`, and Collaborative Debrief V2.
6. **[Audio Studio & Radio Consent](https://github.com/shalevohad/aerodebrief-releases/wiki/Audio-Studio-and-Radio-Consent)** — Pinned Mix, `Solo Comms`, MIDS Link-16, procedural RWR audio, `Skip Gap`, 2× Spectral Analyzer, Clash Radar, Whisper Speech AI (VRAM cap + CPU fallback + Zero-AI Flight Mode), and `NO-REC / MASKED` privacy protection.
7. **[Auto-Updates & Troubleshooting](https://github.com/shalevohad/aerodebrief-releases/wiki/Auto-Updates-and-Troubleshooting)** — Idle auto-updates, Discord SSO `Pending` approval, ADVR Virtual Display & VR mirror, Whisper VRAM/CPU fallback, Live DCS Olympus Basic Auth unlock, Permanent Mission Deletion, and Local HTTPS trust.
8. **[Questions & Answers (Q&A)](https://github.com/shalevohad/aerodebrief-releases/wiki/Questions-and-Answers)** — Common questions about Native ACMI 2.2 & DCS Olympus, ADVR Cockpit Cinema Theatre, Collaborative Debrief V2, F-15E radar & TGP overlays, Carrier LSO Station, Discord SSO approval, and local AI hardware.
9. **[Product Roadmap (`v1.6.3` → `v2.2`)](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap)** — Shipped `v1.6.3` capabilities and upcoming milestones through `v2.0 GA` (Licensing, Logbooks & Code Signing) and `v2.1`–`v2.2` (Live DVR & Falcon BMS).
10. **[Terms of Service](https://github.com/shalevohad/aerodebrief-releases/wiki/Terms-of-Service)** — Usage terms, license scope, acceptable use, non-affiliation disclaimer, and `"AS IS"` simulation-only notice ([Markdown mirror](TERMS_OF_SERVICE.md)).
11. **[Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy)** — Local-first data architecture, Discord OAuth2 & Bot data processing, SRS `Allow Record` consent protection, and 3-step self-service deauthorization & deletion ([Markdown mirror](PRIVACY_POLICY.md)).

---

*AeroDebrief `v1.6.3` (`releases`) — Last updated `2026-12-30T11:13:05Z`.*
