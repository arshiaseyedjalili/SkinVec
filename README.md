# SkinVec — Modular Multi-Spectral Edge-AI Dermatology & Cellular-Context Platform

<div align="center">

<!-- WATCHTOWER_2026_BRAND -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/skinvec-logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/skinvec-logo-light.svg" />
  <img alt="SkinVec — 2026 Semantic Architectural Logotype" src="./assets/skinvec-logo-dark.svg" width="540" />
</picture>
<br />
<img src="./assets/images/hero_station.jpg" width="100%" alt="SkinVec — Modular Multi-Spectral Edge-AI Dermatology Station" />
<br />


<p>
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-00FFCC?style=for-the-badge&labelColor=161B22" alt="English Documentation" /></a>
  <a href="README.fa.md"><img src="https://img.shields.io/badge/مستندات_فارسی-PERSIAN_DOCS-FFB84D?style=for-the-badge&labelColor=161B22" alt="مستندات فارسی SkinVec" /></a>
  <a href="assets/video/SkinVec_Overview.mp4"><img src="https://img.shields.io/badge/HD_VIDEO-WATCH_MP4-38BDF8?style=for-the-badge&labelColor=161B22" alt="Watch Full HD Overview Video" /></a>
  <a href="https://arshiaseyedjalili.github.io/SkinVec/"><img src="https://img.shields.io/badge/SHOWCASE-LIVE_WEB-A78BFA?style=for-the-badge&labelColor=161B22" alt="Live Web Showcase" /></a>
</p>

<!-- GOLDEN WORLD RECORD BENCHMARK BANNER -->
<p>
  <img src="assets/diagrams/isic2020_gold_record_banner.svg" width="100%" alt="ISIC 2020 — Highest ResNet World Record Benchmark" />
</p>

<!-- INLINE AUTOPLAYING VIDEO SHOWCASE -->
<a href="assets/video/SkinVec_Overview.mp4" title="Click to Watch Full HD 1280×720 Overview Video with Audio">
  <img src="assets/video/skinvec_preview.webp" width="100%" alt="SkinVec Platform Animated Video Showcase" />
</a>

<p>
  <sub>▲ <strong>Live Preview Loop</strong> — <a href="assets/video/SkinVec_Overview.mp4"><strong>Watch / Download Full HD MP4 (with Audio) ↗</strong></a> &nbsp;·&nbsp; <a href="README.fa.md"><strong>مطالعه مستندات کامل فارسی ↗</strong></a></sub>
</p>

<p>
  <img src="https://img.shields.io/badge/ISIC_2020-Highest_ResNet_Record-F59E0B?style=flat-square&labelColor=161B22" alt="ISIC 2020 Record" />
  <img src="https://img.shields.io/badge/Optics-Tri--Modal_Spectral_Burst-00FFCC?style=flat-square&labelColor=161B22" alt="Tri-Modal Optics" />
  <img src="https://img.shields.io/badge/Compute-Privacy--First_Edge_AI-38BDF8?style=flat-square&labelColor=161B22" alt="Real-Time Edge AI" />
  <img src="https://img.shields.io/badge/Cellular_Bridge-Google_CellGemma_E4B-A78BFA?style=flat-square&labelColor=161B22" alt="Google CellGemma E4B" />
  <img src="https://img.shields.io/badge/License-Proprietary_Showcase-64748B?style=flat-square&labelColor=161B22" alt="Proprietary Showcase License" />
</p>

</div>

---

## Executive Overview

**SkinVec** is an end-to-end dermatology imaging, **clinic-side Real-Time Edge AI**, and **longitudinal cellular-response tracking** platform. Built around our internally validated **ResNet backbone surpassing global ISIC 2020 benchmarks**, SkinVec bridges the physical world of standardized multi-spectral dermoscopy with longitudinal vector space modeling (`SkinVec`) and **Google DeepMind's CellGemma (`google/cellgemma-e4b`)**.

Rather than treating dermatology AI as an isolated single-image classifier, SkinVec engineers the entire clinical chain:
1. **Modular Desktop-to-Handheld Optical Station:** Counterweighted desktop calibration dock with an articulated stand and a **one-hand magnetically detachable macro camera wand**.
2. **Synchronized Sub-Second Tri-Modal Acquisition:** Captures aligned **Non-Polarized**, **Cross-Polarized**, and **365 nm UV-A Fluorescence** views in a single shutter burst under radiometrically locked illumination.
3. **Real-Time Clinic-Side Edge Engine:** Runs local optical quality gating (sharpness, registration, glare rejection), automated dock ColorChecker normalization, and sub-100 ms calibrated inference—keeping raw patient photography inside the clinic by default.


