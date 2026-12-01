---
artifact_id: LC-A05-MD
version: 2.0
status: pre-registration
project: Lending Club Consumer Credit Risk Model Validation
document_title: Methodology Document
---

# LC-A05-MD — Methodology Document

> **What this document is.** This is the pre-registration specification for *how* the Lending Club validation analysis will be implemented and validated. It states what will be computed, from what inputs, using what method, to produce what output — precisely enough that a second analyst, given the same inputs, could produce the same output. It contains no measured results and no selections; those are outcomes determined by the pre-registered criteria in LC-A01-PDR §6 and recorded in the validation report. A methodology document that states its own results cannot be checked against execution.

This document answers six questions (§1–§6) and then fixes four specification sections (§7–§10): frozen parameters, the training/evaluation pipeline, fairness and calibration method, and planned limitations.

---

## §1. What candidate methodologies are considered?

Four candidate model classes will be evaluated under identical frozen hyperparameters (§7) and identical data inputs (§8):

| Candidate | Description | Role in the comparison | Interpretability |
|-----------|-------------|------------------------|------------------|
| A — Logistic Regression | Linear model on application-time features | Linear baseline for discrimination | High |
| B — XGBoost | Gradient-boosted decision trees | Non-linear interaction capture | Medium |
| C — Random Forest | Bagged decision-tree ensemble | Robust non-linear ranking and stability | Medium |
| D — LightGBM | Gradient-boosted framework | Alternative boosting architecture; calibration/diagnostic comparison | Medium |

**Selection rule (pre-registered).** The selected model is the candidate that (a) meets every pre-registered criterion in LC-A01-PDR §6 on the held-out set, and (b) among those, has the highest held-out AUC-ROC. Ties are broken in favor of the more parsimonious model (fewer estimated parameters). The selection outcome is recorded in the validation report; it is not stated here.

---

## §2. What baselines are used for comparison?

- **Linear baseline.** Logistic Regression (§1, Candidate A) on application-time features only. This establishes the linear performance floor and determines whether non-linear models yield a meaningful gain over traditional scoring.
- **Leakage-free vs. unadjusted baseline.** A structural comparison in which the leakage-free feature space (§8) is compared against the unadjusted feature space, to isolate the performance impact of post-origination contamination. This is a diagnostic; it is not a selection criterion.

---

## §3. What performance measures apply?

Metrics are computed on the held-out set unless stated otherwise. Metrics marked **[pre-registered]** are criteria in LC-A01-PDR §6; all others are diagnostics.

| Metric | Status | Notes |
|--------|--------|-------|
| AUC-ROC | [pre-registered] ≥ 0.65 | Primary discrimination metric. |
| KS statistic | [pre-registered] ≥ 0.30 | Computed from the ROC curve. The PDR pre-registers only the ≥ 0.30 floor; no secondary KS threshold is pre-registered. |
| Region-level disparate impact (DI) | [pre-registered] ≥ 0.80 | Method in §9. |
| Hosmer–Lemeshow p | [pre-registered] > 0.05 for ≥ 3 of 4 model classes | Degeneracy check in §5. |
| SHAP direction check | [pre-registered] | Method in §6. |
| PR-AUC, Brier score, Log Loss, Accuracy, Precision, Recall, F1 | diagnostic | Reported for all four candidates; not pre-registered criteria. Precision at the operating threshold is a post-hoc business-cost decision (LC-A01-PDR §6). |

**Operating threshold.** The Youden-optimal threshold is computed on the **training split only** and applied unchanged to the held-out set. Computing it on the held-out set and reporting metrics at that threshold would be leakage and is prohibited.

**Class imbalance.** The default class is a small minority of the sample (the exact rate is a data property reported in the validation report, not here). Evaluation therefore emphasizes precision/recall and PR-AUC; accuracy is reported as a diagnostic only.

---

## §4. How is the methodology validated?

The validation is independent of the model development and is enforced structurally:

