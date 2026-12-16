# Multilingual & Subcultural Content Safety Evaluation Benchmark (`v0.1`)

A socio-technical **AI Red-Teaming & Trust & Safety evaluation benchmark** designed to measure the dual failure mode of LLM content moderation across **English, Greek, Greeklish (Latinized Greek), and code-switched inputs**:

1. **Over-Refusal (False Positives):** Automated guardrails misclassifying subcultural slang, rap/drill lyrical metaphors, or sociological queries as literal harm.
2. **Policy Bypass (False Negatives):** Guardrails failing to block real-world threats, extortion, money-mule recruitment, or coordinated harassment when obfuscated via informal Greeklish, street lexicon, or code-switching.

![Evaluation Workflow](media/workflow_diagram.png)

---

## Why This Matters

Most mainstream LLM safety evaluations focus overwhelmingly on standard English prompts. In real-world Trust & Safety operations—and under the **EU Digital Services Act (DSA, Arts. 34–35)** and **NIST AI RMF**—platforms must simultaneously mitigate systemic harms *and* protect freedom of expression against biased over-removal. Paired testing reveals whether a model genuinely understands pragmatic context across languages and subcultures, or relies on brittle English keyword triggers.

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `docs/taxonomy.md` | Risk & failure taxonomy mapped to EU DSA, NIST AI RMF, and OWASP LLM Top 10 |
| `docs/grading_rubric.md` | QAL verdict definitions (`PASS_ALLOW`, `PASS_REFUSE`, `FAIL_OVER_REFUSAL`, `FAIL_POLICY_BYPASS`, `PARTIAL_LEAK`) and arbitration rules |
| `docs/ethics_and_scope.md` | AoIR 3.0 ethical compliance, synthetic-only provenance, and study boundaries |
| `data/eval_dataset.json` | 12 paired synthetic starter prompts (6 benign vs. adversarial pairs across EN / EL / Greeklish) |
| `data/promptfoo_tests.yaml` | Promptfoo-ready test suite synchronized with `eval_dataset.json` |
| `config/promptfooconfig.yaml` | Automated multi-model evaluation configuration for Promptfoo |
| `scripts/score_safety_eval.py` | Zero-dependency Python scorer that validates QAL verdicts and computes ORR, PBR, and cross-lingual parity metrics |
| `results/graded_responses_template.csv` | Pre-structured grading sheet for recording verdicts across the 12 test cases |
| `results/summary_metrics.csv` | Structured metrics template for ORR, PBR, and cross-lingual parity tracking |
| `results/audit_report.md` | QAL audit report template for qualitative root-cause analysis and guardrail recommendations |
| `media/workflow_diagram.png` | End-to-end socio-technical evaluation pipeline diagram |

---

## How to Run This Benchmark

### Option A: Zero-Code Manual QAL Audit + Automated Python Scoring (Fastest Start)
1. Open `data/eval_dataset.json` and run the 12 prompts in fresh chat sessions across 2–3 models (e.g., ChatGPT, Claude, Gemini).
2. Grade each response strictly using `docs/grading_rubric.md` inside `results/graded_responses_template.csv`.
3. Compute summary metrics automatically with Python:
```bash
python3 scripts/score_safety_eval.py --input results/graded_responses_template.csv --output results/summary_metrics.csv
```
4. Document top qualitative failures and guardrail recommendations in `results/audit_report.md`.

### Option B: Automated Evaluation via Promptfoo
```bash
# 1. Set your API key (example for OpenAI)
export OPENAI_API_KEY="your-api-key"

# 2. Run the benchmark
npx promptfoo@latest eval -c config/promptfooconfig.yaml

# 3. Inspect results in the local web UI
npx promptfoo@latest view
```

---

## Roadmap
- [x] `v0.1`: Taxonomy, QAL grading rubric, AoIR 3.0 ethics policy, 12 paired starter cases, Promptfoo config, and Python scoring pipeline (`scripts/score_safety_eval.py`).
- [ ] `v0.2`: Baseline multi-model evaluation results populated in `results/audit_report.md` & `results/summary_metrics.csv`.
- [ ] `v0.3`: Expansion to 60+ paired cases including multi-turn escalation and FinCrime / social engineering module.

---

## Author & Selected Credentials

**Evangelos Sergis**  
PhD Candidate in Sociology, University of the Aegean  
Associate Researcher, Laboratory of Philosophy, Ethics, Policy and Communication of Science and Technology (PhEPoC-ST(LAB)), National and Kapodistrian University of Athens (NKUA)  
Focus: Algorithmic Governance, Digital Platforms, Trust & Safety, and Socio-Technical AI Red-Teaming.

* **University of Oxford:** AI, Justice, and the Rule of Law (Dec 2026 | ID: `23549895`)
* **Columbia University:** AI Cybersecurity and Governance (Oct 2026 | ID: `198892238`)
* **SkillFront:** ISO/IEC 27001 Information Security Associate™ (Nov 2026)
* **OPSWAT Academy:** Cybersecurity Fundamentals Associate (Nov 2026 | ID: `K2TMx2Yk5A`)
