# Third-Party Notices, Open-Source Licenses & 3D Asset Attributions

**AeroDebrief** is proprietary commercial software (`Copyright (c) 2026 Ohad Shalev / AeroDebrief. All Rights Reserved.`) licensed under the AeroDebrief End-User License Agreement (`EULA.md`) and `LICENSE`.

AeroDebrief incorporates permissive open-source software components, native runtime libraries, and Creative Commons 3D tactical models whose copyright notices, license elections, and required attributions are set forth below.

---

## 1. Commercial Software & Dual-License Election Notice

- **Zero Copyleft Runtime Policy:** AeroDebrief redistributes strictly permissive open-source libraries (`MIT`, `BSD-3-Clause`, `ISC`, `Apache-2.0`, `Apache-2.0 WITH LLVM-exception`), Microsoft redistributable runtime components (`WebView2`), and Creative Commons (`CC0-1.0` / `CC-BY-4.0`) 3D tactical meshes. Video encoding (Windows Media Foundation H.264 and royalty-free hardware AV1) and CMAF fragmented MP4 muxing execute natively via the Windows Media Foundation operating-system platform (`mfplat.dll`).
- **Explicit MIT License Election for `jszip`:** The `jszip` library (`v3.10.2`, Copyright (c) Stuart Knightley, David Duponchel, Franz Buchinger, Antonio Afonso) is dual-licensed by its authors under `(MIT OR GPL-3.0-or-later)`. **AeroDebrief explicitly elects to license, use, and redistribute `jszip` exclusively under the terms of the MIT License.**

---

## 2. Bundled Native Runtimes & Platform Components