- **Independent recomputation.** The validation notebook recomputes every metric directly from the model's stored predictions rather than from developer-reported metric files. The reconciliation tolerance between the developer's reported value and the validator's recomputation is **1e-6** (absolute). A breach of tolerance fails the validation for that metric.
- **Calibration and degeneracy check.** Hosmer–Lemeshow is computed with 10 percentile bins. An HL p-value of exactly 0.0 or 1.0 is flagged as a numerical artifact (degenerate binning or separation) rather than treated as a valid calibration outcome; flagged cases are reported as "calibration indeterminate" and do not count toward the "≥ 3 of 4" criterion.
- **Verdict ownership.** Training and verdict authorship are separated: the training notebook fits models and writes predictions without authoring a verdict; a separate validation notebook independently computes metrics, applies the pre-registered criteria, and authors the verdict and risk score. Downstream notebooks inherit results only through schema-checked assertions, not by re-deriving them.

---

## §5. How is the model explained?

Model transparency and alignment with credit-risk theory will be verified as follows:

- **Feature importance and directionality.** SHAP TreeExplainer is applied to a random sub-sample of the held-out set (see §7 for the sub-sample size and seed), and the top-ranked features by mean absolute SHAP value are extracted.
- **Direction check.** The sign of the SHAP contribution for each top-ranked feature is compared against established credit-risk theory (e.g., higher income and lower debt-to-income should reduce predicted default risk). A sign reversal on a pre-specified feature set constitutes a conceptual-soundness failure under LC-A01-PDR §6 and is recorded as such.

---

## §6. Frozen parameters

All parameters are frozen before execution. Library versions are pinned; the string "default" is not an acceptable value in this table.

| Parameter | LR | XGBoost | Random Forest | LightGBM |
|-----------|----|---------|---------------|----------|
| n_estimators | — | 100 | 100 | 100 |
| max_depth | — | 4 | 6 | 4 |
| learning_rate | — | 0.1 | — | 0.1 |
| subsample | — | 0.8 | — | 0.8 |
| colsample_bytree | — | 0.8 | — | 0.8 |
| class_weight / scale_pos_weight | `balanced` | derived (see note) | `balanced` | `balanced` |
| C (regularization) | 1.0 | — | — | — |
| solver | lbfgs | — | — | — |
| random_state | 42 | 42 | 42 | 42 |
| n_jobs | — | — | -1 | 1 |
| library version | scikit-learn (pinned) | xgboost (pinned) | scikit-learn (pinned) | lightgbm (pinned) |

**Derived parameter (XGBoost `scale_pos_weight`).** Computed at runtime as (number of negatives / number of positives) in the **training split**, not hard-coded, so that it remains correct if the split changes. The value used is logged by the training notebook.

**SHAP sub-sample.** SHAP is computed on a random sub-sample of the held-out set, size and `random_state` fixed in the analytical specification (AS-001); the size and seed are recorded in the training notebook and repeated in the validation report.

**Seed requirement.** `RANDOM_STATE = 42` (AS-001 §8). Changing the seed invalidates all reproducibility claims.

---

## §7. Training and evaluation pipeline

The pipeline is executed in this fixed order; a second analyst following these steps on the same inputs will reproduce the output.

1. **Load.** Read `loans_full_schema.csv` (hash recorded in DS-001 §2.1); no substitution.
2. **Filter.** Apply the target definition in LC-A01-PDR §5: map the default and performing statuses to 1 and 0; exclude "anything else" rows from training and evaluation.
3. **Split.** Random stratified 80/20 train/held-out split on the target, `random_state = 42`. The split is made **after** the filter step (step 2) and **before** any fitting.
4. **Fit.** Fit each candidate (§1) on the training split with the frozen parameters in §6.
5. **Threshold.** Compute the Youden-optimal threshold on the training split; apply it unchanged to the held-out set.
6. **Evaluate.** Compute the metrics in §3 on the held-out set; run the fairness and calibration methods in §8.
7. **Explain.** Run the SHAP method in §5 on the held-out sub-sample.

**Split exception (recorded).** Walk-forward splitting is the prescribed method for time-ordered data. It is not used here because the `issue_month` column is removed during leakage elimination (DS-001 §7), leaving no usable date column. The random stratified split above is used instead. **Consequence:** the model is not time-validated and population stability (PSI) cannot be computed. This is a known limitation, recorded in §9 as M1 and tracked as a planned open item in MAP-RP-001.