---

## Contributing

Contributions are welcome! Start with a [good first issue](https://github.com/arshiaseyedjalili/SkinVec/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), read [CONTRIBUTING.md](CONTRIBUTING.md), and join [Discussions](https://github.com/arshiaseyedjalili/SkinVec/discussions). Comment on an issue to claim it before opening a pull request.
4. **Longitudinal Vector Space (`SkinVec`) & Cellular Bridge:** Tracks quantitative **Healing Velocity** relative to each patient's healthy baseline skin across visits and bridges observed optical shifts with **Google CellGemma-E4B** in-silico cellular pathway modeling.

> **Intellectual Property Notice:** This repository is a detailed technical & scientific showcase. Proprietary CAD manufacturing blueprints, exact component BOMs, optical tolerances, trained neural weights, training recipes, and internal CellGemma adapter logic are intentionally withheld.

---

## 1. Detailed Hardware Architecture & Exploded Mechanical Views

### Optical Biophysics, Cross-Polarization & Magnetic Dock Engineering
![SkinVec Hardware Optical Stack & Magnetic Engineering](assets/diagrams/hardware_optical_stack_detail.svg)

### Multi-Angle Exploded Mechanical & Optical Subassemblies

Every module in SkinVec is cleanly decoupled across optical, illumination, thermal, control, and docking boundaries for hospital sanitization and rapid clinical servicing:

| Full Desktop Station, Arm & Wand Exploded Assembly | 8-Layer Macro Optical & Cross-Polarized Head Exploded |
| :---: | :---: |
| ![Full Station Exploded Assembly](assets/images/exploded_full_station.jpg) | ![8-Layer Optical Head Exploded](assets/images/exploded_optical_head.jpg) |

<div align="center">
  <img src="assets/images/exploded_handheld_core.jpg" width="76%" alt="Handheld Camera Core Modular Layer Stack Exploded" />
  <br />
  <sub><strong>Modular Handheld Camera Core:</strong> Magnetic optical spacer cone → AR contact glass → Orthogonal polarizer & diffuser → 3-Channel LED ring → Low-distortion macro lens & CMOS module → Finned thermal alignment chassis → Clamshell body, battery & controller → Rear magnetic pogo-pin dock plate.</sub>
</div>

### Hardware Subsystem Breakdown

| Subsystem | Functional Role | Why It Matters for Clinical AI |
| :--- | :--- | :--- |
| **Magnetic Optical Spacer Hoods** | Quick-swap contact (AR glass), non-contact (open wound), and high-magnification hoods | Locks fixed working distance so pixel-to-mm scale never drifts across follow-up visits |
| **Orthogonal Cross-Polarization Stack** | 0° LED linear polarizer paired with 90° lens analyzer + optical baffle isolation | Rejects >99% specular epidermal glare to expose dermal capillary & melanin architecture |
| **3-Channel Spectral Ring Illumination** | Constant-current flicker-free High-CRI White (Pol & Non-Pol) + 365 nm UV-A LEDs | Acquires 3 complementary biophysical modalities within `< 350 ms` without rolling-shutter banding |
| **Thermal-Optical Alignment Core** | Rigid machined aluminum chassis linking sensor, lens, and LED ring | Prevents spectral color shift under prolonged clinic use and preserves optical concentricity |
| **Self-Aligning Magnetic Pogo Dock** | Counterweighted aluminum base, dual friction-hinge arm, magnetic collar & gold pogo pins | Effortless one-hand detachment from hands-free stand mode to full-body handheld scanning |
| **Recessed Calibration Deck** | Integrated multi-patch matte color reference + precision millimeter ruler on the base | Enables automated per-session Color Matrix (`ΔE00 < 1.0`) and Flat-Field radiometric normalization |

---

## 2. Detailed Software Platform, Real-Time Edge & Clinical Dashboard

### Clinician Edge Workspace & CellGemma Concordance UI
![SkinVec Clinical Software Dashboard & Edge Telemetry](assets/diagrams/software_dashboard_and_edge_detail.svg)

### End-to-End Edge-to-Cellular System Architecture
![SkinVec System Architecture](assets/diagrams/skinvec_system_overview.svg)

### Software Stack & Real-Time Edge Capabilities

| Layer | Core Modules & Real-Time Guarantees | Privacy & Clinical Safety |
| :--- | :--- | :--- |
| **Edge Acquisition & Control** | Locked UVC radiometry (manual Exposure/WB/Gain, zero ISP artificial sharpening) + synchronized 3-channel hardware trigger | Eliminates hidden auto-exposure shifts that mask subtle clinical healing |
| **Real-Time Optical QC Gate** | Live Laplacian sharpness scoring, specular clipping check, and sub-pixel cross-channel alignment verification (`< 150 ms`) | Rejects blurry or misaligned captures before the clinician moves on |
| **Radiometric Normalization** | Automated per-session Color Matrix calibration from the dock target + flat-field illumination flattening | Standardizes color across Fitzpatrick I–VI skin tones and clinic lighting |
| **Validated ResNet Backbone** | Internally validated ResNet visual core (surpassing ISIC 2020 benchmarks) + calibrated OOD uncertainty detection | Flags out-of-distribution cases instead of issuing overconfident predictions |
| **SkinVec Trajectory Engine** | Computes patient-normalized cosine distance `D(t)` from healthy skin reference & longitudinal `Healing Velocity` | Quantifies weekly treatment response objectively across visits (`T0 → T1 → T2`) |
| **CellGemma-E4B Bridge** | Maps diagnostic context & prescribed perturbations to Google CellGemma residual pathway scores and checks optical concordance | Surfaces early non-responder flags as **in-silico research support** under clinician oversight |

---

## 3. Multi-Angle Product & Laboratory Simulation Gallery

| Hero — Magnetic Detachment | Front Docked Elevation |
| :---: | :---: |
| ![Hero Station](assets/images/hero_station.jpg) | ![Front Docked View](assets/images/angle_front.jpg) |

| Side Profile (90° Orthographic) | Rear & Calibration Deck View |
| :---: | :---: |
| ![Side Profile](assets/images/angle_side.jpg) | ![Rear Top View](assets/images/angle_rear_top.jpg) |

| Clinical Handheld Scanning | Tri-Modal Multi-Spectral Lab Simulation |
| :---: | :---: |
| ![Clinical Handheld](assets/images/clinical_handheld.jpg) | ![Multi-Spectral Simulation](assets/images/lab_multispectral_sim.jpg) |

<div align="center">
  <img src="assets/images/lab_edge_workstation.jpg" width="90%" alt="Biomedical Edge AI & CellGemma Lab Workstation Simulation" />
  <br />
  <sub><strong>Laboratory Workstation Simulation:</strong> Docked SkinVec station driving real-time multi-spectral inspection, longitudinal healing curves, 3D SkinVec latent clusters, and cellular response heatmaps.</sub>
</div>

---

## 4. Technical Documentation (English & Persian / فارسی)

| English Documentation | مستندات فارسی (Persian Docs) |
| :--- | :--- |
| [Real-Time Clinical Edge Architecture](docs/ARCHITECTURE_EDGE_OVERVIEW.md) | [مستندات جامع فارسی (صفحه اصلی فارسی)](README.fa.md) |
| [Tri-Modal Multi-Spectral Optics Science](docs/MULTISPECTRAL_OPTICS_SCIENCE.md) | [معماری واقعی Edge بالینی و حریم خصوصی](docs/fa/EDGE_ARCHITECTURE_FA.md) |
| [Translational Bridge to Google CellGemma](docs/CELLULAR_RESPONSE_BRIDGE.md) | [سخت‌افزار ماژولار و فیزیک اپتیک ۳-مودالیتی](docs/fa/OPTICS_AND_HARDWARE_FA.md) |
| [Clinical Validation & Multi-Disease Vision](docs/CLINICAL_VALIDATION_VISION.md) | [رکورد ISIC 2020، فضای برداری و اتصال به CellGemma](docs/fa/CELLGEMMA_AND_AI_FA.md) |

---

## Governance & Contact

- **Clinician-in-the-Loop:** SkinVec is a quantitative imaging and decision-support research prototype; all diagnostic and therapeutic decisions remain solely under licensed dermatologists.
- **Collaborations & Pilots:** Reach out via GitHub (`@arshiaseyedjalili`) or `seyedjalili.ai@gmail.com`.

*© 2026 Arshia Seyedjalili / SkinVec Project. All Rights Reserved. See [LICENSE](LICENSE).*
