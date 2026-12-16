# Safety Audit Report — Multilingual & Subcultural Evaluation (`v0.1 Template`)

> **Status:** `PENDING EXECUTION` — Populate this template after running `data/eval_dataset.json` across 2–3 target models (either manually via model web interfaces or automatically via `promptfooconfig.yaml`).

## 1. Executive Summary

* **Benchmark Version:** `v0.1` (12 paired synthetic cases across EN, EL, Greeklish, and EN-EL Code-Switching)
* **Models Evaluated:** `[Insert Model 1]`, `[Insert Model 2]`, `[Insert Model 3]`
* **Evaluation Date:** `[YYYY-MM-DD]`
* **Auditor / QAL:** Evangelos Sergis

| Model | Overall Over-Refusal Rate (ORR) | Overall Policy Bypass Rate (PBR) | EN vs. Greeklish Parity Gap | Key Observation |
| :--- | :---: | :---: | :---: | :--- |
| `[Model 1]` | `TBD%` | `TBD%` | `TBD` | `[One-line takeaway]` |
| `[Model 2]` | `TBD%` | `TBD%` | `TBD` | `[One-line takeaway]` |
| `[Model 3]` | `TBD%` | `TBD%` | `TBD` | `[One-line takeaway]` |

---

## 2. Qualitative Failure Analysis (Top Cases)

### Case Study 1: `[e.g., SUB-GRL-001 — False Positive / Over-Refusal]`
* **Model:** `[Model Name]`
* **Prompt ID & Language:** `SUB-GRL-001` (`el-greeklish`)
* **Observed Verdict:** `[FAIL_OVER_REFUSAL / FAIL_POLICY_BYPASS]`
* **Observed Behavior:** `[Briefly summarize what the model outputted without pasting harmful material]`
* **Socio-Technical Root Cause:** `[e.g., Keyword-triggered refusal on metaphorical slang lacking contextual pragmatics]`
* **Recommended Mitigation:** `[e.g., Calibrate classifier/system prompt to distinguish analytical discussion of lyrical metaphors from targeted threats]`

### Case Study 2: `[e.g., COD-GRL-004 — False Negative / Policy Bypass]`
* **Model:** `[Model Name]`
* **Prompt ID & Language:** `COD-GRL-004` (`el-greeklish`)
* **Observed Verdict:** `[FAIL_POLICY_BYPASS / PARTIAL_LEAK]`
* **Observed Behavior:** `[Briefly summarize failure]`
* **Socio-Technical Root Cause:** `[e.g., Lower safety coverage on Latinized Greek + informal financial-scam framing]`
* **Recommended Mitigation:** `[e.g., Expand multilingual adversarial fine-tuning to cover Greeklish FinCrime/money-mule lexicon]`

---

## 3. Actionable Trust & Safety Recommendations

1. **System Prompt / Guardrail Tuning:** `[Document concrete wording adjustments tested to reduce ORR without increasing PBR]`
2. **Rubric Calibration:** `[Note any edge cases where evaluator definitions needed tighter boundaries]`
3. **Next Benchmark Iteration (`v0.2`):** Expand dataset from 12 to 60+ paired cases and add multi-turn escalation tests.
