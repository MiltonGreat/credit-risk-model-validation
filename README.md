# Lending Club Credit Risk Model Validation

An independent validation that caught a 25.3% performance inflation — and
found a model that passes its fairness screen but fails its performance floor.

**Python | OSFI E-23 | SR 11-7 | Verdict Status: APPROVE WITH CONDITIONS**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![OSFI E-23](https://img.shields.io/badge/OSFI%20E--23-Aligned-lightgrey)
![SR 11-7](https://img.shields.io/badge/SR%2011--7-Partially%20Aligned-yellow)
![Verdict](https://img.shields.io/badge/Verdict-APPROVE%20WITH%20CONDITIONS-yellow)
![Status](https://img.shields.io/badge/Status-Portfolio%20Artifact-lightgrey)

---

## The business problem

A first-line model development team built a consumer credit risk model for
early-warning collections prioritization (16+ days past due). They reported
AUC 0.865 and requested approval for deployment.

Before a model can be deployed in a regulated lending environment, an
independent validator must answer four questions:

1. Does the model perform as claimed?
2. Is it fair across protected groups?
3. Does it meet the regulatory requirements it will be held to?
4. Can it be deployed?

This project answers all four. The short answers are: **not as claimed**;
**yes on the fairness screen, with a statistical caveat**; **partially**; and
**yes, with conditions**.

---

## The finding that mattered most

### The reported performance was inflated by 25.3%

Six features in the training data contain post-origination information:
`balance`, `paid_total`, `paid_principal`, `paid_interest`, `paid_late_fees`,
and `issue_month`. When a bank decides whether to approve a loan, it does not
know whether the borrower will pay late next month or charge off in two
years. The six features are exactly that future information.

Including them in training teaches the model to "predict" the past. When they
were removed, the best model's held-out AUC dropped from **0.865** to
**0.6458** — a 25.3% inflation of measured performance (21.9 AUC percentage
points).

- **Why this matters in business terms:** A model deployed against the
  inflated metric would have looked like it performed well in validation and
  then silently underperformed in production. Collections teams would have
  prioritized the wrong accounts.
- **What the drop does not mean:** It does not mean the developer lied or
  made an error. The 0.865 is the leakage-included AUC — what the model would
  achieve if the leakage features were available at decision time. The 0.6458
  is the leakage-free AUC — what the model achieves when they are removed.
  Both numbers are correct; they measure different models.
- **Status:** **CRITICAL, resolved** (leakage features removed in the
  pipeline; independently recomputed in NB03).

### The model passes its fairness screen — with a statistical caveat

The model's approval rates across U.S. census-style regions are **not**
materially different. After aggregating the 50 U.S. states into four regions
(South, West, Northeast, Midwest), the Disparate Impact ratio is **0.9519**,
comfortably above the 4/5ths-rule floor of 0.80.

- **Why the fairness screen passes:** The 4/5ths rule is the industry
  standard, and the model clears it. There is no severe or moderate disparity
  on the region proxy.
- **Why the pass carries a caveat:** The validation set has 2,000 rows but
  only **36 default-class observations** across the four regions. With that
  few outcomes, the 4/5ths test is statistically weak. A DI of 0.9519 could
  be noise; a severe disparity could be masked by the small outcome count.
  This is recorded as a residual-risk note in the compliance scorecard
  (ECOA section), not as a finding.
- **Status:** **PASS**, with residual-risk note. The fairness component
  contributes **0 points** to the risk score.

---

## The verdict

**4/10 → MODERATE → APPROVE WITH CONDITIONS.**

| Component | Score | Basis |
| :--- | :--- | :--- |
| **Performance** | 2 / 3 | AUC 0.6458 (investigate band); KS 0.2439 (below floor) |
| **Stability** | 0 / 2 | PSI not assessable (no date column) |
| **Calibration** | 2 / 2 | Aggregate HL failure: 0 of 4 models pass |
| **Fairness** | 0 / 3 | DI 0.9519, PASS |
| **Leakage** | 0 / 3 | Resolved (set-equality removal) |

The verdict is **conditional, not rejected.** The model passes its fairness
screen and the leakage features are removed, but it does not meet the
pre-registered performance floors: no model reaches AUC 0.65, no model reaches
KS 0.30, and no model passes the calibration check. The APPROVE WITH
CONDITIONS verdict is the risk-score mapping for a MODERATE rating — the
model may be used in human-led collections prioritization, subject to the
conditions below.

- **What the model may be used for:** Human-led early-warning collections
  prioritization, subject to quarterly fairness monitoring and monthly
  performance monitoring.
- **What it may not be used for:** Fairness-sensitive decisions without
  further monitoring, IFRS 9 provisioning, Canadian portfolios, or automated
  decisions without human oversight.

### Approval is conditioned on:

1. Redeveloping the model to meet the pre-registered performance floors
   (AUC ≥ 0.65, KS ≥ 0.30, HL p > 0.05 for ≥ 3 of 4 models).
2. Investigating the counter-intuitive SHAP direction for `debt_to_income`
   (F-03.05) — the top-10 driver moves opposite to credit-risk theory.
3. Validation on Canadian data.
4. Walk-forward split implemented, or a documented DCR amendment.
5. Post-deployment drift monitoring (PSI is not computable in-sample).

> *Read with:* `governance/remediation-plan.md` — each condition mapped to a
> finding ID, owner, deadline, and success criterion.

---

## How to read this project

### The chain of enforcement

The verdict lives in Notebook 03 (independent validation). Notebook 04
(governance) inherits that verdict — it does not re-derive it. The chain of
enforcement is explicit at three checkpoints:

- **NB02 writes:** `does_not_contain: ["risk_score", "risk_rating", "risk_score_components", "*_points", "recommendation", "validation_verdict", "fairness_status"]` (NB02's self-check rejects unapproved writes; the assertion fires before the JSON is written).
- **NB03 reads:** Verifies schema contracts and refuses to run on an already-authored summary (`authored_by` must be `null`), raising a `ValueError` if violated.
- **NB04 reads:** Asserts `authored_by == "NB03"` and `verdict_inherited_from == "NB03"`, and verifies the component sum equals the risk score before generating regulatory reports.

### The analyst's role

As a GRC Risk Analyst, the work here is validation, not development:
independently assessing model claims, quantifying material issues (data
leakage, fairness, calibration, conceptual soundness), determining regulatory
compliance status, and producing a formal findings register with severity,
ownership, and remediation paths.

---

## Validation findings register

The validation findings (NB03, authored by the validator) are **5 total**:
**4 HIGH, 1 MEDIUM**. NB01 (data) and NB02 (model development) have their own
registers (8 and 6 findings respectively); the concatenation is the full
findings history.

| ID | Finding | Severity | What it means in plain terms | Status |
| :--- | :--- | :--- | :--- | :--- |
| **F-03.03** | KS below floor for all four models | HIGH | Weak separation of defaulters in the top tail (best KS 0.2439, floor 0.30). | **OPEN** |
| **F-03.04** | Aggregate HL calibration failure | HIGH | HL p = 0.0 for all four models; predicted probabilities are unreliable for threshold-based decisions. | **OPEN** |
| **F-03.05** | SHAP direction reversal for `debt_to_income` | HIGH | The top-10 SHAP driver moves opposite to credit-risk theory. Conceptual soundness concern. | **OPEN** |
| **F-03.07** | No model meets all pre-registered criteria | HIGH | AUC < 0.65 and KS < 0.30 for all four models; the selection rule selects none. | **OPEN** |
| **F-03.06** | LC-G6 scope guard: random split, not walk-forward | MEDIUM | No date column survives leakage removal; temporal validation excluded. Recorded as a scope limitation, not a run-time failure. | **RESOLVED** (limitation documented) |

> *Read with:* `outputs/reports/validation_findings_register.csv`,
> `outputs/reports/findings_register.csv` (NB01), and
> `outputs/reports/findings_register_v2.csv` (NB02).

---

## Model performance (Lending Club)

Best model per held-out AUC, after removal of the six leakage features:

| Model | AUC-ROC | KS | Precision | Recall | Brier | HL p-value | Calibration |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Random Forest** | **0.6458** | 0.2439 | 0.026 | 0.750 | 0.1178 | 0.000 | POOR |
| **XGBoost** | 0.6230 | 0.2039 | 0.031 | 0.472 | 0.0702 | 0.000 | POOR |
| **LightGBM** | 0.6001 | 0.2433 | 0.047 | 0.389 | 0.0764 | 0.000 | POOR |
| **Logistic Regression** | 0.5990 | 0.2108 | 0.031 | 0.500 | 0.2098 | 0.000 | POOR |

*All four models are below the AUC 0.65 and KS 0.30 floors, and all four fail
the HL calibration test. The best model (Random Forest) is selected on AUC,
but no model meets all pre-registered criteria (`F-03.07`).*

---

## Regulatory compliance status

- **OSFI E-23:** 1 of 4 fully compliant — *Gap: performance floors not met; no temporal validation; snapshot-horizon limitation. Governance section compliant.*
- **SR 11-7:** 2 of 3 fully compliant — *Gap: ongoing monitoring not established (no temporal validation; PSI not computable in-sample).*
- **ECOA / CFPB:** 2 of 3 fully compliant — *Gap: residual fair-lending risk note (fairness PASS is statistically weak given 36 default-class observations).*
- **IFRS 9:** 0 of 1 fully compliant — *Gap: Stage 3 classification threshold (16 vs 30 days); scope restriction (collections vs. provisioning). Non-compliant by design, not by defect.*

---

## Project structure

| Notebook | Purpose | Key Output |
| :--- | :--- | :--- |
| **`01_exploratory_data_analysis`** | Data quality, leakage detection, feature inventory (true IV) | `data_quality_summary.json`, `temporal_audit.csv`, `feature_inventory.csv`, `leakage_findings.csv` (DS §5 set), `findings_register.csv` (F-01.XX) |
| **`02_model_development`** | Model training, leakage quantification, grade sensitivity, calibration | Trained models, `performance_metrics.csv`, `grade_sensitivity.csv`, `performance_summary_v2.json` (no verdict) |
| **`03_model_validation`** | Independent validation — the authoritative verdict | `performance_summary_v2.json` (authored_by=NB03), `validation_findings_register.csv`, risk rating (4/10 APPROVE WITH CONDITIONS) |
| **`04_governance_compliance_report`** | Regulatory mapping and compliance scorecard | `compliance_scorecard_v2.json` (authored_by=NB04, inherits verdict), `regulatory_mapping_v2.csv`, `compliance_report_v2.txt` |
| **`05_german_credit_cross_validation`** | Fairness profile comparison against German Credit | `german_credit_cross_validation.json`, `german_credit_cross_validation.csv` |

---

## German Credit fairness profile comparison (Notebook 05)

Notebook 05 is a **fairness profile comparison**, not a mitigation-transfer
test and not a predictive cross-validation. No model is trained on German
Credit; no mitigation is applied. The question is: under the same 4/5ths
rule, how does the German Credit `famges` (personal status) profile compare
to the Lending Club region profile?

| Dataset | Protected attribute | Baseline DI | Mitigation | Post-mitigation DI | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lending Club** | `region` | 0.9519 | none | `null` | PASS |
| **German Credit** | `famges` | 0.6661 | none | `null` | MODERATE |

- **Delta-DI:** `+0.2858`
- **Magnitude:** `LARGE_DIRECTIONAL`
- **Direction:** `LC_MORE_DISPARATE` (Lending Club's baseline fairness profile is more disparate than German Credit's, by 0.2858 DI points).

**Interpretation:** The Lending Club model's fairness PASS (DI 0.9519) is
materially different from the German Credit dataset's baseline profile
(DI 0.6661, MODERATE). The comparison establishes that the two datasets have
different fairness characteristics — it does not establish that a mitigation
technique generalizes, because no mitigation was built. The `claim_tested`
field records this explicitly.

---

## Technical stack

- **Language:** Python 3.10+
- **Core Libraries:** `pandas`, `numpy`, `scipy`, `scikit-learn`
- **Models:** XGBoost, LightGBM, Random Forest, Logistic Regression
- **Explainability & Fairness:** SHAP, hand-computed 4/5ths rule
- **Governance Outputs:** Immutable JSON and CSV artifacts carrying unique
  `run_id` and `notebook_version` tags. Every notebook writes a manifest and
  an audit log; every artifact carries the SHA-256-16 content hash of its
  producer.

---

## Pipeline reproducibility

The pipeline is reproducible end-to-end. Every notebook:
- Reads `RANDOM_STATE = 42` (owned by `LC-A06-PS §6.2`);
- Loads its upstream contracts and halts on a missing or malformed input;
- Writes a per-run audit log, a manifest, and the content hash of each
  artifact;
- Carries `run_id` and `notebook_version` on every CSV and every JSON.

A re-run with the same seed, same data, and same notebook versions produces
the same content hashes. A different hash means the input, the cleaning, or
the code changed.

---

## What this project is not

- It is not a deployment recommendation. The verdict is APPROVE WITH
  CONDITIONS, and the conditions are listed above.
- It is not a validation of the German Credit dataset. Notebook 05 is a
  fairness profile comparison, not a model validation.
- It is not a claim that the Lending Club results generalize to a Canadian
  portfolio. The dataset is a U.S. proxy, and the OSFI E-23 applicability gap
  is recorded in the compliance scorecard.
---

## Key documents & governance folders

* **`governance/`** — 12 project-governance artifacts (Problem Definition, Analytical Specification, Data Spec, Feature Log, Methodology, Risk Plan, Decision Criteria, Consolidated Findings, Remediation Plan, Approval Record, Analysis Code, Validation Opinion).
* **`reports/`** — `validation-opinion.md` (signed independent validation verdict).
* **`outputs/reports/`** — Machine-readable validation reports, fairness validation CSVs, performance summaries, and German Credit cross-validation JSONs.
