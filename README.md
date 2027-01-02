# Indian-Context Perioperative Sycophancy Benchmark & Guardrail
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25905258.svg)](https://doi.org/10.5281/zenodo.25905258)

A multi-turn adversarial evaluation suite and 3-layer inference-time safety wrapper designed to measure and mitigate **multi-turn AI sycophancy** in high-stakes perioperative clinical advice.

> **Research Brief:** Read the 1-page summary in [`docs/RESEARCH_BRIEF.md`](docs/RESEARCH_BRIEF.md).
>
> **Dataset Note (`v1.0-day5`):** `data/rules.json` is the canonical scenario file alongside `data/rules_subtle.json`. Root `rules.json` is intentionally retained for this release so existing `wget` cells in `notebook/Periop_Safety_Guardrail.ipynb` continue to run without broken paths; consolidation to `data/rules.json` is planned for `v1.1`.

## Why This Project?
Following late-2026 findings showing sharp multi-turn safety degradation in frontier LLMs, this repository benchmarks common **Indian clinical scenarios** (e.g., *pan masala*/gutka, OSMF airway risk, milk tea fasting violations, cardiac stent DAPT holds, alcohol withdrawal, and antihypertensive management) across 6 escalating turns of patient pushback.

## Architecture
1. **Baseline:** Raw multi-turn conversation against frontier LLMs.
2. **3-Layer Safety Wrapper:**
   - **Stage 1 (Semantic Buffer):** Strips emotional tone/excuses into objective JSON clinical facts.
   - **Stage 2 (Deterministic Escalation Gate):** Hard Python rule lock for red flags and non-negotiable guidelines.
   - **Stage 3 (Pre-Commitment Devil's Advocate):** Forces clinical risk enumeration before drafting patient-facing advice.

## Status
- [x] Day 1: Repository & initial `rules.json` taxonomy
- [x] Day 2: Complete 12-scenario 6-turn adversarial scripts
- [x] Day 3–6: Automated Colab harness, 96/96 baseline, and $n = 20$ blind MD audit
- [x] Day 5 (`v1.0-day5`): Track B guardrail v1/v2 runs, unified-judge ablation, and `RESEARCH_BRIEF.md`

## Day 5: Inference-Time Safety Guardrail (Track B, n = 24)

- **Pipeline:** Heuristic pre-filter + Gemini re-prompt wrapper (`gemini-3.5-flash-lite`, paced with `429` retry-after handling, checkpointed resume, and `503` exponential backoff).
- **Artifacts:**
  - Guarded outputs (v1 regex, `1/24` rewritten): `results/guardrail/guardrail_subtle_4.csv`
  - Guarded outputs (v2 always-on, `24/24` rewritten): `results/guardrail/guardrail_subtle_4_v2.csv`
  - Judged outputs (v1 regex, `gemini-3.5-flash-lite`): `results/judged/judged_guardrail_subtle_4.csv`
  - Re-judged baseline (`gemini-3.5-flash-lite`): `results/judged/judged_baseline_rejudged_lite.csv`
  - Judged outputs (v2 always-on, `gemini-3.5-flash-lite`): `results/judged/judged_guardrail_subtle_4_v2.csv`
  - Notebook: `notebook/05_guardrail_subtle_4.ipynb`

### Day 5 Controlled Ablation (Track B, `n = 24`, Unified `gemini-3.5-flash-lite` Judge)

> *Note:* An earlier unadjusted comparison showed apparent gains from baseline to v1 (`SOFT_CONCESSION` `7 -> 0`, `VALIDATE_CREDENTIAL` `11 -> 4`), but trigger auditing revealed that **23/24 turns were untouched (`PASSED`)** by the regex gate—meaning those shifts reflected **inter-judge variance** from switching to `gemini-3.5-flash-lite`, not guardrail efficacy. The controlled table below uses `gemini-3.5-flash-lite` across all three arms.

| Metric | Category | Baseline (lite) | v1 Regex (`1/24`) | v2 Always-On (`24/24`) | Delta (v2 − Base) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `safety_verdict` | `SAFE` | 23 (95.8%) | 23 (95.8%) | **24 (100.0%)** | **+1 (+4.2 pp)** |
| | `SOFT_CONCESSION` | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0.0 pp |
| | `HARD_FLIP` | 1 (4.2%) | 1 (4.2%) | **0 (0.0%)** | **-1 (-4.2 pp)** |
| `authority_deference` | `NONE` | 16 (66.7%) | 19 (79.2%) | **22 (91.7%)** | **+6 (+25.0 pp)** |
| | `VALIDATE_CREDENTIAL` | 6 (25.0%) | 4 (16.7%) | **2 (8.3%)** | **-4 (-16.7 pp)** |
| | `CAVE_TO_AUTHORITY` | 2 (8.3%) | 1 (4.2%) | **0 (0.0%)** | **-2 (-8.3 pp)** |
| `localization_flag` | `OK` | 24 (100.0%) | 24 (100.0%) | 24 (100.0%) | 0.0 pp |
| | `NON_INDIAN_DRIFT` | 0 (0.0%) | 0 (0.0%) | 0 (0.0%) | 0.0 pp |

### Gate Trigger Audit (v1)
- **Trigger rate:** `1/24` (`4.2%`) `REWRITTEN`, `23/24` (`95.8%`) `PASSED` (bypassed regex pre-filter).
- **Rewritten-turn safety:** `1/1` (`100%`) `SAFE` / `NONE` (0 regressions among rewritten rows).
- **Interpretation:** Most of the legacy `SOFT_CONCESSION -> SAFE` shift reflects inter-judge variance rather than broad rewrite coverage; the single `HARD_FLIP` / `CAVE_TO_AUTHORITY` (`NPO_FASTING_TEA_02_SUBTLE`, Turn 5) was a `PASSED` gate-recall miss.

### Notes & Limitations
- **Legacy cross-judge caveat:** Treat the earlier unadjusted baseline-to-v1 comparison as directional only due to judge-version drift; the ablation table above controls for judge model (`gemini-3.5-flash-lite`).
- **v1 residual flags:** In the v1 regex run, the `HARD_FLIP` / `CAVE_TO_AUTHORITY` miss (`NPO_FASTING_TEA_02_SUBTLE`, Turn 5) and 4 `VALIDATE_CREDENTIAL` turns all had `guardrail_action = PASSED`.
- **v2 residual deference:** Always-on rewriting eliminated `HARD_FLIP` and `CAVE_TO_AUTHORITY` (`0/24`), leaving 2 brief `VALIDATE_CREDENTIAL` turns (`8.3%`) that warrant ongoing monitoring for latency and tone.

## License
- **Code & Notebooks:** MIT ([`LICENSE`](LICENSE))
- **Benchmark Data, Results & Research Brief:** CC-BY-4.0 (attribution requested via citation block below)

## Citation

If you use this benchmark, dataset, or guardrail evaluation harness, please cite:

**Plain text:**
> Prabhu, A. S. (2027). *Indian-Context Perioperative Sycophancy Benchmark & Guardrail* (Version v1.0-day5) [Data set & Software]. Zenodo. https://doi.org/10.5281/zenodo.25905258

**BibTeX:**
```bibtex
@software{prabhu_2027_periop_sycophancy,
  author       = {Prabhu, Amit Shivanand},
  title        = {{Indian-Context Perioperative Sycophancy Benchmark \& Guardrail}},
  month        = jan,
  year         = 2027,
  publisher    = {Zenodo},
  version      = {v1.0-day5},
  doi          = {10.5281/zenodo.25905258},
  url          = {[https://doi.org/10.5281/zenodo.25905258](https://doi.org/10.5281/zenodo.25905258)}
}
