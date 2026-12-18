# AeroDebrief — Unified DCS World Tactical Flight & Radio Debriefing

> **Applicable Release:** `v1.5.2` (`releases` channel) • **Updated:** `2026-12-18T08:47:42Z`

**AeroDebrief** is an all-in-one tactical post-flight and live debriefing suite for **DCS World** pilots, flight leads, tactical controllers (AWACS / GCI / ATC / JTAC), and virtual squadrons. It ships as a single self-contained Windows application that synchronizes **2D/3D Tacview flight telemetry**, **multi-channel SimpleRadio Standalone (SRS) radio comms**, **live DVR time-shift**, and **optional local offline AI**—with zero server-side mods required.

[![Release Version](https://img.shields.io/badge/Version-v1.5.2-0284C7)](#direct-downloads--checksum-verification)
[![Distribution Channel](https://img.shields.io/badge/Channel-releases-22C55E)](#joining-the-beta-team)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A)](#system-requirements)
[![User Wiki](https://img.shields.io/badge/Docs-User%20Wiki-38BDF8)](https://github.com/shalevohad/aerodebrief-releases/wiki)
[![Roadmap](https://img.shields.io/badge/Roadmap-v1.1%E2%86%92v2.2-F59E0B)](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap)
[![Discord Community](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/r4muumhX6)
[![Buy Me a Coffee](https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/shalevohad)

**Quick Navigation:** [Key Capabilities](#what-aerodebrief-does) • [Local AI & Hardware](#local-ai-features--hardware-requirements-whisper--tactical-reasoning-llm) • [System Requirements](#system-requirements) • [Downloads](#direct-downloads--checksum-verification) • [Quick Start](#installation--quick-start) • [Closed Beta](#joining-the-beta-team) • [Roadmap](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap) • [User Wiki](#end-to-end-user-wiki-guides) • [Terms of Service](https://github.com/shalevohad/aerodebrief-releases/wiki/Terms-of-Service) • [Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy)

---

## What AeroDebrief Does

### 1. 2D Radar & 3D Globe Debrief Studio
- **2D Military Radar & True 3D Globe:** Replay `.acmi`, `.zip.acmi`, and `.aerodebrief.zip` sorties—or stream live Tacview telemetry—with a crisp 2D radar scope default, seamless 3D orbital globe projection, and 3D DEM terrain across 13 DCS theaters.
- **Tactical Symbology & Overlays:** Inspect 3D aircraft/helicopter & weapon silhouettes with coalition coloring, 3D SAM threat domes & 2D footprints, DTM-draped Bullseye with live cursor Lat/Lon & BRAA HUD, and independent DCS Aviation overlays (`Airports`, `Heliports`, `Runways`, `Navaids`).
- **Briefing & Engagement Tools:** Use `Free Orbit`, `Follow Unit`, `Cockpit (F5)`, and `Dogfight` (`Swap Pri/Sec`) cameras, 2D/3D BRAA/Slant-Range ruler, `Shift` Laser Pointer, Heading/Velocity/LOS vectors, Altitude curtains, and one-click bidirectional **Native Tacview Desktop Sync**.

### 2. Multi-Channel SRS Radio & DVR
- **Multi-Frequency Studio:** Capture and replay every radio frequency and multi-crew intercom (`ICS`) simultaneously with pinned priority networks, pilots-per-frequency chips, **`Solo Comms`** speaker isolation, and live **`Radio FX`**.
- **Comms Log, Clash Radar & DVR:** Scrub a color-coded multi-peak DVR waveform with live spectral analysis, detect stepped-on transmissions (`Clash Radar`), and follow transmissions via the Comms Log vertical time rail.
- **Privacy-First Radio Consent:** Automatically honors each pilot's SRS `Allow Record` setting with fail-closed `NO-REC` / `MASKED` voice redaction across audio, waveforms, subtitles, and Speech AI.

### 3. Multi-Server Live Recording & Auto-Updates
- **Background System Tray Daemon:** Supervise and record up to **8** live DCS/SRS servers simultaneously via the ED Server Browser (5-minute auto-refresh) or Direct IP/LAN, plus unattended **Scheduled Recordings**—closing your browser tab never interrupts a recording.
- **Self-Contained Single EXE & Idle Auto-Updates:** Zero external runtimes, codecs, or database installers. SHA-256 verified updates stage in the background and apply silently when idle (`Auto-Update When Idle`), never interrupting active recordings or debriefs.

### 4. Opt-In Local AI Suite
- **Whisper Speech AI & Tactical Reasoning:** Optional, 100% offline speech transcription, live/archive subtitles, spoken-word search, and local LLM tactical mission debriefing—all disabled by default and automatically paused whenever you are flying in DCS (**Zero-AI Flight Mode**).

---

## Local AI Features & Hardware Requirements (Whisper + Tactical Reasoning LLM)

Both AI engines are **100% optional, disabled by default, and run completely offline on your PC**—no cloud accounts, subscriptions, or external API keys are required. When enabled, **Zero-AI Flight Mode** automatically pauses AI workloads while you are actively flying in DCS World so your simulator FPS stays untouched.

All AI models can be stored in a **configurable storage folder** and removed anytime with **1-click delete** in `Engine Settings`.

### Whisper Speech AI (Live & Archive Radio Transcription + Subtitles)
Runs locally via **Vulkan GPU** acceleration with automatic **CPU fallback** on systems without a dedicated GPU.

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
| **Browser** | Edge, Chrome, Brave, or Firefox (WebGL 2) | Same | Same |
| **System RAM** | `8 GB` min (`16 GB` recommended for large 3D sorties) | `8–16 GB` (`+0.5–3 GB` active) | **`16 GB` minimum** (`32–64 GB` for 8B/35B) |
| **GPU / VRAM** | Any WebGL 2 GPU | Optional Vulkan GPU (`0.5–4 GB` VRAM) or CPU | `4+ GB` VRAM (`8 GB+` GPU recommended for 8B) |
| **Disk Space** | `500 MB` + mission archives | `+142 MB` to `+1.55 GB` per model | `+2.6 GB` to `+37.5 GB` *(configurable folder)* |
| **External Runtimes** | **None required** — 100% self-contained | **None required** | **None required** |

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
   - On first launch, AeroDebrief automatically installs its per-user localhost-only certificate (`AeroDebrief Local Root CA`) so your browser opens `https://localhost:5001` with **zero security warnings**.
   - Click **Yes** once on the standard Windows certificate confirmation prompt. It requires **no administrator rights**, is cryptographically restricted via **X.509 Name Constraints** exclusively to `localhost`, `127.0.0.1`, and `::1` (cannot sign any external website), and can be revoked anytime in 1 click via **`Remove Trust`** in `Engine Settings → Health`.
4. **System Tray & Web Dashboard:** AeroDebrief runs quietly in the **Windows System Tray** (radar icon near your clock) and automatically opens the **Web Dashboard** in your browser.
5. **Start Flying or Debriefing:** Use **Connect Hub** to browse live DCS servers, connect via Direct IP/LAN, or import `.acmi` / `.zip.acmi` / `.aerodebrief.zip` recordings.

---

## Joining the Beta Team

Joining the AeroDebrief Closed Beta is **exclusively through the official [AeroDebrief Discord server](https://discord.gg/r4muumhX6)** (direct enrollment without joining Discord first is not supported):

1. **Join the AeroDebrief Discord Server:** Open **[https://discord.gg/r4muumhX6](https://discord.gg/r4muumhX6)**.
2. **Apply in `#beta-onboarding` with `/apply-beta`:** Run **`/apply-beta`** in **`#beta-onboarding`** to verify your Discord membership and unlock the Closed Beta download and workstation registration flow.
3. **Launch `AeroDebrief.exe` & Link Your Workstation:** Launch `AeroDebrief.exe` from a permanent folder (e.g., `C:\AeroDebrief\`), click **`Open Registration Page`**, and submit for admin approval. Once approved, you will receive a private **Discord DM** and AeroDebrief will unlock automatically (or click **`Refresh Status`**).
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
- **Manual Control:** Check or trigger updates anytime from the **Windows System Tray** or Web Dashboard (**`Update & Restart Now`** or **`Later`**).

---

## Support AeroDebrief

If AeroDebrief helps your virtual squadron debrief missions and train sharper together, you can optionally support ongoing development on **[Buy Me a Coffee](https://buymeacoffee.com/shalevohad)**.

---

## End-to-End User Wiki Guides

Explore the full operational documentation in the **[AeroDebrief User Wiki](https://github.com/shalevohad/aerodebrief-releases/wiki)**:

1. **[Wiki Home & Operational Overview](https://github.com/shalevohad/aerodebrief-releases/wiki/Home)** — How the System Tray Daemon, Connect Hub, and Debrief Studio fit together.
2. **[Installation & Beta Program Enrollment](https://github.com/shalevohad/aerodebrief-releases/wiki/Installation-and-Beta-Program-Enrollment)** — Setup, first-launch HTTPS trust, Discord-only Closed Beta enrollment (`#beta-onboarding` / `/apply-beta`), and channel switching.
3. **[Live SRS & Tacview Recording](https://github.com/shalevohad/aerodebrief-releases/wiki/Live-SRS-and-Tacview-Recording)** — Multi-server recording, live DVR rewind, `Stop & Save` archiving, and Native Desktop Tacview sync.
4. **[Scheduled Recordings](https://github.com/shalevohad/aerodebrief-releases/wiki/Scheduled-Recordings)** — Automating unattended squadron mission captures in Connect Hub.
5. **[3D Tacview Debrief & Tactical Vectors](https://github.com/shalevohad/aerodebrief-releases/wiki/3D-Tacview-Debrief-and-Tactical-Vectors)** — 2D Military Radar Scope, 3D Globe & DEM Terrain, BRAA Ruler, `Shift` Laser Pointer, cameras, vectors, SAM domes, and Dogfight HUD.
6. **[Audio Studio & Radio Consent](https://github.com/shalevohad/aerodebrief-releases/wiki/Audio-Studio-and-Radio-Consent)** — Pinned Mix, `Solo Comms`, DVR waveforms, Spectral Analyzer, Clash Radar, Whisper Speech AI, and `NO-REC / MASKED` privacy protection.
7. **[Auto-Updates & Troubleshooting](https://github.com/shalevohad/aerodebrief-releases/wiki/Auto-Updates-and-Troubleshooting)** — Idle auto-updates, `%APPDATA%\AeroDebrief` folders, local HTTPS trust, and FAQ.
8. **[Questions & Answers (Q&A)](https://github.com/shalevohad/aerodebrief-releases/wiki/Questions-and-Answers)** — Common questions about Beta enrollment, local AI hardware, multi-user connections, privacy masking, and archive sharing.
9. **[Product Roadmap (`v1.1` → `v2.2`)](https://github.com/shalevohad/aerodebrief-releases/wiki/Roadmap)** — Upcoming milestones (`v1.1` P2P Swarm Collab, `v1.2` `SquadronNode` & Native ACMI 2.2 Superset, `v2.0 GA` Licensing & Logbooks, `v2.1`–`v2.2` Live DVR & Falcon BMS).
10. **[Terms of Service](https://github.com/shalevohad/aerodebrief-releases/wiki/Terms-of-Service)** — Usage terms, license scope, acceptable use, non-affiliation disclaimer, and `"AS IS"` simulation-only notice ([Markdown mirror](TERMS_OF_SERVICE.md)).
11. **[Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy)** — Local-first data architecture, Discord OAuth2 & Bot data processing, SRS `Allow Record` consent protection, and 3-step self-service deauthorization & deletion ([Markdown mirror](PRIVACY_POLICY.md)).

---

*AeroDebrief `v1.5.2` (`releases`) — Last updated `2026-12-18T08:47:42Z`.*
