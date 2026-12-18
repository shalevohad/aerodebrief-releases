# AeroDebrief Privacy Policy

**Effective Date:** December 15, 2026  
**Last Updated:** December 18, 2026

This Privacy Policy explains what information **AeroDebrief** processes, why it is processed, where it is stored, and how you can revoke access or request complete deletion of your data.

---

## 1. Scope & Controller Contact

This Privacy Policy applies to:
- The **AeroDebrief** Windows desktop application and local browser dashboard (`AeroDebrief.exe`);
- The standalone **SquadronNode** multiplayer debrief server package;
- The **AeroDebrief Beta Enrollment & Licensing Portal**; and
- The official **AeroDebrief Discord Application & Bot** (OAuth2 sign-in, slash commands, role synchronization, and community support forums).

**Contact & Data Deletion Requests:**
- **Email:** [aerodebrief@shalevs.org](mailto:aerodebrief@shalevs.org)
- **Public Issue & Support Tracker:** [https://github.com/shalevohad/aerodebrief-releases/issues](https://github.com/shalevohad/aerodebrief-releases/issues)
- **Terms of Service:** [Terms of Service](https://github.com/shalevohad/aerodebrief-releases/wiki/Terms-of-Service)

---

## 2. Discord Data Processed & Strict Purpose Limitation

When you authenticate with Discord OAuth2 or interact with the official AeroDebrief Discord Application and Bot in an authorized Discord server, AeroDebrief processes **only** the minimum Discord data required to deliver the feature you requested, in strict compliance with the Discord Developer Terms of Service and Discord Developer Policy:

### 2.1 Discord Fields Processed
1. **Discord User ID (Snowflake) & Username / Global Display Name:** Used to link your Discord identity to your Closed Beta enrollment, squadron roster membership, or user-submitted bug report / feature request.
2. **Verified Email Address *(only when explicitly authorized during Beta Enrollment OAuth2)*:** Used solely to associate your Closed Beta registration and send optional enrollment status notifications if Discord Direct Messages are unavailable.
3. **Discord Guild (Server) Membership & Assigned Role IDs (`guilds.members.read`):** Used strictly to:
   - Verify membership in the official AeroDebrief Discord community for Closed Beta access and automatic **Beta Tester** / **Supporter** role synchronization;
   - Verify squadron guild membership and required pilot roles (`24-hour` signed squadron membership proof) for **SquadronNode** roster access, floating seat leases, and squadron Greenie Board / Carrier LSO records; and
   - Attribute user-submitted posts and replies in designated public **`#bug-reports`** and **`#feature-requests`** forum channels.
4. **Operational Notifications:** Sending automated enrollment decision notices, release announcements in `#announcements` / `#beta-releases`, and public `#roadmap` status updates.

### 2.2 Explicit Negative Guarantees (What AeroDebrief Never Does)
- AeroDebrief **never** accesses or stores your Discord password or two-factor authentication secrets.
- AeroDebrief **never** reads private Direct Messages (DMs) between users.
- AeroDebrief **never** joins, monitors, or records Discord voice channels.
- AeroDebrief **never** reads, logs, or indexes chat messages in unconfigured channels outside designated support forums (`#bug-reports` and `#feature-requests`) and explicit slash-command interactions.
- AeroDebrief **never** collects or stores payment card, banking, or PCI data (optional community contributions are processed externally by Buy Me a Coffee under their own privacy policy).
- AeroDebrief **never** sells, rents, brokers, or trades personal data or Discord data to third parties or advertisers.
- AeroDebrief **never** uses your Discord data, raw flight telemetry/ACMI files, coordinates, callsigns, or radio recordings to train external, shared, or commercial AI/ML models.
- **Optional Anonymized False-Positive Detector Feedback (*"Improve AeroDebrief performance"*):** Disclosed during first-run Onboarding and toggleable at any time in **Settings -> Tactical AI**. Only when this setting is enabled and an internet connection is available, explicitly marking a detected debrief event or AI finding as a **False Positive** uploads a strictly anonymized, zero-PII relative kinematic feature vector (relative 3D/horizontal/vertical separation, closure rate, 1,000 ft altitude band, generic airframe class, event kind, and closed-set reason code — with **zero** callsigns, usernames, coordinates, mission names, audio, or transcripts) to AeroDebrief's Cloudflare D1 telemetry endpoint solely to calibrate and improve AeroDebrief's deterministic detector accuracy. Disabling this setting immediately stops all cloud uploads while preserving full local False-Positive marking.

---

## 3. Desktop & Flight Debrief Data (Local-First Architecture)

AeroDebrief is architected around a **local-first** model so your flight sorties and squadron communications remain under your control on your own hardware:

1. **Local Flight Telemetry, Radio Audio & Offline AI (`%APPDATA%\AeroDebrief`):**
   - Flight `.acmi` / `.zip.acmi` / `.aerodebrief.zip` telemetry archives, DCS-SimpleRadioStandalone (DCS-SRS) audio recordings, local SQLite mission catalogs, optional offline Whisper speech transcripts, and optional offline local LLM tactical debrief summaries are stored locally on your workstation (or your squadron's self-hosted SquadronNode server), with optional local AI runtime tools stored in `%LOCALAPPDATA%\AeroDebrief\tools\strata`.
   - Optional hardware-tier first-launch and on-demand local AI setup can download verified open-weight models and local runtime tools tailored to your workstation's GPU VRAM, host RAM, and free disk space. Setup is transparent, non-blocking, immediately pauseable, cancelable, or permanently opt-outable (`Pause`, `Resume`, `Cancel`, `Skip & Don't Ask Again`), automatically pauses during active DCS World flights (Zero-AI Flight Mode), and runs **100% local offline inference** on your machine with **zero cloud uploads** of audio, transcripts, flight telemetry, or Discord data.
2. **Fail-Closed DCS-SRS `Allow Record` Privacy Enforcement:**
   - AeroDebrief automatically inspects every pilot's DCS-SRS `Allow Record` consent flag in real time. When a pilot opts out of recording in DCS-SRS, AeroDebrief enforces fail-closed `NO-REC` / `MASKED` voice redaction across recorded audio, waveforms, subtitles, and local Speech AI.
3. **Local Credential Protection (Windows DPAPI):**
   - Optional third-party integration credentials that you configure locally—such as your DCS account login for the server directory or HTTPS DCSServerBot REST API keys—are encrypted at rest on your Windows PC using **Windows Data Protection API (`DPAPI`, `CurrentUser` scope)** and are never transmitted to AeroDebrief licensing servers.
4. **Workstation Beta Enrollment & Cryptographic License Binding:**
   - When you enroll in the Closed Beta or activate a license lease, the AeroDebrief Licensing Service stores your enrollment email, chosen callsign/squadron label, linked Discord User ID, hostname label, request IP address (for abuse prevention and rate limiting), and an anonymous cryptographic ECDSA P-256 Proof-of-Possession public key / opaque device-binding token in Cloudflare D1 so signed license leases can be verified offline.
5. **User-Initiated Bug Reports & Diagnostic Bundles:**
   - Diagnostic logs are never uploaded automatically. Only when you explicitly submit a bug report does AeroDebrief generate a previewable diagnostic summary that automatically scrubs tokens, passwords, email addresses, and filesystem user paths before submission.

---

## 4. Data Sharing & Infrastructure Subprocessors

AeroDebrief shares data only with the essential infrastructure providers required to operate the service:
- **Cloudflare, Inc. (Workers, D1 & R2):** Hosts the AeroDebrief Beta Licensing Portal, OAuth2 session verification, P2P WebRTC room signaling (ephemeral SDP/ICE relay without recording media), encrypted tactical doctrine package delivery, and optional anonymized false-positive detector telemetry (only when *"Improve AeroDebrief performance"* is enabled).
- **GitHub, Inc.:** Hosts public release binaries (`shalevohad/aerodebrief-releases`), public documentation Wiki pages, and user-submitted bug reports / feature requests.
- **Discord Inc.:** Used for Discord OAuth2 authentication, guild/role verification, and official AeroDebrief Discord server bot interactions when initiated or authorized by you.
- **Hugging Face (`huggingface.co` / `*.hf.co`) & GitHub Releases (`github.com/Niko1221/Strata`):** Used solely for direct HTTPS downloads of optional open-weight local AI models and the optional local Strata runtime to your workstation during first-launch or on-demand local AI setup. These hosts receive standard HTTPS request metadata only (such as IP address, requested file path, and HTTP range/user-agent headers) and never receive flight telemetry, radio audio, transcripts, or Discord data.

---

## 5. Data Retention, Discord Deauthorization & Data Deletion Rights

### 5.1 Retention Periods
- **Local Workstation Data:** Retained solely on your PC (`%APPDATA%\AeroDebrief`) until you delete individual sorties, clear settings, or uninstall the application.
- **Licensing & Discord Binding Records:** Retained in Cloudflare D1 while your Closed Beta enrollment or license remains active, or as needed to enforce anti-abuse revocations, unless you request deletion.
- **Ephemeral Signaling & Auth Codes:** Short-lived OAuth2 PKCE codes (`60 seconds`) and collaborative WebRTC room signaling messages expire and are purged automatically.

### 5.2 Three-Step Self-Service Deauthorization & Complete Data Deletion
You have the right to access, correct, export, or delete your personal and Discord-linked data at any time:

1. **Step 1 — Revoke Discord OAuth2 Access Immediately (Self-Service):**  
   Open **Discord -> User Settings -> Authorized Apps -> AeroDebrief -> Deauthorize**. This immediately revokes AeroDebrief's OAuth2 access to your Discord account.
2. **Step 2 — Request Complete Server-Side Data Deletion:**  
   Send an email to **[aerodebrief@shalevs.org](mailto:aerodebrief@shalevs.org)** from your enrolled email address (or include your **Discord User ID / username**) requesting account and data deletion, or submit a deletion request via official support. We verify ownership and permanently delete your enrollment, license binding, and Discord-linked records from our servers within **30 days** (and typically within **7 days**).
3. **Step 3 — Delete Local Workstation Files Anytime (Self-Service):**  
   Delete individual mission archives inside AeroDebrief, click **`Remove Trust`** in `Engine Settings -> Health` to remove the localhost HTTPS certificate, or delete `%APPDATA%\AeroDebrief` on your Windows PC to erase all local recordings, SQLite databases, and DPAPI-protected credentials immediately.

---

## 6. Children's Privacy

AeroDebrief is intended for flight-simulation users aged **13 and older** (or the applicable minimum age of digital consent in your jurisdiction, in accordance with Discord's Terms of Service). AeroDebrief does not knowingly collect personal information from children under 13. If you believe a child under 13 has provided personal data, contact **[aerodebrief@shalevs.org](mailto:aerodebrief@shalevs.org)** so we can promptly delete it.

---

## 7. Security & Policy Updates

AeroDebrief protects data in transit and at rest using HTTPS/TLS encryption, Ed25519 and ECDSA P-256 cryptographic signatures, localhost-restricted X.509 Name Constraints, and Windows DPAPI local secret encryption.

We may update this Privacy Policy to reflect operational, legal, or regulatory changes. Material updates will update the **Last Updated** date at the top of this document and be published in the official public repository and User Wiki.
