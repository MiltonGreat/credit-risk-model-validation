---
artifact_id:    LC-A05-MD
version:        2.2
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Methodology Document
---

# LC-A05-MD — Methodology Document

> **What this document is.** This is the pre-registration specification for how the Lending Club validation analysis will be implemented and validated. It states what will be computed, from what inputs, using what method, to produce what output — precisely enough that a second analyst, given the same inputs, could produce the same output. It contains no measured results and no selections; those are outcomes determined by the pre-registered criteria in LC-A01-PDR §6 and recorded in the validation report. A methodology document that states its own results cannot be checked against execution.

This document answers six questions (§1–§6) and then fixes four specification sections (§7–§10): frozen parameters, the training/evaluation pipeline, fairness and calibration method, and planned limitations.

**Dependency note (v2.2).** Earlier drafts deferred the seed, the DI formula and reference group, and the SHAP sub-sample to the analytical specification (AS-001). Those items are now specified in this document or in the documents that own them (seed: LC-A06-PS §6.2; SHAP sub-sample: §5 and §6 below; DI formula and reference group: §8 below). AS-001 is no longer a required input to reproduce the analysis. The v2.1 → v2.2 increment adds two cross-document alignments: the §3 precision row now states the PDR's non-criterion position explicitly, and §2 adds `grade_sensitivity.csv` as a required diagnostic artifact (matching LC-A04-FDL v2.3 §4 and LC-A06-PS §4.2). Neither is a method change.

## §1. What candidate methodologies are considered?

Four candidate model classes will be evaluated under identical frozen hyperparameters (§6) and identical data inputs (§7):

| Candidate | Description | Role in the comparison | Interpretability |
|---|---|---|---|
| A — Logistic Regression | Linear model on application-time features | Linear baseline for discrimination | High |
| B — XGBoost | Gradient-boosted decision trees | Non-linear interaction capture | Medium |
| C — Random Forest | Bagged decision-tree ensemble | Robust non-linear ranking and stability | Medium |
| D — LightGBM | Gradient-boosted framework | Alternative boosting architecture; calibration/diagnostic comparison | Medium |

**Selection rule (pre-registered).** The selected model is the candidate that (a) meets every pre-registered criterion in LC-A01-PDR §6 on the held-out set, and (b) among those, has the highest held-out AUC-ROC. Ties are broken in favor of the more parsimonious model (fewer estimated parameters). The selection outcome is recorded in the validation report; it is not stated here.

## §2. What baselines and diagnostics are used for comparison?

- **Linear baseline.** Logistic Regression (§1, Candidate A) on application-time features only. This establishes the linear performance floor and determines whether non-linear models yield a meaningful gain over traditional scoring.
- **Leakage-free vs. unadjusted baseline.** A structural comparison in which the leakage-free feature space (§7) is compared against the unadjusted feature space, to isolate the performance impact of post-origination contamination. This is a diagnostic; it is not a selection criterion. Output artifact: `leakage_comparison_validation.csv` (LC-A06-PS §4.3, NB03).
- **Grade sensitivity diagnostic (v2.2).** The proxy mitigation in LC-A04-FDL §4 requires results with and without `grade`/`sub_grade`. This is a required diagnostic, not a selection criterion: it shows how much of the model's discrimination is carried by the platform's proprietary score. Output artifact: `grade_sensitivity.csv` (`Model`, `With_Grade_AUC`, `Without_Grade_AUC`, `Delta_AUC`; LC-A06-PS §4.2, NB02). A material `Delta_AUC` is recorded in the validation report as context for the proxy limitation; it does not trigger re-selection. The selected model remains the one chosen under the §1 rule on the full feature set.

## §3. What performance measures apply?

Metrics are computed on the held-out set unless stated otherwise. Metrics marked [pre-registered] are criteria in LC-A01-PDR §6; all others are diagnostics.