| Component | License | Copyright / Attribution | Upstream Reference |
| :--- | :--- | :--- | :--- |
| `llama.cpp` (Local GGUF Inference Engine) | [MIT](https://spdx.org/licenses/MIT.html) | Copyright (c) 2023-2026 Georgi Gerganov and `llama.cpp` contributors | <https://github.com/ggml-org/llama.cpp> |
| `LLVM OpenMP Runtime (libomp)` | [Apache-2.0 WITH LLVM-exception](https://spdx.org/licenses/LLVM-exception.html) | Copyright (c) The LLVM Project Contributors | <https://llvm.org/> |
| `Microsoft.ML.OnnxRuntime` (Native CPU/DirectML Inference) | [MIT](https://spdx.org/licenses/MIT.html) | Copyright (c) Microsoft Corporation | <https://onnxruntime.ai/> |
| `Whisper.net` / `whisper.cpp` (Local Speech-to-Text Runtime) | [MIT](https://spdx.org/licenses/MIT.html) | Copyright (c) Sandro Hanea; Copyright (c) Georgi Gerganov and contributors | <https://github.com/ggml-org/whisper.cpp> |
| `Khronos OpenXR-SDK` (`v1.1.43`, Headers-Only — `third_party/openxr/`) | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) | Copyright (c) 2017-2024 The Khronos Group Inc. | <https://github.com/KhronosGroup/OpenXR-SDK> |
| `Microsoft.Web.WebView2` (Desktop Web Runtime Loader) | Microsoft WebView2 Fixed/Evergreen Redistribution License | Copyright (c) Microsoft Corporation. All rights reserved. | <https://learn.microsoft.com/microsoft-edge/webview2/> |

---

## 3. Redistributed .NET 10 Runtime & Backend Open-Source Libraries

| Package | Version | SPDX / License | Copyright / Attribution | Project URL |
| :--- | :--- | :--- | :--- | :--- |
| `Concentus` | `2.2.1` | BSD-3-Clause | Copyright (c) Xiph.Org Foundation, Skype Limited, CSIRO, Microsoft Corporation, Logan Stromberg | <https://github.com/lostromb/concentus> |
| `Microsoft.AspNetCore.OpenApi` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Data.Sqlite` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Configuration.Abstractions` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Configuration.UserSecrets` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Hosting` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Hosting.Abstractions` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Hosting.Systemd` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Hosting.WindowsServices` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.Extensions.Logging.Abstractions` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Microsoft.ML.OnnxRuntime` | `1.32.0` | MIT | Copyright (c) Microsoft Corporation | <https://onnxruntime.ai/> |
| `Microsoft.ML.Tokenizers` | `3.0.0` | MIT | Copyright (c) Microsoft Corporation | <https://github.com/dotnet/machinelearning> |
| `Microsoft.Web.WebView2` | `1.0.4370.26` | Microsoft WebView2 Redistribution License | Copyright (c) Microsoft Corporation | <https://learn.microsoft.com/microsoft-edge/webview2/> |
| `NLog` | `6.0.0` | BSD-3-Clause | Copyright (c) 2004-2025 NLog Project - https://nlog-project.org/ | <https://nlog-project.org/> |
| `System.Security.Cryptography.ProtectedData` | `10.0.15` | MIT | Copyright (c) Microsoft Corporation | <https://dot.net/> |
| `Whisper.net` | `1.9.1` | MIT | Copyright (c) Sandro Hanea | <https://github.com/sandrohanea/whisper.net> |
| `Whisper.net.Runtime` | `1.9.1` | MIT | Copyright (c) Sandro Hanea | <https://github.com/sandrohanea/whisper.net> |
| `Whisper.net.Runtime.Vulkan` | `1.9.1` | MIT | Copyright (c) Sandro Hanea | <https://github.com/sandrohanea/whisper.net> |

---

## 4. Web Dashboard Production Open-Source Libraries

| Package | Version | SPDX / License | Copyright / Attribution | Project URL |
| :--- | :--- | :--- | :--- | :--- |
| `@microsoft/signalr` | `10.0.11` | MIT | Copyright (c) .NET Foundation and Contributors | <https://github.com/dotnet/aspnetcore> |
| `jszip` | `3.10.2` | MIT (Elected from MIT OR GPL-3.0-or-later) | Copyright (c) Stuart Knightley, David Duponchel, Franz Buchinger, Antonio Afonso | <https://github.com/Stuk/jszip> |
| `lucide-react` | `1.61.0` | ISC | Copyright (c) Lucide Contributors & Cole Bemis | <https://lucide.dev/> |
| `maplibre-gl` | `6.15.0` | BSD-3-Clause | Copyright (c) MapLibre Contributors | <https://maplibre.org/> |
| `react` | `19.3.1` | MIT | Copyright (c) Meta Platforms, Inc. and affiliates | <https://react.dev/> |
| `react-dom` | `19.3.1` | MIT | Copyright (c) Meta Platforms, Inc. and affiliates | <https://react.dev/> |
| `three` | `0.187.0` | MIT | Copyright (c) Three.js Authors | <https://threejs.org/> |

---

## 5. Bundled CC0 / CC-BY-4.0 3D Tactical Models (`frontend/public/models/dcs/`)

AeroDebrief bundles compact, untextured binary glTF 2.0 (`.glb`) 3D tactical airframe and ground-unit meshes in `frontend/public/models/dcs/` sourced from verified **Creative Commons CC0 1.0 Universal (`CC0-1.0`)** and **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)** works on Sketchfab.

### License Links & CC BY 4.0 Modification Disclosure

- **`CC0-1.0` — Creative Commons CC0 1.0 Universal (Public Domain Dedication):** <https://creativecommons.org/publicdomain/zero/1.0/>
- **`CC-BY-4.0` — Creative Commons Attribution 4.0 International:** <https://creativecommons.org/licenses/by/4.0/>
- **Modification Notice (CC BY 4.0 Section 3(a)(1)(B)):** For every bundled model listed below, embedded bitmap textures, animations, and scene/backdrop planes were removed; sub-meshes were merged into compact untextured indexed glTF 2.0 binary primitives (`main`, `accent`, `canopy`) with recomputed vertex normals, normalized tactical scale (`Nose = -Z`, `Right = +X`, `Up = +Y`, and `Y = 0` ground base alignment for ground units), and runtime coalition material tinting; for retractable-gear airframe models, baked ventral landing-gear geometry is filtered in memory at load time and first-party procedural articulated undercarriage and control surfaces (landing gear, gear doors, flaps, arresting tailhooks, and airbrakes) are attached at runtime without modifying the on-disk `.glb` files. No endorsement by the original creators is implied.

| Archetype | Bundled Asset Path | Original Title | Creator | License | Source URL | Size & SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `f16` | `/models/dcs/f16.glb` | Lowpoly F16 Block 70 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lowpoly-f16-block-70-52c6f5ad114c48adad7a3205a53a56ab> | 333.5 KB · `6fb38d2599e6fae1f744025b895d016b2c0d7c142ad024845ede5b9c95801df2` |
| `fa18` | `/models/dcs/fa18.glb` | Low poly F18 super hornet | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-f18-super-hornet-4878534c1a364ebc91a5f48fb3c2c959> | 202.7 KB · `c90e36986091e5c7713c922f94d14997009d48cfe896f3fbdb87addfd51ba6cc` |
| `f15` | `/models/dcs/f15.glb` | Low poly F-15 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-f-15-0c1cfa22d7094556914fcdfba75bef5d> | 191.5 KB · `68f25365ba73370307813c148cdc0e79f4c8fbff43bd045626b871081c817367` |
| `f14` | `/models/dcs/f14.glb` | Low poly F14 Tomcat | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-f14-tomcat-e99d03987b574e80971c1c8cc2b75925> | 268.2 KB · `4bf4d22ea2a4a5470d6cc3be41783d1b1e2474e33b0461a310548f1f3ea5ebbe` |
| `su27` | `/models/dcs/su27.glb` | Sukhoi Su-30 flanker c | [andertan](https://sketchfab.com/andertan) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/sukhoi-su-30-flanker-c-92ca062c90fd45ffb6ce8144dc46004a> | 175.8 KB · `149b3a49a03fb0188d050d2743cb6fc6039e0856156157413de24eb99cfaa30c` |
| `mig29` | `/models/dcs/mig29.glb` | Low poly Mig 29 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-mig-29-c0f08d656dae4214b82b8647614f3ec4> | 251.6 KB · `43cd1ed027d2507a3ae58a63fb4d4fa30573065461cb291e5f19298b0872ceb9` |
| `delta-canard` | `/models/dcs/delta-canard.glb` | Lowpoly Eurofighter Typhoon F2 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lowpoly-eurofighter-typhoon-f2-e870911a25f84f67a65201ae5de9cea1> | 101.1 KB · `32ea32e8fdd3b3af4d06b427c7f3bcd53723118c896c39ff54d78d708b2e1d3b` |
| `delta-single` | `/models/dcs/delta-single.glb` | Lowpoly Ukrainian Mirage 2000-5 | [42manako](https://sketchfab.com/42manako) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lowpoly-ukrainian-mirage-2000-5-3a43aa2946d041c5824453cb05c709b0> | 269.0 KB · `3db4acc00d1ff58a43e378536eb178aa46efa35773dcfebef77b849794b71ef3` |
| `a10` | `/models/dcs/a10.glb` | Low poly A-10 Warthog | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-a-10-warthog-c808e69e65e842b1934766175693a8e3> | 152.7 KB · `dbe509ff676e0f9f44230599f60c688c3991982b3525d970f1a06757e373c4b7` |
| `su25` | `/models/dcs/su25.glb` | Su-25 | [Ford mondeo](https://sketchfab.com/tnikita) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/su-25-88b71eb848cf4418a95dff497c07cefc> | 254.5 KB · `8402972c104d7e7cd6e089fd878bd8e56df52ae96aa92baa182f3230f0633112` |
| `av8` | `/models/dcs/av8.glb` | Low poly AV-8B Harrier II | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-av-8b-harrier-ii-de581a7b541c4ae29e73557e054d4b68> | 159.9 KB · `f8d01a105823863fc7ea8825809b98a0c38c4673bffb5bebd54f484a4a2fc34b` |
| `f5` | `/models/dcs/f5.glb` | VRCHAT F-5E prop. | [Nilstheacevrchat](https://sketchfab.com/Nilstheacevrchat) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/vrchat-f-5e-prop-57b5e4680c20447daac5413e1005f28c> | 15.4 KB · `a3c5daceba3a08e8a4b5720fc65defb239fb268f28e439bcbbf4d8a0a4b5eee0` |
| `ah64` | `/models/dcs/ah64.glb` | Low Poly Apache Gunship | [Duane's Mind](https://sketchfab.com/duanesmind) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-apache-gunship-035ed0b967f848cfa9e0ff0ade53c3dd> | 127.4 KB · `25be3fb0f8e554a71f51581d72b5277c7fc93a97753bfaa5fd89e10713f075b5` |
| `mi24` | `/models/dcs/mi24.glb` | Mi-24 Hind | [Duane's Mind](https://sketchfab.com/duanesmind) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/mi-24-hind-004d68143e1a4df88e136dbc0a05f181> | 179.2 KB · `1278e4dd72902c9ce57687adb8d5306dde96c834d16d8c305db4795694bbc832` |
| `ka50` | `/models/dcs/ka50.glb` | Lowpoly Ka-52 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lowpoly-ka-52-1b47fb709d634ea987a3bb1a30c1507b> | 159.7 KB · `544c758edab6435dea53fbbd3d3ff3dd0c127bc9d8a8d13e1fdd6f3a521d78cd` |
| `uh1` | `/models/dcs/uh1.glb` | Bell Huey helicopter | [Duane's Mind](https://sketchfab.com/duanesmind) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/bell-huey-helicopter-755d8518a06e41b19752c1b54c0da588> | 85.7 KB · `56f0fb5460520e5991e9f0c30c8523285e4a1626bb464182904bcf6181762584` |
| `uh60` | `/models/dcs/uh60.glb` | US Army UH-60M Black Hawk low poly model | [Yi Tsung Lee](https://sketchfab.com/WTigerTw) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/us-army-uh-60m-black-hawk-low-poly-model-854bf0feee5b42dc92ac5329976f7942> | 210.5 KB · `54c79b14b680e7bba88934921b6b9b9421472c31851b13be6f3be110efe0868a` |
| `mi8` | `/models/dcs/mi8.glb` | helicopter mi-8 | [Ford mondeo](https://sketchfab.com/tnikita) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/helicopter-mi-8-aaa58674609e40feafe816909de65ff9> | 361.2 KB · `e9c94c7c389be5be03ed1538f6a5c790b20e47a4e9783897cda9506e7121c4e4` |
| `ch47` | `/models/dcs/ch47.glb` | Helicopter Low Poly - Chinook CH-47 | [Machine Meza](https://sketchfab.com/maurib98) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/helicopter-low-poly-chinook-ch-47-72b5123bda964e9aa5343384734977e2> | 67.3 KB · `520f72d8ca0649adaebb38c9d54a3b3685d60e1835b6d4eb7a6d93337a04b2cd` |
| `awacs` | `/models/dcs/awacs.glb` | E3d | [manilov.ap](https://sketchfab.com/manilov.ap) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/e3d-72e914f9064546f7a0185bc2e80185e4> | 176.0 KB · `6c755656c1b2d2b9febc064df15ba00812d1f7e01abf5d3d8e4acf71d2fec384` |
| `c130` | `/models/dcs/c130.glb` | Lockheed C-130 Hercules | [Dave Love SketchFab](https://sketchfab.com/Tyler_Dave) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lockheed-c-130-hercules-5acfb2eb4f204f51ab418856c116b68e> | 189.8 KB · `995e4a19d21c450ec20af77360198f9c4142e54f26e41f6e628e193821536e7a` |
| `tanker-heavy` | `/models/dcs/tanker-heavy.glb` | Low poly Il-76 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-il-76-f4213ecafa644cb287d5e6cd39c6e28e> | 179.7 KB · `2ce4b900641a5489a2c0c47dfccf0de231666cc46e6bb7c251c7945dc6b07082` |
| `uav` | `/models/dcs/uav.glb` | Baykar Bayraktar TB2 | [TheDevilsEye](https://sketchfab.com/TheDevilsEye) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/baykar-bayraktar-tb2-8e5b6972f7d049f19688096e03949487> | 112.6 KB · `324be131f10d9c360bf505889ab717008a4d7952cdbf993043de92b6d713b220` |
| `ground-tank` | `/models/dcs/ground-tank.glb` | Low Poly T-72 Tank - Game Ready | [Mr. The Rich](https://sketchfab.com/MrTheRich) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-t-72-tank-game-ready-8c9d0d6640a244e39082cd9fdf565cef> | 63.8 KB · `1a510f7fb4943cb2eb5f6df20e05d621f4c5713c68afed99aa29386437729d15` |
| `ground-vehicle` | `/models/dcs/ground-vehicle.glb` | Low Poly Humvee vehicle | [Duane's Mind](https://sketchfab.com/duanesmind) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-humvee-vehicle-fac4178dc3db4eb9abf7f45425125e1e> | 64.3 KB · `8995009ebe9e98c08cf7ffc89f1574c951b456bec5a01e260a8ddbf319b69d59` |
| `ground-radar` | `/models/dcs/ground-radar.glb` | Low-Poly Radar Dish | [joe_carrot](https://sketchfab.com/joe_carrot) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-radar-dish-ed6850e61792430581c8f9851fb7b4c5> | 104.4 KB · `b39ab88cfed76c05bf1a719d7b89ed8100555f0d05f55d183663c68e67fc9bca` |
| `ground-sam-launcher` | `/models/dcs/ground-sam-launcher.glb` | Lowpoly S300 | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/lowpoly-s300-db81bd95b7a14ecf8e0be4e605681a7f> | 260.3 KB · `521b1c06918149d6df5e6fb6e92dfc0712cf125106f1cc2e4abcdb2b51d09cb1` |
| `ground-aaa` | `/models/dcs/ground-aaa.glb` | Low poly Flakpanzer gepard | [SIpriv](https://sketchfab.com/S1Priv) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/low-poly-flakpanzer-gepard-43d276c929184ad6822d9b868e1dbd26> | 361.0 KB · `adc158dba12d54e69980b0fc9d75fde4f89f0b0fe9033fe6da506447030aa641` |
| `ground-building` | `/models/dcs/ground-building.glb` | Cloth Hangar | [CommonSpence](https://sketchfab.com/commonspence) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) | <https://sketchfab.com/3d-models/cloth-hangar-dd53c69aa57b4c048d32363149b9966c> | 44.3 KB · `34bee61d7959770954f3862e7703f7371cb50ece2a367043d4c4f0ddfd24f100` |

---

## 6. Optional On-Demand Local AI Runtimes & Open-Weight Models (User-Downloaded — Not Bundled)

The following optional third-party local AI runtimes and permissive open-weight models are **not bundled** inside AeroDebrief binaries or installers. When enabled or selected during hardware-tier first-launch or on-demand local AI setup, they are downloaded directly to the user's local workstation (`%APPDATA%\AeroDebrief` or `%LOCALAPPDATA%\AeroDebrief\tools\strata`) from their upstream repositories under their respective permissive licenses:

- **Strata (`Niko1221/Strata`)** — **License:** [MIT](https://spdx.org/licenses/MIT.html) · **Attribution:** Copyright (c) 2026 Niko1221 and the Strata contributors · **Upstream:** <https://github.com/Niko1221/Strata>
- **`BAAI/bge-small-en-v1.5`** — **License:** [MIT](https://spdx.org/licenses/MIT.html) · **Attribution:** Copyright (c) Beijing Academy of Artificial Intelligence (BAAI) · **Upstream:** <https://huggingface.co/BAAI/bge-small-en-v1.5>
- **OpenAI Whisper / `ggerganov/whisper.cpp`** — **License:** [MIT](https://spdx.org/licenses/MIT.html) · **Attribution:** Copyright (c) OpenAI; Copyright (c) Georgi Gerganov and `whisper.cpp` contributors · **Upstream:** <https://github.com/ggml-org/whisper.cpp>
- **`ivrit-ai/whisper-large-v3-turbo-ggml`** — **License:** [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) · **Attribution:** Copyright (c) ivrit.ai contributors · **Upstream:** <https://huggingface.co/ivrit-ai/whisper-large-v3-turbo-ggml>
- **Qwen (`Qwen3-4B`, `Qwen3-8B`, `Qwen4-35B-A3B`)** — **License:** [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) · **Attribution:** Copyright Alibaba Cloud; quantizations by `bartowski` and `strata-engine` · **Upstream:** <https://huggingface.co/Qwen>, <https://huggingface.co/bartowski>, <https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata>
- **`prism-ml/Ternary-Bonsai-2.5-27B-GGUF`** — **License:** [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) · **Required `NOTICE.txt` Attribution:** *"Created using Bonsai by Prism ML — Copyright (c) 2026 Prism ML, Inc.; built from Qwen3.8-27B, Copyright (c) 2026 Alibaba Cloud"* · **Upstream:** <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>

---

## 7. Public-Domain Scientific Reference Datasets

AeroDebrief incorporates the following public-domain scientific reference coefficients evaluated exclusively by clean-room first-party code:

- **World Magnetic Model (`WMM2025`)** — Spherical Harmonic Gauss Coefficients (`N = 12`, Main Field & Secular Variation) · **Epoch:** `2025.0` (Valid `2025.0–2030.0`, released `2024-11-13`) · **Legal Status:** U.S. Government Public Domain (`17 U.S.C. § 105`) / Uncopyrightable Empirical Scientific Reference Data · **Source / Attribution:** Joint product of U.S. National Geospatial-Intelligence Agency (NGA) and UK Defence Geographic Centre (DGC), developed by NOAA/NCEI and British Geological Survey (BGS) (Chulliat et al., 2024). Evaluated via clean-room first-party code; no government or agency endorsement is implied; simulation & debriefing use only (not certified for real-world aviation navigation) · **Upstream:** <https://www.ncei.noaa.gov/products/world-magnetic-model>

---

## 8. Standard Open-Source License Reference Links

- **MIT License (`MIT`):** <https://spdx.org/licenses/MIT.html>
- **BSD 3-Clause "New" or "Revised" License (`BSD-3-Clause`):** <https://spdx.org/licenses/BSD-3-Clause.html>
- **ISC License (`ISC`):** <https://spdx.org/licenses/ISC.html>
- **Apache License 2.0 (`Apache-2.0`):** <https://spdx.org/licenses/Apache-2.0.html>
- **LLVM Exceptions to the Apache 2.0 License (`LLVM-exception`):** <https://spdx.org/licenses/LLVM-exception.html>
