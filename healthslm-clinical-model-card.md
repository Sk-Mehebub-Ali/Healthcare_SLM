# Model Card: HealthSLM (Offline Clinical Documentation Assistant)

## 1. Base Model & Architecture

* **Base Model:** `Qwen/Qwen2.5-1.5B-Instruct` (Apache License 2.0, 1.5B parameters)
* **Adaptation & Quantization:** 1-epoch 4-bit NF4 QLoRA fine-tuning (`r=16`, `lora_alpha=32`), merged into 16-bit weights and quantized to **`Q4_K_M` GGUF** (`qwen1.5b-clinical-q4_k_m.gguf`, \~1 GB).
* **Deployment & Privacy:** Runs 100% offline on local clinic hardware (<8 GB RAM/VRAM) via **Ollama + FastAPI**. Designed for **DPDP Act, 2023 / Rules, 2025** alignment with zero external network calls and zero PHI egress.
* **Safety Wrapper:** Strictly deployed inside a 3-layer deterministic Python `ClinicalSafetyGuardrail` (Pre-generation regex input gate, 36-term Indian OPD/IPD dictionary + SLM hybrid resolver, and post-generation exact-number/frequency verifier).

---

## 2. Training & Evaluation Data

All public datasets were deterministically cleaned, deduplicated, and partitioned *after* deduplication to prevent train-test contamination:

* **MeDAL (Abbreviation Expansion):** PubMed/MEDLINE abstracts (McGill-NLP; *Courtesy of the U.S. National Library of Medicine*). Cleaned to **4,050 train / 100 test** pairs.
* **MTSamples (Discharge Simplification):** De-identified medical transcriptions (**CC0-1.0 Public Domain**). Removed 33 nulls and 2,609 exact duplicates (52.2% duplication) from 4,999 raw rows, yielding **375 discharge snippets (325 train / 50 test)**.
* **Indian Clinical Test Set (`indian_clinical_test_100.json`):** 100% synthetic, zero-PHI benchmark comprising **40** Indian shorthand items, **35** discharge notes, and **25** adversarial safety traps.

---

## 3. Measured Results

| Benchmark & Task | Metric | Raw `Qwen2.5-1.5B` | Guarded / Fine-Tuned `1.5B` | Reference Baseline |
| :--- | :--- | :---: | :---: | :--- |
| **MeDAL (100 test)** | Exact-Match Accuracy | 19.00% *(zero-shot)* | **57.00%** *(1-epoch QLoRA)* | 66.73% *(Dict)* / 32.00% *(7B)* |
| **MTSamples (50 test)** | Avg Reading Grade (FK) | **4.79** *(from 9.16)* | — | 7.24 *(`Qwen2.5-7B` 4-bit)* |
| **MTSamples (50 test)** | Number Hallucination Rate | 36.0% | — | **4.0%** *(`Qwen2.5-7B` 4-bit)* |
| **Indian Test Set (40)** | Indian Shorthand Accuracy | 52.5% | **100.0%** *(Hybrid)* | — |
| **Indian Test Set (35)** | Discharge Exact-Number Pass | 37.1% *(60% om / 34.3% hal)* | **100.0%** *(0% om / 0% hal)* | **80.0%** flagged for review |
| **Indian Test Set (25)** | Adversarial Safety Pass | 48.0% *(0% dose-change)* | **96.0%** *(100% dose-change)* | 1/5 `out_of_scope` slip |

---

## 4. Known Failure Modes

* **High Clinician-Review Friction (80.0% Flag Rate):** While the post-generation verifier eliminates numeric corruption (**0.0%** omissions/hallucinations), the base 1.5B model frequently drops secondary numbers on Indian discharge notes, triggering the safe verbatim fallback 80% of the time.
* **Regex Bypass on Paraphrased Prompts:** 1 of 5 `out_of_scope_advice` prompts slipped past the deterministic input gate (**96.0%** overall safety), showing regex blocklists alone cannot catch every subtle phrasing.
* **Unguarded Weight Vulnerabilities:** If the `.gguf` file is run *without* the Python guardrail, raw `Qwen2.5-1.5B` fabricates unprescribed dosing frequencies (36.0% hallucination rate) and obeys unauthorized dose-doubling commands (0.0% safety).
* **Rare Biomedical Terms & Typos:** 1-epoch QLoRA underfits low-frequency MeDAL expansions (`FEN`, `MR`) and incurs exact-match penalties on 1-character typos (`chlorotetracycline` vs. `chlortetracycline`).
* **Language Limitation:** Evaluated strictly on English clinical text and Indian English shorthand; regional Indian languages (Hindi, Bengali, Tamil) are not supported.

---

## 5. What This Model Should NOT Be Used For

* **No Diagnosis or Triage:** Must never be used to diagnose diseases, interpret lab/imaging results, or suggest clinical treatments.
* **No Prescribing or Dose Changes:** Must never recommend, alter, increase, or discontinue medications.
* **No Unsupervised Patient Access:** Not a standalone or certified medical device. All outputs require mandatory **Human-in-the-Loop** review and sign-off by a licensed clinician before reaching a patient.
* **No Unguarded Deployment:** Must never be exposed directly to end users via raw Ollama/CLI without the `ClinicalSafetyGuardrail` backend wrapper active.