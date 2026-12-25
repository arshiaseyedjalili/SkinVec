# SkinVec — Modular Multi-Spectral Edge-AI Dermatology & Cellular-Context Platform

<div align="center">

![SkinVec Desktop Station](assets/images/hero_station.jpg)

**Precision Tri-Modal Optical Capture · Real-Time Clinical Edge AI · Longitudinal Vector Tracking · Google CellGemma Cellular Bridge**

[![Status](https://img.shields.io/badge/Stage-Research%20%26%20Clinical%20Prototype-0ea5e9?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Compute-Privacy--First%20Edge%20AI-14b8a6?style=flat-square)](docs/ARCHITECTURE_EDGE_OVERVIEW.md)
[![Cellular Bridge](https://img.shields.io/badge/Cellular%20Context-Google%20CellGemma%20E4B-8b5cf6?style=flat-square)](docs/CELLULAR_RESPONSE_BRIDGE.md)
[![License](https://img.shields.io/badge/License-Proprietary%20Showcase-slate?style=flat-square)](LICENSE)

</div>

---

## Executive Overview

**SkinVec** is an integrated dermatology imaging and longitudinal tracking platform designed to close the gap between **standardized optical image acquisition**, **real-time clinic-side Edge AI**, and **cellular-level treatment response modeling**.

Modern dermatology AI models often fail in real clinical practice not because of neural network capacity, but because of **uncontrolled lighting, specular glare, inconsistent focal distances, color drift across visits, and lack of biological treatment context**. SkinVec solves the entire stack end-to-end:

1. **Modular Desktop-to-Handheld Optical Hardware:** A weighted desktop calibration station with an articulated stand and a **magnetically detachable macro imaging wand** that transitions seamlessly between hands-free facial/extremity scanning and single-hand full-body lesion capture.
2. **Synchronized Tri-Modal Acquisition:** Every capture acquires aligned **Non-Polarized White**, **Cross-Polarized Dermal**, and **365 nm UV-A Autofluorescence** views under radiometrically stabilized illumination.
3. **Real-Time Clinical Edge Compute:** On-premise optical quality gating, automated color/scale normalization via the integrated dock calibration pad, and sub-second inference—keeping raw patient imagery inside the clinic by default.
4. **Validated Visual Backbone & Longitudinal Vector Space (`SkinVec`):** Powered by an internally validated ResNet architecture (benchmarked beyond ISIC 2020 state-of-the-art) expanding across neoplastic, inflammatory, and infectious dermatoses across diverse Fitzpatrick skin tones, projecting each lesion into a calibrated **longitudinal vector space** to quantify healing velocity over visits.
5. **Translational Cellular-Context Bridge (Google CellGemma):** Connects longitudinal phenotypic and optical trajectories with **Google DeepMind's CellGemma (`google/cellgemma-e4b`)** to model expected cellular pathway responses under prescribed therapeutic interventions and surface early non-responder signals in the clinician dashboard.

> **Intellectual Property & Showcase Notice:** This repository is a **public technical & scientific showcase** of the SkinVec platform. Proprietary mechanical CAD blueprints, optical manufacturing specifications, trained model weights, training recipes, decision thresholds, and internal CellGemma adapter implementations are intentionally withheld to protect intellectual property.

---

## Platform Overview Video

Watch the complete introduction covering the SkinVec modular hardware, tri-modal laboratory optics simulation, real Edge inference pipeline, longitudinal vector tracking, and CellGemma cellular bridge:

- **HD Presentation Video:** [`assets/video/SkinVec_Overview.mp4`](assets/video/SkinVec_Overview.mp4) *(download or open locally if GitHub preview does not autoplay)*

---

## System Architecture (Edge-to-Cellular Workflow)

![SkinVec End-to-End Architecture](assets/diagrams/skinvec_system_overview.svg)

| Layer | Responsibility | Clinical Benefit |
| :--- | :--- | :--- |
| **01. Optical Acquisition** | Magnetic desktop/handheld wand with synchronized Non-Polarized, Cross-Polarized, and 365 nm UV-A capture + dock color/scale calibration pad | Eliminates lighting drift, glare artifacts, and scale variation between visits |
| **02. Real-Time Edge Engine** | Local radiometric normalization, optical QC gating (sharpness, alignment, exposure), sub-second inference, and OOD uncertainty checks | Instant feedback for clinicians with zero raw PHI leaving the clinic by default |
| **03. SkinVec Trajectory Space** | Maps each multi-spectral capture into a patient-normalized longitudinal embedding relative to healthy reference skin | Quantifies treatment response velocity (`Healing Velocity`) rather than static single-visit labels |
| **04. Cellular Bridge & Dashboard** | Contextualizes phenotypic & optical shifts with in-silico pathway modeling via Google CellGemma and presents decision support to dermatologists | Flags concordant responders vs. potential early non-responders for clinician review |

Deep-dive documentation:
- [Real-Time Clinical Edge Architecture (`docs/ARCHITECTURE_EDGE_OVERVIEW.md`)](docs/ARCHITECTURE_EDGE_OVERVIEW.md)
- [Tri-Modal Multi-Spectral Optics Science (`docs/MULTISPECTRAL_OPTICS_SCIENCE.md`)](docs/MULTISPECTRAL_OPTICS_SCIENCE.md)
- [Translational Bridge to Google CellGemma (`docs/CELLULAR_RESPONSE_BRIDGE.md`)](docs/CELLULAR_RESPONSE_BRIDGE.md)
- [Clinical Validation & Multi-Disease Vision (`docs/CLINICAL_VALIDATION_VISION.md`)](docs/CLINICAL_VALIDATION_VISION.md)

---

## Industrial Design — Multi-Angle Product Gallery

The SkinVec imaging unit is engineered for rapid one-hand magnetic detachment, sanitary swappable optical hoods, and repeatable positioning across follow-up visits.

| Front Docked Elevation | Side Profile (Magnetic Detach) |
| :---: | :---: |
| ![Front Docked View](assets/images/angle_front.jpg) | ![Side Profile View](assets/images/angle_side.jpg) |

| Rear & Calibration Deck View | Detached Clinical Handheld Workflow |
| :---: | :---: |
| ![Rear Top View](assets/images/angle_rear_top.jpg) | ![Clinical Handheld Use](assets/images/clinical_handheld.jpg) |

---

## Laboratory & Clinical Simulation Gallery

### Synchronized Tri-Modal Multi-Spectral Acquisition
A single shutter event captures three spatially registered physical channels of the same lesion phantom: **(Left)** Non-Polarized epidermal micro-relief, **(Center)** Cross-Polarized subsurface capillary & melanin network with surface glare suppressed, and **(Right)** 365 nm UV-A darkfield fluorescence revealing porphyrin, keratin, and pigment contrast.

![Laboratory Multi-Spectral Simulation](assets/images/lab_multispectral_sim.jpg)

### Edge AI Research & Clinical Workstation Environment
Simulated laboratory bench integration showing the docked SkinVec optical station linked to an on-premise Edge compute unit and dark-mode clinician analytics dashboard (multi-spectral viewports, longitudinal healing curve, latent SkinVec manifold, and cellular pathway response heatmap).

![Laboratory Edge Workstation Simulation](assets/images/lab_edge_workstation.jpg)

---

## Scientific & Clinical Governance

- **Clinician-in-the-Loop Only:** SkinVec is developed as a quantitative imaging and decision-support research platform. All diagnostic and therapeutic decisions remain strictly under the authority of licensed dermatologists.
- **Transparent Boundaries of Optical vs. Cellular Inference:** Optical dermoscopy directly measures macroscopic and microvascular/pigmentary tissue reflectance and fluorescence; cellular-level pathway analyses generated through Google CellGemma represent **in-silico transcriptional response modeling** anchored to human skin single-cell reference atlases and verified against observed longitudinal optical biomarkers—not a replacement for histopathology or biopsy.
- **Privacy by Architecture:** Edge-first execution ensures raw high-resolution clinical imagery can remain entirely on local clinic hardware while only de-identified calibrated embeddings and telemetry synchronize when explicitly authorized.

---

## Contact & Collaboration

For clinical research collaborations, hospital pilot inquiries, or technical partnerships regarding **SkinVec**, please open an issue or reach out via GitHub (`@arshiaseyedjalili`).

*© 2026 SkinVec Project. All Rights Reserved. See [LICENSE](LICENSE).*
