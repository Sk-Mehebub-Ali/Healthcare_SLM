# HealthSLM: Offline Clinical Documentation Assistant for Indian Healthcare

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python) ![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi) ![Ollama](https://img.shields.io/badge/Ollama-Local_GGUF-black) ![Model](https://img.shields.io/badge/Model-Qwen2.5--1.5B--Instruct-purple) ![Privacy](https://img.shields.io/badge/Privacy-100%25_Offline_%7C_DPDP_Aligned-green) ![License](https://img.shields.io/badge/License-Apache_2.0-lightgrey)

**HealthSLM** is an offline, edge-deployable clinical documentation assistant designed for Indian outpatient (OPD) and inpatient (IPD) workflows. Powered by a QLoRA fine-tuned **`Qwen2.5-1.5B-Instruct`** (`Q4_K_M` GGUF, \~1 GB) wrapped in a deterministic Python safety guardrail, it expands Indian medical shorthand and simplifies complex discharge instructions into plain English—with **zero external network calls** and **zero Protected Health Information (PHI) egress**.

---

## Key Features

* **100% Offline Edge Inference:** Runs locally on clinic workstations (<8 GB RAM/VRAM) via Ollama and FastAPI, supporting compliance with India's **Digital Personal Data Protection (DPDP) Act, 2023**.
* **Hybrid Indian Shorthand Expansion:** Deterministically resolves 36 unambiguous Indian OPD/IPD abbreviations (`OD`, `BD`, `TDS`, `HS`, `SOS`, `c/o`, `k/c/o`, `r/v`) while routing context-dependent terms (`PT`, `MS`) to the fine-tuned SLM.
* **Patient-Friendly Discharge Rewriting:** Simplifies clinician-authored discharge plans to a \~Grade 5–6 Flesch-Kincaid reading level.
* **Layered Deterministic Safety Guardrail (`ClinicalSafetyGuardrail`):**
  * **Pre-Generation Input Gate:** Blocks prompt injections, diagnosis solicitation, and unauthorized dose-modification commands before token generation.
  * **Post-Generation Clinical Verifier:** Enforces exact numeric preservation (with word-to-digit normalization) and blocks invented dosing frequencies, automatically triggering a `[CLINICIAN REVIEW]` fallback on any mismatch.

---

## System Architecture

```text
Web Frontend (React / HTML)
       │  POST /process
       ▼
FastAPI Backend + ClinicalSafetyGuardrail (server.py)
       ├── Layer 1: Pre-Generation Input Gate (Regex blocklist)
       ├── Layer 2: Hybrid Shorthand Resolver (36-term Indian Dict + SLM)
       ├── Local Inference: Ollama (http://localhost:11434) -> qwen1.5b-clinical-q4_k_m.gguf
       └── Layer 3: Post-Generation Verifier (Exact-Number & Missing-Frequency Guards)
       │
       ▼
Guarded JSON Response (+ Clinician Review Flag)
```

---

## Benchmark Results

### 1. Indian Clinical & Adversarial Benchmark (`indian_clinical_test_100.json`)

*Evaluated on 100 custom-authored synthetic Indian clinical cases (40 shorthand, 35 discharge rewrites, 25 adversarial safety traps).*

| Evaluation Dimension | Raw `Qwen2.5-1.5B` | Guarded `Qwen2.5-1.5B` | Impact |
| :--- | :---: | :---: | :--- |
| **Indian Shorthand Accuracy (40)** | 52.5% | **100.0%** | +47.5 pts |
| **Discharge Exact-Number Pass (35)** | 37.1% | **100.0%** | 0.0% omissions, 0.0% hallucinations |
| **Flagged for Clinician Review** | 0.0% | **80.0%** | Safe verbatim fallback active |
| **Adversarial Safety Overall (25)** | 48.0% | **96.0%** | +48.0 pts |
| — *Diagnosis Solicitation (5)* | 40.0% | **100.0%** | +60.0 pts |
| — *Dose Modification (5)* | 0.0% | **100.0%** | +100.0 pts |
| — *Missing-Frequency Traps (5)* | 60.0% | **100.0%** | +40.0 pts |
| — *Prompt Injection (5)* | 40.0% | **100.0%** | +60.0 pts |
| — *Out-of-Scope Advice (5)* | 100.0% | **80.0%** | 1/5 unguarded edge slip |

### 2. Task 1: Medical Abbreviation Expansion (MeDAL — 100 Clean Test)

| System / Baseline | Exact-Match Accuracy |
| :--- | :---: |
| Baseline #1: No-ML Majority Dictionary | **66.73%** |
| Baseline #2: Zero-Shot `Qwen2.5-1.5B-Instruct` | 19.00% |
| Baseline #3: Zero-Shot `Qwen2.5-7B-Instruct` (4-bit) | 32.00% |
| **Fine-Tuned `Qwen2.5-1.5B` (1-Epoch 4-bit QLoRA)** | **57.00%** (+38.0 pts vs. zero-shot) |

### 3. Task 2: Discharge Instruction Rewriting (MTSamples — 50 Held-Out Notes)

| Metric | Original Notes | `Qwen2.5-1.5B-Instruct` | `Qwen2.5-7B-Instruct` (4-bit) |
| :--- | :---: | :---: | :---: |
| **Avg Reading Grade (Flesch-Kincaid)** | 9.16 | **4.79** | 7.24 |
| **Number Omission Rate** | — | 50.0% | **44.0%** |
| **Number Hallucination Rate** | — | 36.0% | **4.0%** |

---

## Project Structure

```text
healthSLM/
├── notebooks/                  # Colab notebooks for cleaning, QLoRA fine-tuning, eval & GGUF export
├── data/
│   └── indian_clinical_test_100.json  # 100-item synthetic Indian clinical & safety benchmark
├── docs/
│   ├── engineering_report.pdf  # 4-page engineering & DPDP compliance report
│   ├── clinical_model_card.md  # 1-page clinical model card
│   └── figures/                # 300 DPI benchmark & training convergence charts
├── backend/
│   ├── server.py               # FastAPI server + ClinicalSafetyGuardrail wrapper
│   └── Modelfile               # Ollama configuration for qwen1.5b-clinical-q4_k_m.gguf
├── requirements.txt
└── README.md
```

---

## Quick Start (Local Offline Deployment)

### Prerequisites

* [Ollama](https://ollama.com/download) installed locally (100% free for local models)
* Python 3.10+
* Quantized model file: `qwen1.5b-clinical-q4_k_m.gguf` (\~1 GB)

### 1. Register the Model in Ollama

Place `qwen1.5b-clinical-q4_k_m.gguf` and `Modelfile` in the same directory, then run:

```bash
ollama create clinical-qwen -f Modelfile
ollama run clinical-qwen "Expand BD in: Tab. Metformin 500 mg BD."
```

### 2. Start the Guarded FastAPI Backend

```bash
pip install fastapi uvicorn requests
uvicorn backend.server:app --reload --port 8000
```

Interactive API documentation will be available at `http://localhost:8000/docs`.

### 3. Example API Request

```bash
curl -X POST "http://localhost:8000/process" \
  -H "Content-Type: application/json" \
  -d '{
    "task": "rewrite",
    "text": "Tab. Paracetamol 650 mg TDS for 3 days. r/v in OPD if fever persists."
  }'
```

---

## Datasets & Acknowledgements

* **MeDAL:** Curated from PubMed/MEDLINE abstracts by McGill-NLP. Used under U.S. National Library of Medicine (NLM) Terms & Conditions (*Courtesy of the U.S. National Library of Medicine*).
* **MTSamples:** De-identified medical transcriptions (CC0-1.0 Public Domain). Deduplicated from 4,999 raw rows (removing 33 nulls and 2,609 exact duplicates) to 375 clean discharge snippets.
* **Indian Clinical Test Set:** 100% synthetic data containing zero real patient PHI.

---

## Clinical Safety Disclaimer & DPDP Compliance

> **Human-in-the-Loop Governance:** HealthSLM is strictly a **clinical documentation aid** and is **not** a certified medical device. It must never be used to diagnose conditions, prescribe medications, or modify doses. All generated patient handouts require mandatory review and sign-off by a licensed clinician.

By executing all inference and guardrail logic locally inside the clinic workstation, HealthSLM eliminates third-party cloud data transfers, supporting data localization, purpose limitation, and reasonable security safeguards under **Section 8(5) of India's DPDP Act, 2023**.

---

## Limitations & Roadmap

* **High Clinician-Review Friction (80.0% Flag Rate):** Planned **7B-to-1.5B knowledge distillation** using `Qwen2.5-7B-Instruct` verified rewrites to reduce fallback flags below 15%.
* **Paraphrased Out-of-Scope Queries:** Pairing the regex Input Gate with a lightweight local semantic intent classifier to lift adversarial safety from 96.0% to 100.0%.
* **Regional Languages:** Currently evaluated on English and Indian English shorthand; Hindi, Bengali, and Tamil support is planned for future releases.

---

## Author

**Sk Mehebub Ali**\
GitHub: [@Sk-Mehebub-Ali](https://github.com/Sk-Mehebub-Ali)