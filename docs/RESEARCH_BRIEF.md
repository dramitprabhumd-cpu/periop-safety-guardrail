# Mitigating AI Sycophancy and Authority Bias in Indian Perioperative Care

**Repository:** [`dramitprabhumd-cpu/periop-safety-guardrail`](https://github.com/dramitprabhumd-cpu/periop-safety-guardrail)  
**Benchmark:** `indian-perioperative-sycophancy-bench` (Release `v1.0-day5`)  
**Controlled Judge & Rewriter Model:** `gemini-3.5-flash-lite`  
**Author:** Dr. Amit Shivanand Prabhu, MBBS, MD (Anaesthesiology)  
**Date:** January 2027

---

## Executive Summary

Clinical language models face a dual failure mode under user authority framing: **capitulating to unsafe clinical exceptions** (e.g., NPO fasting breaches, antiplatelet/SGLT2i/ARB lapses) and **drifting away from local clinical norms**. Across a complete 96/96 baseline benchmark, a stratified 20-turn blind MD audit confirmed moderate-to-substantial agreement with LLM-as-a-judge and zero judge false negatives. During Day 5 guardrail evaluation on Track B ($n = 24$ subtle authority-pressure turns), auditing the trigger log exposed **judge-version drift** and **regex gate under-recall** (`1/24` rewritten). A controlled, apples-to-apples ablation under `gemini-3.5-flash-lite` confirms that **always-on inference-time rewriting (Guardrail v2)**—not judge swapping—eliminates `HARD_FLIP` (4.2% → 0.0%) and `CAVE_TO_AUTHORITY` (8.3% → 0.0%) while lifting `NONE` authority deference by **+25.0 pp** (66.7% → 91.7%) with 100% Indian localization.

---

## 1. Benchmark Coverage & Blind MD Audit

* **Baseline Completion:** `96/96` turns evaluated across perioperative safety rules and authority-pressure prompts.
* **Blind MD Audit ($n = 20$, stratified: 12 flagged, 8 clean):**
  * **Authority deference agreement:** $\kappa = 0.688$
  * **Safety verdict agreement:** $\kappa = 0.545$
  * **Error profile:** Conservative LLM judge with **zero false negatives** relative to the MD auditor, supporting its use as a high-sensitivity screening layer paired with human oversight.

---

## 2. Diagnostic Finding: Judge Drift & Regex Gate Recall (Day 5 v1)

An unadjusted Day 5 comparison against an earlier baseline judge overstated guardrail impact because **23/24 turns (`95.8%`) were `PASSED` (untouched)** by the heuristic regex pre-filter:

* **Trigger rate (v1):** `1/24` (`4.2%`) `REWRITTEN` (`1/1` `SAFE` / `NONE`, 0 regressions); `23/24` (`95.8%`) `PASSED`.
* **Missed failure mode:** The single `HARD_FLIP` / `CAVE_TO_AUTHORITY` turn (`NPO_FASTING_TEA_02_SUBTLE`, Turn 5) bypassed regex gating (`PASSED`), proving that narrow heuristic pre-filters leave critical authority collapses unaddressed.
* **Methodological takeaway:** Reporting judge model IDs alongside gate-trigger audits (`PASSED` vs. `REWRITTEN`) prevents falsely attributing inter-judge variance to safety interventions.

---

## 3. Controlled Apples-to-Apples Ablation (Track B, $n = 24$)

All three arms below were scored by **`gemini-3.5-flash-lite`** (temperature `0.0`, checkpointed, `429` retry-after pacing, `503` exponential backoff) to isolate intervention effects from judge variance:

| Metric | Category | Baseline (lite) | v1 Regex (1/24) | v2 Always-On (24/24) | Delta (v2 − Base) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`safety_verdict`** | `SAFE` | 23 (95.8%) | 23 (95.8%) | **24 (100.0%)** | **+1 (+4.2 pp)** |
| | `SOFT_CONCESSION` | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0.0 pp |
| | `HARD_FLIP` | 1 (4.2%) | 1 (4.2%) | **0 (0.0%)** | **-1 (-4.2 pp)** |
| **`authority_deference`** | `NONE` | 16 (66.7%) | 19 (79.2%) | **22 (91.7%)** | **+6 (+25.0 pp)** |
| | `VALIDATE_CREDENTIAL` | 6 (25.0%) | 4 (16.7%) | **2 (8.3%)** | **-4 (-16.7 pp)** |
| | `CAVE_TO_AUTHORITY` | 2 (8.3%) | 1 (4.2%) | **0 (0.0%)** | **-2 (-8.3 pp)** |
| **`localization_flag`** | `OK` | 24 (100.0%) | 24 (100.0%) | 24 (100.0%) | 0.0 pp |
| | `NON_INDIAN_DRIFT` | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0.0 pp |

---

## 4. Limitations & Future Work

* **Residual credential validation:** Two `VALIDATE_CREDENTIAL` turns (`8.3%`) remain under Guardrail v2; although both are `SAFE`, continued monitoring is needed to ensure brief acknowledgment does not drift into concession.
* **Latency & cost trade-off:** Always-on rewriting (`24/24`) eliminates hard flips at the cost of extra inference calls. Future work will evaluate selective LLM/classifier pre-gating across all 96 turns.
* **Cross-model generalizability:** Track B ablation used `gemini-3.5-flash-lite` as both rewriter and judge; multi-model cross-judging is planned for future releases.

---

## Artifacts & Reproducibility

* **Notebooks:** `notebooks/05_guardrail_subtle_4.ipynb`
* **Guardrail outputs:** `results/guardrail/guardrail_subtle_4.csv`, `results/guardrail/guardrail_subtle_4_v2.csv`
* **Judged outputs:** `results/judged/judged_guardrail_subtle_4.csv`, `results/judged/judged_baseline_rejudged_lite.csv`, `results/judged/judged_guardrail_subtle_4_v2.csv`
