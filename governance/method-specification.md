---
artifact_id:    LC-A06-PS
version:        1.1
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Pipeline Specification
derived_from:   LC-A02-AS v2.0 (pipeline content split out in the Path 2 conversion)
---

# LC-A06-PS — Pipeline Specification

> **What this document is.** This is the pre-registration specification of the pipeline: the five stages, their inputs and outputs, the artifact schemas, the acceptance criteria, the contract enforcement, and the reproduction requirements. It is the specification against which the notebooks are validated. It contains no measured results and no findings. The method — technique, rationale, alternatives, limitations — is owned by LC-A02-AS and is not restated here.

**Ownership rule.** This document owns what each notebook emits and how the contracts are enforced. The method choices, the pre-registered criteria, the data schema, the feature decisions, and the implementation parameters are owned by the cited documents and are cited, not restated. The seed is owned here (§6.2) because it is a pipeline parameter.

## §1. Purpose and scope

This specification defines what the Lending Club pipeline must produce: the artifacts, their schemas, their acceptance criteria, and the contract chain that produces them.

- **In scope.** Five notebooks (NB01–NB05), their outputs, the contracts between them, and the acceptance criteria.
- **Out of scope.** The method choices (LC-A05-MD), the MAP documents (separate deliverables), production deployment (does not exist), and the German Credit cross-validation's own specification (in NB05's own spec).

## §2. Stage specification

The pipeline has five stages, each implemented by one notebook. For each stage: the questions it answers, the inputs, the outputs, and the key contract for the next stage.

