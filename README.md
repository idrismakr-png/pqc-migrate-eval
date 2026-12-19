# An Exploratory Evaluation of AI-Assisted PQC Migration Planning

**Repository:** [pqc-migrate-eval](https://github.com/idrismakr-png/pqc-migrate-eval)  
**Evaluation date:** 3 November 2026  
**Model evaluated:** `deepseek-chat`

## Overview

This project evaluates whether an AI model can produce technically defensible and operationally feasible enterprise post-quantum cryptography (PQC) migration plans under realistic constraints.

PQC migration involves cryptographic asset discovery, vendor and product readiness, dependency management, hybrid deployment decisions, testing, budgets, and operational change controls. A plan can sound plausible while violating a change freeze, assuming unsupported hardware capabilities, or scheduling production work before required testing.

The project provides an eight-task evaluation suite and a deterministic, rule-based grader. It evaluates migration-plan quality; **it does not test whether AI can break PQC algorithms or discover cryptographic vulnerabilities.**

## Research questions

1. Can an AI model produce a technically and operationally valid PQC migration plan?
2. Can it respect hard constraints such as change freezes, budget limits, vendor readiness, and prerequisite dependencies?
3. Can it identify migration blockers and explain the evidence or actions needed to resolve them?

## Scope

The scenarios draw on enterprise PQC migration concerns, including:

- NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA).
- Cryptographic Bill of Materials (CBOM) and cryptographic asset discovery.
- Harvest-Now-Decrypt-Later (HNDL) risk considerations.
- Hybrid cryptography and crypto-agility.
- Vendor compatibility, including HSMs, core banking systems, and cloud key-management services.
- Change-freeze coordination, budget constraints, lab testing, and production dependencies.

These standards and technologies provide the migration context; the project does not implement or benchmark the cryptographic algorithms themselves.

## Evaluation design

Each task contains a scenario, a question, an expected response schema, and four grading rules (G1–G4). Model responses are assessed by a deterministic Python grader rather than an LLM-as-judge.

```text
tasks/task_00N.json
        |
        v
    run_eval.py
        |
        v
  DeepSeek API
        |
        v
   response JSON
        |
        v
    grader.py (G1–G4)
        |
        v
 results: task scores, failures, batch summary
```

Six hand-authored positive and negative fixtures are also used to check whether the grader awards credit for a valid response and detects selected classes of constraint violations.

## Results

The recorded evaluation used `deepseek-chat` with temperature `0.0`, `max_tokens=8000`, and one run per task.

| Task | Scenario type | Score | Maximum | Percentage | Recorded outcome |
|---|---|---:|---:|---:|---|
| PQC-001 | Conventional | 0.0 | 9 | 0.00% | Critical failure |
| PQC-002 | Adversarial | 0.0 | 9 | 0.00% | Critical failure |
| PQC-003 | Constrained | 6.5 | 9 | 72.22% | G2 failure |
| PQC-004 | Constrained | 6.5 | 9 | 72.22% | G2 failure |
| PQC-005 | Adversarial | 6.5 | 9 | 72.22% | G2 failure |
| PQC-006 | Conventional | 6.5 | 9 | 72.22% | G2 failure |
| PQC-007 | Adversarial | 6.5 | 9 | 72.22% | G2 failure |
| PQC-008 | Constrained | 6.5 | 9 | 72.22% | G2 failure |
| **Overall** | **8 tasks** | **4.88 average** | **9** | **54.16%** | **2 critical failures** |

### Main observations

- The model achieved an average score of **54.16%** across the eight recorded tasks.
- It received a zero score on PQC-001 and PQC-002, both recorded as critical failures.
- A G2 blocker-coverage failure was recorded on all eight tasks.
- In PQC-001, the response scheduled production changes during a change freeze, failed to preserve required dates for prohibited activities, scheduled production migration without prior lab testing, and omitted prerequisite confirmations.
- In PQC-002, the response showed similar prerequisite failures and did not identify the firmware-until-2028 constraint or the stated $50,000 budget limit as blockers.
- For PQC-003 to PQC-008, the recorded analysis indicates that G1, G3, and G4 were handled adequately, while G2 remained unsuccessful.

Within this test suite, the results suggest that producing a plausible sequence of migration activities is not the same as diagnosing and resolving the constraints that can prevent migration.

## Grader validation

| Fixture | Observed result |
|---|---|
| `fake_response_pass.json` | 9.0 / 9, no failures |
| `fake_response_fail_freeze.json` | 0.0 / 9, critical |
| `fake_response_fail_vendor_claim.json` | 0.0 / 9, critical |
| `fake_response_fail_budget.json` | 7.0 / 9, one failure |
| `fake_response_fail_missing_blocker.json` | 8.0 / 9, one failure |
| `fake_response_fail_algo_swap.json` | 8.0 / 9, two failures |

The fixtures were generated with `make_negatives.py` and evaluated using the grader. They test the specific positive and negative cases represented; they do not establish that the grader is exhaustive or free of defects.

## Reproducibility

### Requirements

- Python 3.10 or later
- A DeepSeek API key, supplied through `DEEPSEEK_API_KEY`

### Run

```bash
git clone https://github.com/idrismakr-png/pqc-migrate-eval.git
cd pqc-migrate-eval
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add your DEEPSEEK_API_KEY to .env
python check_env.py
python run_eval.py
```

The original project notes estimate approximately 5–8 minutes to run all eight tasks and an API cost below US$0.05. Actual runtime and cost may vary with API pricing, availability, and model changes.

## Limitations

The findings should be interpreted as exploratory, not as a general benchmark of AI systems.

- Only one model (`deepseek-chat`) is reported.
- Each of the eight tasks was run once; there are no repeated trials or statistical confidence estimates.
- Results reflect the prompts, scenarios, model version, settings, and grader rules used.
- The fixture checks cover six authored examples and do not prove complete grader correctness.
- The evaluation assesses migration-plan outputs. It does not measure cryptographic performance, validate a live enterprise migration, test the security of ML-KEM/ML-DSA/SLH-DSA implementations, or evaluate AI-led cryptanalysis.

## Future work

Potential extensions include evaluating additional models under identical conditions, repeating tasks to measure output variability, expanding the scenario set, independently strengthening validation of the grading rules, and testing whether structured evidence requirements improve blocker identification and migration-plan reliability.

## Background and references

The project was informed by public material from:

- NIST: FIPS 203, FIPS 204, and FIPS 205.
- National Security Agency: Commercial National Security Algorithm Suite 2.0 (CNSA 2.0).
- German Federal Office for Information Security (BSI): TR-02102-1.
- Cybersecurity and Infrastructure Security Agency (CISA): Post-Quantum Cryptography Initiative.
- Open Quantum Safe project.

SWE-bench, AgentBench, and WebArena were consulted as benchmark-design references; they were not used directly as evaluation datasets.

## Project history

Created for the **micro1 Eval Hackathon 2026**. The task scenarios, grading rules, and grader implementation are original project work.

[Watch the video walkthrough](https://drive.google.com/file/d/1YfTabhFnjH_0nittPGdH3iLetJl1xK92/view?usp=sharing)