**Class imbalance handling.** `class_weight="balanced"` (LR, RF, LightGBM) and the derived `scale_pos_weight` (§6; XGBoost) are used. No synthetic oversampling (e.g., SMOTE) is applied; the natural data distribution is preserved.

---

## §8. Fairness and calibration method

- **Fairness proxy.** Region (Census region), the lowest-cardinality geographic proxy available. The 4/5ths rule is applied to the **selection rate** at the pre-registered operating threshold (§3), computed on the **held-out set**. A group is included in the comparison only if it has at least N = 30 **default-class** observations in the held-out set (group-size sufficiency, FD-03); groups below that threshold are reported as "insufficient for DI" and do not enter the DI computation. The reference group and the DI formula are those in the analytical specification (AS-001).
- **Calibration.** Hosmer–Lemeshow (10 percentile bins) plus a logistic regression of the observed outcome on the predicted probability, reported as slope and intercept. The slope is evaluated against the ideal of 1.0 and the intercept against 0.0; the acceptance band is fixed in AS-001. Degenerate HL outcomes are handled per §4.

---

## §9. Known methodological limitations and planned open items

Each item is a **risk stated in advance**, not a finding. If the condition occurs, the corresponding open item will be opened in MAP-RP-001 and referenced in the validation report.

| ID | Limitation / planned open item | Impact | Tracking |
|----|-------------------------------|--------|----------|
| M1 | Random stratified split instead of walk-forward (because `issue_month` is removed during leakage elimination). | The model will not be time-validated; PSI cannot be computed. This is a known limitation stated in advance. | Planned open item in MAP-RP-001. |
| M2 | Four-model comparison is not exhaustive. | The comparison is informative, not a claim of optimality. | Documented. |
| M3 | SHAP is computed on a sub-sample, not the full held-out set. | Feature importance is indicative, not exhaustive. | Method fixed in §5 and §6; documented. |
| M4 | HL calibration may be degenerate for some model classes (p = 0.0 or 1.0). | Calibration may be indeterminate for those classes; the "≥ 3 of 4" criterion accommodates this per §4. | Degeneracy check in §4; planned open item in MAP-RP-001 if it occurs. |
| M5 | Region is a proxy for protected attributes the dataset does not contain. | Fairness findings are indicative, not definitive; residual fair-lending risk remains (LC-A01-PDR §7). | Documented; residual risk accepted for internal sign-off. |
| M6 | DI is computed at a single operating threshold. | The sensitivity of DI to the operating point is untested. | Documented. |

---

## Appendix A — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- **§1's selection rule** is the lesson from the PDR repeated at the method level: state the *rule*, never the *result*. Pair with the v1.2 "Selected?" column as a negative example.
- **§6's pinned library versions and derived-parameter note** are the reproducibility lesson: "default" is not a frozen value, and a magic number that is really a data function must be shown as a formula.
- **§7's numbered pipeline** is the test of the whole document: a second analyst should be able to execute steps 1–7 in order and land on the same output. Have students trace one metric (e.g., KS) through the pipeline.
- **§4's verdict-ownership chain** is the governance lesson: the notebook that fits does not author the verdict.
- **§9** teaches the difference between a limitation stated in advance and a finding discovered afterward. Have students convert each M-item into a finding sentence and spot what changed.

## Appendix B — Revision log

| Version | Change |
|---------|--------|
| 1.0 | Initial draft. |
| 1.2 | Added four-candidate comparison, frozen-parameter table, split exception, fairness/calibration section, limitations table. |
| 2.0 | Removed the model-selection result and all execution language. Reconciled KS, precision, and metric status with LC-A01-PDR §6. Replaced "default" with frozen values and added library-version pins. Converted `scale_pos_weight` to a derived runtime parameter. Specified the Youden threshold set, the split order, the DI set and sufficiency definition, and the HL acceptance handling. Rewrote §9 from findings into pre-stated risks. Renamed §6 to "How is the model explained?" and separated notebook IDs into the governance method. Added the selection rule and the pipeline. Moved teaching notes to Appendix A. |