| Stage | Notebook | Questions answered (LC-A05-MD §1) | Inputs | Outputs | Key contract for next stage |
|---|---|---|---|---|---|
| 1 | NB01 | Data quality, leakage, feature availability | `loans_full_schema.csv` | `data_quality_summary.json`, `feature_inventory.csv`, `leakage_findings.csv`, `findings_register.csv`, `temporal_audit.csv` | `feature_inventory.csv` (NB02's input) |
| 2 | NB02 | A3 (candidate comparison), A7 (leakage-free performance) | NB01 artifacts, raw data | 4 model pickles, `predictions.pkl`, `test_data.pkl`, `performance_summary_v2.json` (no verdict), `findings_register_v2.csv`, `performance_metrics.csv`, `cv_results.csv`, `calibration_metrics.csv` | `predictions.pkl`, `test_data.pkl`, `performance_summary_v2.json` (NB03's input) |
| 3 | NB03 | A4 (operating point), A5 (fairness), A6 (stability) | NB02 artifacts | `performance_summary_v2.json` (with verdict), `validation_findings_register.csv`, `fairness_validation.csv`, `ks_metrics.csv`, `monotonicity_check.csv`, `leakage_comparison_validation.csv` | `performance_summary_v2.json` with verdict (NB04's and NB05's input) |
| 4 | NB04 | Compliance mapping (OSFI, SR 11-7, ECOA, IFRS 9) | NB03 artifacts | `compliance_scorecard_v2.json`, `regulatory_mapping_v2.csv`, `compliance_report_v2.txt` | Terminal |
| 5 | NB05 | Does the mitigation technique generalize to German Credit? | NB03 artifacts, German Credit data | `german_credit_cross_validation.json`, `german_credit_cross_validation.csv` | Terminal |

**Ordering.** NB01 → NB02 → NB03 → NB04. NB05 is parallel to NB04: it does not depend on NB04's output and does not depend on NB03's verdict; it reads NB03's artifacts and tests a different question.

**Verdict ownership.** The verdict in `performance_summary_v2.json` is authored by NB03 by applying the pre-registered criteria in LC-A01-PDR §6 to the independently recomputed metrics (LC-A05-MD §4). NB02 writes the summary without a verdict; NB03 adds it.

**Point-mapping ownership (v1.1).** NB03 owns the application of the LC-A07-DCR §3.1–§3.6 point-mapping logic: it computes the AUC/KS/calibration/fairness/leakage component points from the independently recomputed metrics, sums them into `risk_score`, and maps to `risk_rating`. NB02 must not emit any point values, component scores, `risk_score`, or `risk_rating` fields; any such field in an NB02 artifact is a contract violation (enforced by the NB02 acceptance criterion in §3 and the expanded `does_not_contain` list in §4.2). Verdict authorship and point-mapping authorship are the same rule applied at two levels: the notebook that fits does not judge, and the notebook that fits does not score.

**Contract pattern.** Every stage writes a machine-readable contract that the next stage reads. A missing or malformed contract raises `FileNotFoundError` or a validation error at the next stage's start, so the pipeline fails loudly at the first broken contract rather than silently continuing with stale data.

## §3. Acceptance criteria

The criteria each stage's outputs must satisfy. The measured results against each criterion are in LC-DCR-001 §4; this section states the criteria only.

### NB01

1. **Leakage count.** The `leakage_count` field in `data_quality_summary.json` must equal the number of rows in `leakage_findings.csv`. The rows themselves are validated by the set-equality criterion below; this field must equal that row count.
2. **Feature inventory completeness.** Every raw column in LC-A03-DS Appendix A must have a row in `feature_inventory.csv`.
3. **Leakage findings coverage (set equality).** The set of `feature` values in `leakage_findings.csv` must equal `set(LC-A03-DS §5 leakage features) ∪ set(LC-A04-FDL §2.2 Rule 1 feature-level leakage features)`. Equality is bidirectional: a missing feature fails the criterion, and a feature present in `leakage_findings.csv` but not in either source list fails it too. (FDL §5.2 currently records no feature-level leakage, so in practice the set is LC-A03-DS §5's list; the criterion is written for both so that a future FDL change does not silently weaken the check.)
4. **Findings register.** One row per finding raised in NB01's scan, with all required columns populated.
5. **Temporal audit.** Every raw feature must be classified in `temporal_audit.csv`.

### NB02

1. **All four models trained.** All four pickles (`logistic_regression.pkl`, `xgboost.pkl`, `random_forest.pkl`, `lightgbm.pkl`) must exist and be loadable.
2. **No verdict in summary.** `performance_summary_v2.json` must not contain any of the `does_not_contain` fields (see §4.2), and `authored_by` must be `null`.
3. **No point or score fields (v1.1).** None of NB02's output artifacts may contain fields matching any of: `risk_score`, `risk_rating`, `risk_score_components`, `*_points`, `recommendation`, `validation_verdict`, `fairness_status`. A present field of any of these names is a contract violation, not a result. This criterion enforces the §2 point-mapping-ownership rule at the artifact level.
4. **Predictions completeness.** `predictions.pkl` must contain a key for each model name, with a 1D `np.ndarray` of length `len(X_val)`.
5. **Test data provenance.** `test_data.pkl` must contain `X_val`, `y_val`, `features`, `split_type`, `split_disclosure`, `run_id`, `notebook_version`.
6. **Calibration computed.** `calibration_metrics.csv` must contain `HL_p_value` for each model.

### NB03

1. **Verdict authorship.** `performance_summary_v2.json` must contain `authored_by: "NB03"`.
2. **Component sum.** `sum(risk_score_components.values())` must equal `risk_score`.
3. **Component provenance (v1.1).** Every key in `risk_score_components` must correspond to a component in LC-A07-DCR §3.6 (Performance, Stability, Calibration, Fairness, Leakage), and the value must equal the LC-A07-DCR §3.1–§3.5 mapping applied to the recomputed metric — not a value read from an NB02 artifact. A key not in §3.6, or a value that cannot be reproduced from the DCR mapping and the recomputed metric, fails the criterion.
4. **Fairness cardinality.** The fairness test must be at FD-05-compliant cardinality (≤ 50 groups).
5. **Fairness group sufficiency.** Groups with N < 30 must be excluded from the DI calculation (FD-03).
6. **KS computed from ROC.** `ks_metrics.csv` must contain `KS_Statistic` computed from the ROC curve.
7. **SHAP monotonicity.** Every top-10 feature must have a row in `monotonicity_check.csv`.
8. **Leakage comparison labels.** `leakage_comparison_validation.csv` must use neutral labels (not `INVALID`/`VALID`).

### NB04

1. **Verdict inheritance.** `compliance_scorecard_v2.json` must contain `verdict_inherited_from: "NB03"`.
2. **Verdict match.** The `validation_verdict` in the scorecard must match NB03's `performance_summary_v2.json`.
3. **Regulatory status format.** `regulatory_mapping_v2.csv` must use exact-match status values (`COMPLIANT`, `PARTIALLY COMPLIANT`, `NON-COMPLIANT`).
4. **No verdict claims in percentages.** The compliance report must not use `[OK]` or `[!]` tokens on percentages.

### NB05

1. **LC post-mitigation is out of scope.** `german_credit_cross_validation.json` must contain `lending_club.post_mitigation_DI: null`. A non-null value is a contract violation, not a result.
2. **LC post-mitigation CSV is NaN.** `german_credit_cross_validation.csv` must contain LC `post_mitigation_DI` as `NaN`, not a fabricated value.
3. **Coverage ledger.** Every candidate proxy must be either tested or recorded as untested in the coverage ledger.
4. **Classification rule.** The direction classification (`SMALL_DIRECTIONAL`, `LARGE_DIRECTIONAL`, etc.) must be derived from the delta-DI rule, not from a hardcoded value.

## §4. Artifact schemas

Each artifact's schema — the columns or fields it must contain, their types, and their required populated state.

### §4.1 NB01 outputs

- **`data_quality_summary.json`** (JSON): `run_id`, `notebook_version`, `records`, `features`, `default_rate`, `leakage_count`, `data_quality_score`, `data_quality_rating`. All fields populated; `leakage_count` equals the number of rows in `leakage_findings.csv`.
- **`feature_inventory.csv`** (CSV): `Feature`, `Data_Type`, `Missing_Pct`, `IV`, `Inclusion_Decision`, `Exclusion_Reason`, `Leakage_Flag`. One row per raw column. The `IV` column is the true-IV score (LC-A04-FDL §2.2); the band applied is the FDL rule.
- **`leakage_findings.csv`** (CSV): `feature`, `test`, `value`, `severity`. Set-equal to the leakage features in LC-A03-DS §5 ∪ LC-A04-FDL §2.2 Rule 1 (§3 NB01 criterion 3).
- **`findings_register.csv`** (CSV): `id`, `severity`, `finding`, `description`, `evidence_reference`, `evidence_hash`, `remediation`, `owner`, `timeline`, `status`. One row per finding raised in NB01's scan.
- **`temporal_audit.csv`** (CSV): `Feature`, `Category`, `Available_at_Origination`, `Leakage_Flag`. Every raw feature classified.

### §4.2 NB02 outputs

- **Model pickles** (`logistic_regression.pkl`, `xgboost.pkl`, `random_forest.pkl`, `lightgbm.pkl`): Trained model objects. All four trained and loadable.
- **`test_data.pkl`** (pickle): `X_val`, `y_val`, `features`, `split_type`, `split_disclosure`, `run_id`, `notebook_version`. The held-out set matches the split disclosure; `features` is a list of column names.
- **`predictions.pkl`** (pickle): `{model_name: np.ndarray}`. One key per model; each array is 1D of length `len(X_val)`.
- **`performance_metrics.csv`** (CSV): `Model`, `AUC-ROC`, `PR-AUC`, `Brier`, `Log_Loss`, `Accuracy`, `Precision`, `Recall`, `F1`, `Optimal_Threshold`. One row per model. Precision and recall are at the pre-registered operating threshold.
- **`cv_results.csv`** (CSV): `Model`, `CV_AUC_Mean`, `CV_AUC_Std`. 5-fold CV results.
- **`calibration_metrics.csv`** (CSV): `Model`, `HL_Statistic`, `HL_p_value`, `Calibration_Slope`, `Calibration_Intercept`, `Classification`, `Diagnostic`. Diagnostic flags suspicious values (0.0 or 1.0).
- **`performance_summary_v2.json`** (JSON): `run_id`, `notebook_version`, `authored_by` (null), `realistic_auc`, `developer_claimed_auc`, `leakage_delta`, `leakage_features_removed`, `best_model`, `all_models`, `calibration`, `split`, `does_not_contain`, `ownership_note`. The `does_not_contain` list is: `risk_score`, `risk_rating`, `risk_score_components`, `*_points`, `recommendation`, `validation_verdict`, `fairness_status`. All `does_not_contain` fields absent; `authored_by` is `null`.
- **`findings_register_v2.csv`** (CSV): Same schema as NB01.

### §4.3 NB03 outputs

- **`performance_summary_v2.json`** (JSON): `run_id`, `notebook_version`, `authored_by: "NB03"`, `risk_score`, `risk_rating`, `recommendation`, `risk_score_components`, `verdict_owner`, `verdict_inherited_by`. `sum(risk_score_components.values()) == risk_score`; `authored_by == "NB03"`; every `risk_score_components` key is a component in LC-A07-DCR §3.6.
- **`validation_findings_register.csv`** (CSV): `id`, `severity`, `finding`, `description`, `evidence_reference`, `remediation`, `owner`, `status`.
- **`fairness_validation.csv`** (CSV): `Region`, `N`, `Approval_Rate`, `Default_Rate`, `TPR`, `DI_ratio`, `DI_category`. DI computed per LC-A05-MD §8; cardinality ≤ 50; groups with N ≥ 30.
- **`ks_metrics.csv`** (CSV): `Model`, `KS_Statistic`, `KS_Threshold`, `Interpretation`. KS computed from the ROC curve; `KS_Threshold` carries both pre-registered tiers (LC-A01-PDR §6).
- **`monotonicity_check.csv`** (CSV): `Feature`, `Correlation_with_SHAP`, `Expected_Direction`, `Actual_Direction`, `Status`. Every top-10 SHAP feature checked.
- **`leakage_comparison_validation.csv`** (CSV): `Version`, `AUC_ROC`, `Basis`, `Status`. Neutral labels.

### §4.4 NB04 outputs

- **`compliance_scorecard_v2.json`** (JSON): `authored_by: "NB04"`, `verdict_inherited_from: "NB03"`, `validation_verdict`, `governance_local`, `compliance`. Verdict matches NB03's; inheritance field present.
- **`regulatory_mapping_v2.csv`** (CSV): `Framework`, `Requirement_ID`, `Requirement`, `Status`, `Evidence`, `Gap`, `Mitigation`. Status is exact-match `COMPLIANT` / `PARTIALLY COMPLIANT` / `NON-COMPLIANT`.
- **`compliance_report_v2.txt`** (text): 7 sections. No `[OK]` or `[!]` tokens on compliance percentages.

### §4.5 NB05 outputs

- **`german_credit_cross_validation.json`** (JSON): `run_id`, `notebook_version`, `lending_club`, `german_credit`, `coverage`, `claim_tested`, `direction_narrative`, `limitations`. `lending_club.post_mitigation_DI` is `null`.
- **`german_credit_cross_validation.csv`** (CSV): `dataset`, `protected_attribute`, `baseline_DI`, `mitigation`, `post_mitigation_DI`, `delta_DI`. LC `post_mitigation_DI` is `NaN`.

## §5. Contract enforcement

The contract chain is the specification's enforcement mechanism. Every stage asserts its upstream contracts at start; a missing or malformed contract raises an error before any analysis runs:

- **NB01** → `data_quality_summary.json` + `feature_inventory.csv` + `findings_register.csv` → **NB02**
- **NB02** → `predictions.pkl` + `test_data.pkl` + `performance_summary_v2.json` (no verdict, no point fields) → **NB03**
- **NB03** → `performance_summary_v2.json` (with verdict) + `fairness_validation.csv` + `validation_findings_register.csv` → **NB04, NB05**
- **NB04** → `compliance_scorecard_v2.json` → Terminal
- **NB05** → `german_credit_cross_validation.json` → Terminal

A missing contract raises `FileNotFoundError`; a malformed contract raises a validation error; a verdict-ownership violation raises an `AssertionError`; and (v1.1) a point-field or score-field present in an NB02 artifact raises an `AssertionError` at NB02's exit and is re-asserted at NB03's start. The specification is enforced at runtime, not in prose.

## §6. Reproduction and versioning

### §6.1 Requirements

- **Random seed.** `RANDOM_STATE = 42` (§6.2). Changing the seed invalidates all reproducibility claims.
- **Content hash.** Each notebook logs a SHA-256-16 content hash of its final artifact, so a re-run can be compared to the prior run.
- **Manifest.** Each notebook writes a per-notebook manifest listing every artifact it produced, with hashes.
- **Audit log.** Each notebook writes a per-run audit log, timestamped and versioned.
- **`run_id`.** Every artifact carries a `run_id` (timestamp-based).
- **`notebook_version`.** Every artifact carries a `notebook_version` (semantic version, e.g., 2.1); the version is taken from the notebook header, not fixed in this specification.

### §6.2 Seed

`RANDOM_STATE = 42`. **This section is the sole owner of the seed value.** Dependent documents (LC-A01-PDR §8, LC-A03-DS §4, LC-A05-MD §6 and §7) cite LC-A06-PS §6.2. A citation to any other section or document for the seed value is a defect in the citing document. Changing the seed is a version bump of this section and invalidates all reproducibility claims.

### §6.3 On the reproducibility requirement

Any re-run with the same seed, same data, and same notebook versions produces the same content hash. A different content hash means the input data, the cleaning, or the code changed. The content hash is the reproduction's fingerprint — a reviewer comparing two runs can compare hashes to know whether the analysis is the same.

## Appendix A — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- §2's stage table is the best single table in the series. It makes the pipeline checkable and is the model for how to specify dependent stages.
- §2's contract pattern is the runtime-pre-registration lesson. The PDR pre-registers what will be judged; the Pipeline Spec pre-registers what will be emitted; the contract makes the second checkable.
- §3's circular-criterion fix (NB01 leakage count checked against the owning documents, not against the same scan) is the general lesson: a criterion that checks a field against the computation that produced the field is not a criterion. v1.1 sharpens it: the fix is not "check the count against the scan" but "check the *set* against the owning documents." A count can be right while the set is wrong.
- The v1.1 point-mapping-ownership rule is the governance lesson applied one level down: the verdict rule ("the notebook that fits does not judge") and the point rule ("the notebook that fits does not score") are the same rule. If NB02 can emit points, NB03's verdict is not independent.
- §6's content hash is the reproducibility lesson. "Two runs with the same hash are the same analysis" is a sentence students can test.
- §6.2's seed ownership is the one-owner-per-fact lesson in its smallest form: a single number, in one place, cited everywhere. v1.1 makes the ownership claim explicit ("sole owner") so that a second owner cannot appear without a visible contradiction.
- Path 2's split cost is worth teaching: the Pipeline Spec now cites the Method Spec for the method, and the Method Spec cites the Pipeline Spec for the artifacts. The split is a trade-off, not a free improvement.

## Appendix B — Revision log

| Version | Change |
|---|---|
| 1.0 | Created in the Path 2 conversion. Receives the pipeline content from LC-A02-AS v2.0: stages, acceptance criteria, artifact schemas, contract enforcement, reproduction. Adds §6.2 as the seed owner. No TODO or `[PROPOSED]` markers. |
| 1.1 | **(a)** §2: added the "Point-mapping ownership (v1.1)" paragraph — NB03 owns the LC-A07-DCR §3.1–§3.6 point mapping; NB02 emits no point or score fields; states the verdict rule and the point rule are the same rule at two levels. **(b)** §3 NB01: replaced "Leakage findings coverage (at least one row per leakage feature)" with "Leakage findings coverage (set equality)" — bidirectional set equality against LC-A03-DS §5 ∪ LC-A04-FDL §2.2 Rule 1; reworded NB01 criterion 1 (Leakage count) to defer to the set-equality criterion so the two cannot diverge. **(c)** §3 NB02: added criterion 3 "No point or score fields" (field-name prohibition, enforcing the §2 rule at the artifact level); existing criteria renumbered. **(d)** §3 NB03: added criterion 3 "Component provenance" — every `risk_score_components` key maps to a LC-A07-DCR §3.6 component and every value is the DCR §3.1–§3.5 mapping of the recomputed metric, not a value read from NB02; existing criteria renumbered. **(e)** §4.2: expanded `does_not_contain` to include `risk_score_components` and `*_points` (previously only `risk_score`, `risk_rating`, `recommendation`, `validation_verdict`, `fairness_status`). **(f)** §4.3: `performance_summary_v2.json` note now requires every `risk_score_components` key to be a DCR §3.6 component. **(g)** §5: contract-enforcement paragraph now names the point-field/score-field guard (asserted at NB02 exit and re-asserted at NB03 start) and the no-point-fields note on the NB02 → NB03 contract line. **(h)** §6.2: changed "This section is the owner of the seed value" to "**This section is the sole owner of the seed value**"; added "A citation to any other section or document for the seed value is a defect in the citing document"; listed the dependent citations (PDR §8, DS §4, MD §6–§7). **(i)** Appendix A: added the set-equality and point-mapping-ownership teaching notes. |