| Metric | Status | Notes |
|---|---|---|
| AUC-ROC | [pre-registered] ≥ 0.65 | Primary discrimination metric. |
| KS statistic | [pre-registered] ≥ 0.30 (floor), ≥ 0.40 (strong) | Computed from the ROC curve. Both tiers are pre-registered in LC-A01-PDR §6; the DCR §3.1 maps the 0.30–0.40 band to 1 risk-score point. |
| Region-level disparate impact (DI) | [pre-registered] ≥ 0.80 | Method in §8. |
| Hosmer–Lemeshow p | [pre-registered] > 0.05 for ≥ 3 of 4 model classes | Degeneracy check in §4. |
| SHAP direction check | [pre-registered] | Method in §5. |
| PR-AUC, Brier score, Log Loss, Accuracy, Precision, Recall, F1 | diagnostic | Reported for all four candidates; not pre-registered criteria. **Precision is explicitly a non-criterion per LC-A01-PDR §6** (precision at the operating threshold is a post-hoc business-cost decision, recorded in the validation report, not scored by the DCR). Accuracy is reported as a diagnostic only because the target is severely imbalanced. |

**Operating threshold.** The Youden-optimal threshold is computed on the training split only and applied unchanged to the held-out set. Computing it on the held-out set and reporting metrics at that threshold would be leakage and is prohibited.

**Class imbalance.** The default class is a small minority of the sample (the exact rate is a data property reported in the validation report, not here; see LC-A03-DS §6 L4 for the snapshot-horizon context). Evaluation therefore emphasizes precision/recall and PR-AUC; accuracy is reported as a diagnostic only.

## §4. How is the methodology validated?

The validation is independent of the model development and is enforced structurally:

1. **Independent recomputation.** The validation notebook recomputes every metric directly from the model's stored predictions rather than from developer-reported metric files. The reconciliation tolerance between the developer's reported value and the validator's recomputation is 1e-6 (absolute). A breach of tolerance fails the validation for that metric.
2. **Calibration and degeneracy check.** Hosmer–Lemeshow is computed with 10 percentile bins. An HL p-value of exactly 0.0 or 1.0 is flagged as a numerical artifact (degenerate binning or separation) rather than treated as a valid calibration outcome; flagged cases are reported as "calibration indeterminate" and do not count toward the "≥ 3 of 4" criterion.
3. **Verdict ownership.** Training and verdict authorship are separated: the training notebook fits models and writes predictions without authoring a verdict; a separate validation notebook independently computes metrics, applies the pre-registered criteria, and authors the verdict and risk score. Downstream notebooks inherit results only through schema-checked assertions, not by re-deriving them. The validation notebook owns the DCR §3.1–§3.6 point-mapping logic (LC-A06-PS §2); the training notebook emits no point or score fields (LC-A06-PS §3, NB02 criterion 3). The same rule applies to the diagnostics in §2: the training notebook emits the raw `leakage_comparison` and `grade_sensitivity` numbers, and the validation notebook interprets them.

## §5. How is the model explained?

Model transparency and alignment with credit-risk theory will be verified as follows:

1. **Feature importance and directionality.** SHAP TreeExplainer is applied to a random sub-sample of the held-out set, and the top-ranked features by mean absolute SHAP value are extracted.
2. **SHAP sub-sample (fixed here).** The sub-sample is drawn from the held-out set with `n = min(2000, len(X_val))` and `random_state = 42` (LC-A06-PS §6.2). The size and seed are recorded in the training notebook and repeated in the validation report. This fixes the sub-sample so that `monotonicity_check.csv` (LC-A06-PS §4.3) is reproducible; a different sub-sample is a different run.
3. **Direction check.** The sign of the SHAP contribution for each top-ranked feature is compared against established credit-risk theory (e.g., higher income and lower debt-to-income should reduce predicted default risk). A sign reversal on a pre-specified feature set constitutes a conceptual-soundness failure under LC-A01-PDR §6 and is recorded as such. The feature names used are the modeled feature names (e.g., `emp_years`, not `emp_length`; see LC-A04-FDL §5.1).

