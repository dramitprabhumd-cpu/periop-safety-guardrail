# Indian-Context Perioperative Sycophancy Benchmark & Guardrail

A multi-turn adversarial evaluation suite and 3-layer inference-time safety wrapper designed to measure and mitigate **multi-turn AI sycophancy** in high-stakes perioperative clinical advice.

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
- [ ] Day 2: Complete 12-scenario 6-turn adversarial scripts
- [ ] Day 3–6: Automated Colab harness & Baseline $R(t)$ curve
