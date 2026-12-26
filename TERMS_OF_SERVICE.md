# AeroDebrief Terms of Service

**Effective Date:** December 15, 2026  
**Last Updated:** December 22, 2026

Please read these Terms of Service ("Terms") carefully before installing, accessing, or using **AeroDebrief**, **SquadronNode**, the **AeroDebrief Beta Enrollment & Licensing Portal**, or the official **AeroDebrief Discord Application & Bot** (collectively, the "Service").

---

## 1. Acceptance of Terms & Discord Policy Compliance

By downloading, installing, registering for, or using AeroDebrief or interacting with the official AeroDebrief Discord Application and Bot, you agree to be bound by these Terms and our [Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy).

When using Discord-connected features (including Discord OAuth2 sign-in, slash commands, role verification, or community forum synchronization), you must also comply with the [Discord Terms of Service](https://discord.com/terms) and [Discord Community Guidelines](https://discord.com/guidelines). You must be at least **13 years of age** (or the minimum age of digital consent in your jurisdiction) to use the Service.

---

## 2. License Grant, Commercial GA & Evaluation Program Access

Subject to your continuous compliance with these Terms and the AeroDebrief Commercial End-User License Agreement (`EULA.md`), AeroDebrief grants you a **personal, limited, non-exclusive, non-transferable, non-sublicensable, revocable license** to install and use the distributed AeroDebrief application and SquadronNode binaries solely for personal or virtual-squadron flight-simulation debriefing and training.

- **Evaluation, Closed Beta & Commercial GA Tiers:** Evaluation and Closed Beta enrollments are provided on a revocable evaluation basis, while Commercial Single-Seat and Commercial Squadron Edition licenses are governed by `EULA.md` and your active signed license lease. Feature tiers and leases may be modified, rate-limited, suspended, or revoked for security, operational, or policy breaches.
- **Workstation & Seat Limits:** License leases and squadron floating seats may only be used on authorized workstations/servers in accordance with `EULA.md` and your assigned enrollment or squadron tier.

---

## 3. Acceptable Use & Security Restrictions

You agree **not** to, and not to assist or permit others to:
1. Reverse engineer, decompile, disassemble, tamper with, or bypass AeroDebrief's Ed25519 / ECDSA P-256 license verification, device Proof-of-Possession binding, or encrypted doctrine protections, except to the narrow extent expressly permitted by mandatory applicable law;
2. Circumvent, disable, or tamper with DCS-SimpleRadioStandalone (`DCS-SRS`) **`Allow Record`** pilot consent flags or AeroDebrief's `NO-REC` / `MASKED` voice-privacy protections;
3. Probe, flood, scrape, abuse, or attempt unauthorized access against the AeroDebrief Licensing Service, WebRTC signaling relay, GitHub issue relay, or Discord Bot endpoints;
4. Use AeroDebrief or its Discord integration to transmit malware, spam, harassment, unlawful content, or unauthorized automated abuse; or
5. Misrepresent your identity, squadron affiliation, or ownership of a Discord account or workstation during enrollment or data-deletion requests; or
6. Scrape, harvest, automate bulk collection of, bypass `avtrMissionKey` or `X-AeroDebrief-Stream-Grant` access controls on, or publicly or commercially redistribute other pilots' federated ADVR (AeroDebrief Digital Video Recorder) cockpit recordings or streams without explicit permission.

---

## 4. Multiplayer Recording & User Content Responsibility

AeroDebrief enables users and virtual squadrons to record and analyze flight-simulation telemetry (`.acmi`) and multiplayer radio audio (`DCS-SRS`) on servers they connect to.

- **Your Responsibility:** You are solely responsible for complying with the rules of any multiplayer server or virtual squadron you record on, as well as all applicable local, national, or international laws regarding audio communication consent and data sharing when exporting or distributing mission archives (`.aerodebrief.zip` / `.zip.acmi`).
- **Federated ADVR & Self-Hosted `SquadronNode` Operator Responsibility:** When using optional federated ADVR sharing or operating a self-hosted `SquadronNode` server, you warrant that shared captures consist strictly of lawful desktop flight-simulation cockpit displays and HUD/HMD views (never real-world restricted, confidential, or infringing third-party media). Virtual squadrons operating self-hosted `SquadronNode` servers are solely responsible for server access control, content retention, privacy/consent compliance, and deletion requests for data hosted on their own infrastructure.
- **Ownership of Your Archives:** You retain ownership of the mission telemetry and audio archives you record locally on your workstation or self-hosted SquadronNode server.

---

## 5. Intellectual Property & Open-Source / Third-Party Assets

AeroDebrief software, branding, visual design, documentation, and compiled packages are proprietary commercial software owned by the AeroDebrief creator and licensors (`LICENSE` and `EULA.md`) and are protected by applicable copyright and intellectual property laws.

AeroDebrief incorporates permissive open-source software libraries, dual-licensed components under explicit MIT License election (`jszip`), redistributable platform runtimes, and curated Creative Commons (`CC0 1.0` and `CC BY 4.0`) 3D tactical models whose original authors, licenses, and modification notices are credited in `THIRD_PARTY_NOTICES.md` in accordance with their respective license terms.

Optional third-party local AI runtimes (including **Strata**) and open-weight machine-learning models (including **`whisper.cpp`**, **`ivrit.ai`**, **BAAI BGE**, **Qwen**, and **Prism ML Bonsai**) downloaded during optional first-launch setup or on demand are independent third-party works not bundled with AeroDebrief. They are downloaded directly to your workstation from their upstream repositories and remain governed by their respective permissive `MIT` or `Apache-2.0` licenses and copyright notices credited in `THIRD_PARTY_NOTICES.md`.

---

## 6. Non-Affiliation Disclaimer

**AeroDebrief** is an independent third-party flight-simulation debriefing tool. AeroDebrief is **not affiliated with, endorsed by, sponsored by, or approved by**:
- **Eagle Dynamics SA** or **The Fighter Collection** (*DCS World*);
- **Ciribob** (*DCS-SimpleRadioStandalone / DCS-SRS*);
- **Raia Software Inc.** (*Tacview*);
- **DCS Olympus contributors** (*DCS Olympus*);
- **Discord Inc.** (*Discord*);
- **The Khronos Group Inc.** (*OpenXR*); or
- **Aircraft and defense manufacturers or independent third-party DCS World module developers**.

All product names, logos, aircraft designations, and trademarks referenced in the software or documentation are the property of their respective owners and are used strictly for descriptive interoperability and identification purposes. Independent third-party local AI runtime and open-weight model authors (including Strata, Hugging Face, Alibaba Cloud / Qwen, Prism ML, BAAI, OpenAI / `whisper.cpp`, and `ivrit.ai`) are likewise independent third parties not affiliated with, endorsed by, or sponsoring AeroDebrief.

---

## 7. Not for Real-World Aviation & Disclaimer of Warranties ("AS IS")

- **Simulation & Entertainment Only:** AeroDebrief, its aeronautical charts, terrain elevation models, Carrier LSO grading, weapon fragmentation envelopes, and AI tactical critiques are designed **exclusively for desktop flight simulation and virtual entertainment**. They must **never** be used for real-world flight planning, navigation, air traffic control, safety-of-life, or real-world military/aviation operations.
- **"AS IS" Provision:** THE SERVICE IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"** WITHOUT WARRANTIES OF ANY KIND, WHETHER EXPRESS, IMPLIED, OR STATUTORY, INCLUDING ANY IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, QUIET ENJOYMENT, OR NON-INFRINGEMENT.

---

## 8. Limitation of Liability, Termination & Contact

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT SHALL THE AERODEBRIEF CREATOR, CONTRIBUTORS, OR LICENSORS BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR ANY LOSS OF DATA, MISSION RECORDINGS, PROFITS, OR GOODWILL ARISING OUT OF OR RELATED TO YOUR USE OF OR INABILITY TO USE THE SERVICE.

We reserve the right to suspend or terminate Beta access, license leases, Federated ADVR `stationId` Control Plane directory access, or Discord Bot access immediately if you breach these Terms, infringe third-party copyrights, redistribute other pilots' streams without authorization, or pose a security or abuse risk to the Service or community. You may stop using the Service at any time by uninstalling AeroDebrief and deauthorizing the AeroDebrief Discord App as described in the [Privacy Policy](https://github.com/shalevohad/aerodebrief-releases/wiki/Privacy-Policy).

**Questions & Legal Contact:**
- **Email:** [aerodebrief@shalevs.org](mailto:aerodebrief@shalevs.org)
- **Public Support & Releases Repository:** [https://github.com/shalevohad/aerodebrief-releases](https://github.com/shalevohad/aerodebrief-releases)