## §6. Frozen parameters

All parameters are frozen before execution. Library versions are pinned; the string "default" is not an acceptable value in this table.

| Parameter | LR | XGBoost | Random Forest | LightGBM |
|---|---|---|---|---|
| n_estimators | — | 100 | 100 | 100 |
| max_depth | — | 4 | 6 | 4 |
| learning_rate | — | 0.1 | — | 0.1 |
| subsample | — | 0.8 | — | 0.8 |
| colsample_bytree | — | 0.8 | — | 0.8 |
| class_weight / scale_pos_weight | balanced | derived (see note) | balanced | balanced |
| C (regularization) | 1.0 | — | — | — |
| solver | lbfgs | — | — | — |
| random_state | 42 | 42 | 42 | 42 |
| n_jobs | — | — | -1 | 1 |
| library version | scikit-learn (pinned) | xgboost (pinned) | scikit-learn (pinned) | lightgbm (pinned) |

**Derived parameter (XGBoost scale_pos_weight).** Computed at runtime as (number of negatives / number of positives) in the training split, not hard-coded, so that it remains correct if the split changes. The value used is logged by the training notebook.

**SHAP sub-sample.** Size and seed are fixed in §5 (`n = min(2000, len(X_val))`; `random_state = 42`, LC-A06-PS §6.2). The size and seed are recorded in the training notebook and repeated in the validation report.

**Seed requirement.** `RANDOM_STATE = 42`, owned by **LC-A06-PS §6.2**. Changing the seed invalidates all reproducibility claims. A citation to any other section or document for the seed value is a defect in the citing document.

## §7. Training and evaluation pipeline

The pipeline is executed in this fixed order; a second analyst following these steps on the same inputs will reproduce the output.

1. **Load.** Read `loans_full_schema.csv` (hash recorded in LC-A03-DS §1); no substitution.
2. **Filter.** Apply the target definition in LC-A01-PDR §5: map the default and performing statuses to 1 and 0; exclude "anything else" rows from training and evaluation.
3. **Split.** Random stratified 80/20 train/held-out split on the target, `random_state = 42` (LC-A06-PS §6.2). The split is made after the filter step (step 2) and before any fitting.
4. **Fit.** Fit each candidate (§1) on the training split with the frozen parameters in §6. The fit is run twice per candidate for the §2 grade-sensitivity diagnostic: once on the full feature set and once with `grade`/`sub_grade` removed; both runs are recorded in `grade_sensitivity.csv`.
5. **Threshold.** Compute the Youden-optimal threshold on the training split; apply it unchanged to the held-out set. The operating threshold reported in the metrics is the one from the full-feature-set run; the no-grade run reports AUC only (its threshold is not used for the fairness or calibration metrics).
6. **Evaluate.** Compute the metrics in §3 on the held-out set; run the fairness and calibration methods in §8.
7. **Explain.** Run the SHAP method in §5 on the held-out sub-sample.

**Split exception (recorded).** Walk-forward splitting is the prescribed method for time-ordered data. It is not used here because the `issue_month` column is removed during leakage elimination (LC-A03-DS §5), leaving no usable date column; the extract's `issue_month` covers only a three-month window (Jan–Mar 2018), so it would not support a time split even if retained (LC-A03-DS §6 L3). The random stratified split above is used instead. Consequence: the model is not time-validated and population stability (PSI) cannot be computed. This is a known limitation, recorded in §9 as M1 and tracked as a planned open item in MAP-RP-001.

**Class imbalance handling.** `class_weight="balanced"` (LR, RF, LightGBM) and the derived `scale_pos_weight` (§6; XGBoost) are used. No synthetic oversampling (e.g., SMOTE) is applied; the natural data distribution is preserved.

## §8. Fairness and calibration method

