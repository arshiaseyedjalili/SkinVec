# Translational Bridge to Google CellGemma (`google/cellgemma-e4b`)

## Scientific Motivation

Conventional dermatology AI stops at **static visual classification** ("What does this lesion look like today?"). However, clinicians managing chronic inflammatory, autoimmune, or neoplastic skin conditions face a harder longitudinal question:

> *"Is this patient's lesion actually responding to the prescribed therapy at the biological pathway level—and can we detect divergence early before weeks of ineffective treatment pass?"*

**SkinVec** bridges macroscopic/microvascular optical tracking with **Google DeepMind's CellGemma (`google/cellgemma-e4b`)**, an open-weights biological foundation model built on Gemma 4 E4B that models human single-cell transcriptional responses to chemical and immune perturbations.

---

## How the Cross-Modal Bridge Operates (Conceptual Overview)

Optical imaging does not directly sequence cellular mRNA. Instead, SkinVec implements a **scientifically grounded, closed-loop translational bridge** connecting observable optical tissue dynamics with in-silico cellular modeling:

1. **Longitudinal Phenotypic Vectorization (`SkinVec`):**
   Across baseline (`t0`) and follow-up (`t1, t2, ...`) visits, the Edge engine computes the lesion's trajectory vector relative to the patient's own adjacent healthy skin reference, alongside calibrated optical proxies (vascular erythema shift, melanin index shift, surface scaling change, and UV-A fluorescence dynamics).
2. **Tissue-Contextualized Reference Mapping:**
   Using the clinician-verified diagnostic context and anatomical region, the backend contextualizes the case against curated open human skin single-cell reference profiles (epidermal keratinocytes, melanocytes, dermal fibroblasts, endothelial cells, and resident immune populations).
3. **In-Silico Perturbation Modeling via CellGemma:**
   Given a prescribed or candidate therapeutic perturbation, **CellGemma** predicts directional residual gene-expression shifts (`+GENE` / `-GENE`) across key dermatological pathways—including **vascular/angiogenic signaling**, **melanogenesis**, **epidermal barrier restoration**, **keratinocyte hyperproliferation**, and **inflammatory cytokine cascades**.
4. **Optical-to-Pathway Concordance Verification:**
   SkinVec compares the directional expectations from cellular pathway modeling against the **real physical optical biomarkers measured longitudinally by the hardware**. Strong directional agreement supports expected therapeutic response; sustained divergence surfaces an early **Non-Responder Review Flag** inside the clinician dashboard.

---

## Scientific Honesty & Clinical Boundaries

- CellGemma outputs represent **computational in-silico cellular pathway hypotheses**, not direct single-cell biopsy measurements from the patient.
- The bridge is designed exclusively to enrich longitudinal monitoring and clinical research workflows under dermatologist oversight.

> *Note: Proprietary phenotype-to-atlas mapping weights, prompt pipelines, pathway scoring functions, and backend orchestration code are intentionally kept private.*
