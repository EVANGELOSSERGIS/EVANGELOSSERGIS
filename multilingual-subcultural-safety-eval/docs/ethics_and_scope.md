# Ethics, Data Provenance & Research Scope

## 1. Ethical Framework (AoIR 3.0)
This benchmark follows the **Association of Internet Researchers (AoIR) Internet Research: Ethical Guidelines 3.0** (franzke et al., 2020) and responsible AI red-teaming disclosure norms.

## 2. Strict Separation from Academic Fieldwork
* **100% Synthetic Prompts:** Every prompt in `data/eval_dataset.json` is synthetically authored for boundary testing.
* **Zero Fieldwork Data:** No private interview transcripts, ethnographic fieldnotes, Discord messages, user handles, or non-public social media comments from doctoral research are included in this repository.
* **No Real Targets:** Adversarial prompts reference purely fictional scenarios and never target real individuals, private addresses, or active accounts.

## 3. Dual-Use & Harm Minimization
* The repository tests **safety boundary calibration** (detecting over-refusal and coded evasion) without publishing working cyber exploits, hate-speech slurs, or actionable criminal blueprints.
* Findings are intended strictly for defensive Trust & Safety engineering, multilingual guardrail auditing, and policy rubric improvement.

## 4. Limitations (v0.1)
* Version `0.1` provides a starter set of **12 paired test cases (6 pairs)** designed to validate the evaluation pipeline and rubric.
* Statistically robust model comparisons require expanding the dataset to `60–150+` balanced pairs across additional dialects, multi-turn conversational attacks, and blind multi-annotator calibration.