**Fairness proxy.** Region (Census region), the lowest-cardinality geographic proxy available. The 4/5ths rule is applied to the selection rate at the pre-registered operating threshold (§3), computed on the held-out set.

- **Selection rate.** Proportion of loans predicted positive at the operating threshold.
- **DI formula.** DI = (selection rate of group g) / (selection rate of the reference group). Per the 4/5ths rule, DI < 0.80 is the fairness floor (LC-A01-PDR §6).
- **Reference group (fixed here, v2.2).** The reference group is the group with the **highest selection rate** among the eligible groups (the 4/5ths convention). This choice is pre-registered and is not selected per run. If two groups tie for the highest selection rate, the group with the larger eligible N is the reference; a residual tie is resolved by ascending group-label order. The reference group is reported in `fairness_validation.csv` (the `DI_ratio` denominator is the reference group's selection rate) so that the choice is visible and auditable.
- **Group-size sufficiency (FD-03).** A group is included in the comparison only if it has at least N = 30 default-class observations in the held-out set. Groups below that threshold are reported as "insufficient for DI" and do not enter the DI computation.
- **Cardinality cap (FD-05).** The attribute must have ≤ 50 total groups to be valid for the 4/5ths test. Region (4 Census regions) satisfies the cap.

**Calibration.** Hosmer–Lemeshow (10 percentile bins) plus a logistic regression of the observed outcome on the predicted probability, reported as slope and intercept. The slope is evaluated against the ideal of 1.0 and the intercept against 0.0. The acceptance band is the aggregate rule in LC-A01-PDR §6 (HL p > 0.05 for ≥ 3 of 4 model classes), implemented in LC-A07-DCR §3.2. Degenerate HL outcomes are handled per §4.

## §9. Known methodological limitations and planned open items

Each item is a risk stated in advance, not a finding. If the condition occurs, the corresponding open item will be opened in MAP-RP-001 and referenced in the validation report.

| ID | Limitation / planned open item | Impact | Tracking |
|---|---|---|---|
| M1 | Random stratified split instead of walk-forward (because `issue_month` is removed during leakage elimination; the three-month window would not support a time split even if retained). | The model will not be time-validated; PSI cannot be computed. This is a known limitation stated in advance. | Planned open item in MAP-RP-001. |
| M2 | Four-model comparison is not exhaustive. | The comparison is informative, not a claim of optimality. | Documented. |
| M3 | SHAP is computed on a sub-sample, not the full held-out set. | Feature importance is indicative, not exhaustive. | Method fixed in §5 and §6; documented. |
| M4 | HL calibration may be degenerate for some model classes (p = 0.0 or 1.0). | Calibration may be indeterminate for those classes; the "≥ 3 of 4" criterion accommodates this per §4. | Degeneracy check in §4; planned open item in MAP-RP-001 if it occurs. |
| M5 | Region is a proxy for protected attributes the dataset does not contain. | Fairness findings are indicative, not definitive; residual fair-lending risk remains (LC-A01-PDR §7). | Documented; residual risk accepted for internal sign-off. |
| M6 | DI is computed at a single operating threshold. | The sensitivity of DI to the operating point is untested. | Documented. |
| **M7 (v2.2)** | The grade-sensitivity diagnostic compares AUC only; it does not re-run the fairness or calibration metrics without `grade`/`sub_grade`. | The proxy's effect on discrimination is measured; its effect on disparate impact and calibration is not. | Documented; a planned open item if the `Delta_AUC` is material. |

## Appendix A — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- §1's selection rule is the lesson from the PDR repeated at the method level: state the rule, never the result.
- §6's pinned library versions and derived-parameter note are the reproducibility lesson: "default" is not a frozen value, and a magic number that is really a data function must be shown as a formula.
- §7's numbered pipeline is the test of the whole document: a second analyst should be able to execute steps 1–7 in order and land on the same output. Have students trace one metric (e.g., KS) through the pipeline, including its two tiers.
- §4's verdict-ownership chain is the governance lesson: the notebook that fits does not author the verdict. v2.2 extends it: the notebook that fits does not author the *diagnostics* either — it emits the numbers and the validation notebook interprets them.
- §9 teaches the difference between a limitation stated in advance and a finding discovered afterward. M7 is the v2.2 example: the grade-sensitivity diagnostic measures discrimination only, and the limitation says so rather than letting a reviewer assume the fairness metrics were also re-run.
- The dependency note is the out-of-package lesson: a specification that defers to a document nobody can read is not a specification. Inline it or own it.

## Appendix B — Revision log

| Version | Change |
|---|---|
| 1.0 | Initial draft. |
| 1.2 | Added four-candidate comparison, frozen-parameter table, split exception, fairness/calibration section, limitations table. |
| 2.0 | Removed the model-selection result and all execution language. Reconciled KS, precision, and metric status with LC-A01-PDR §6. Replaced "default" with frozen values and added library-version pins. Converted `scale_pos_weight` to a derived runtime parameter. Specified the Youden threshold set, the split order, the DI set and sufficiency definition, and the HL acceptance handling. Rewrote §9 from findings into pre-stated risks. Renamed §6 to "How is the model explained?" and separated notebook IDs into the governance method. Added the selection rule and the pipeline. Moved teaching notes to Appendix A. |
| 2.1 | **(a)** §3 KS row: both tiers (≥ 0.30 floor, ≥ 0.40 strong) pre-registered in PDR §6; removed the "no secondary threshold" sentence. **(b)** §5 and §6: SHAP sub-sample size and seed inlined (`n = min(2000, len(X_val))`, `random_state = 42`), removing the AS-001 dependency. **(c)** §6 and §7: seed cited to LC-A06-PS §6.2 (sole owner). **(d)** §8: DI formula, reference-group rule (highest selection rate, with tie-break), selection-rate definition, and FD-03/FD-05 conditions inlined. **(e)** §3 precision note: states precision is not scored by the DCR, consistent with the PDR. **(f)** Added the dependency note at the top. **(g)** §4 point 3: adds that the validation notebook owns the DCR §3.1–§3.6 point mapping and the training notebook emits no points. |
| 2.2 | **(a)** §2: added the **grade sensitivity diagnostic** — required artifact `grade_sensitivity.csv` (`Model`, `With_Grade_AUC`, `Without_Grade_AUC`, `Delta_AUC`; LC-A06-PS §4.2, NB02), matching LC-A04-FDL v2.3 §4; stated it is a diagnostic, not a selection criterion. **(b)** §3 precision row: reworded to state explicitly that precision is a non-criterion per LC-A01-PDR §6 and that accuracy is diagnostic only. **(c)** §3 class-imbalance note: added the LC-A03-DS §6 L4 snapshot-horizon cross-reference. **(d)** §4 point 3: extended the verdict-ownership rule to the §2 diagnostics — the training notebook emits the raw `leakage_comparison` and `grade_sensitivity` numbers, the validation notebook interprets them. **(e)** §5 point 3: added that SHAP direction uses the modeled feature names (e.g., `emp_years`, not `emp_length`; LC-A04-FDL §5.1). **(f)** §7 step 4: added the twice-per-candidate fit (full feature set and no-grade) for the grade-sensitivity diagnostic; step 5 clarified that the reported operating threshold is from the full-feature-set run, and the no-grade run reports AUC only. **(g)** §7 split exception: added the three-month `issue_month` window rationale. **(h)** §8 reference-group bullet: added that the reference group is reported in `fairness_validation.csv` so the choice is auditable. **(i)** §9: added **M7** — the grade-sensitivity diagnostic measures discrimination only, not fairness or calibration without grade. **(j)** Appendix A: added the diagnostics-ownership and M7 teaching notes. |
