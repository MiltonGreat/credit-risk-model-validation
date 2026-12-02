---
artifact_id:    LC-A07-DCR
version:        3.2
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Decision Criteria Register (LC-DCR-001)
---

# LC-A07-DCR — Decision Criteria Register (LC-DCR-001)

> **What this document is.** This is the pre-registration statement of the criteria by which the analysis will be judged: the thresholds, the bands, the consequence mapping, and the authority to change them. It is stated before the analysis is executed, so that a reviewer can check whether the criteria were applied. It contains no measured results and no verdict. The results against these criteria and the validation verdict are recorded in MAP-VR-LC-001 (validation report), which this register does not duplicate. A register that contains its own results cannot demonstrate that the criteria were pre-registered.

## §1. Purpose and scope

This register records every decision criterion used in the Lending Club pipeline: the thresholds for AUC, KS, DI, HL, PSI, SHAP direction, and the weights in the risk score. For each criterion it records the threshold, the source (the document that owns the criterion), the consequence band, and who has authority to change it.

- **Distinction from the Problem Definition Record (PDR).** The PDR fixes the pre-registered success criteria (LC-A01-PDR §6) and the boundary. This register implements those criteria as a technical catalogue of thresholds, bands, and scoring points. Where this register and the PDR state a threshold, the PDR owns the criterion and this register owns the consequence mapping; the two must state the same threshold.
- **Distinction from the Methodology (MD).** The MD specifies how the metrics are computed (LC-A05-MD §3–§8). This register specifies what the computed values are judged against. The MD does not set thresholds; this register does not set method. The DI reference group, however, is a method choice owned by the MD (§8); this register cites it and does not restate it.
- **Distinction from the Validation Report.** The Validation Report (MAP-VR-LC-001) reports what the validation found and records the verdict. This register defines what "found" means against the pre-registered criteria. This register contains no results and no verdict.

## §2. Core decision framework

### §2.1 Acceptable performance

Acceptable performance requires meeting the pre-registered minimum floors from LC-A01-PDR §6:

- **Discrimination.** AUC-ROC ≥ 0.65. The finer AUC bands in §3.1 are this register's consequence mapping; the ≥ 0.65 floor is the PDR criterion.
- **Ranking sharpness.** KS ≥ 0.30 (floor) and ≥ 0.40 (strong), both pre-registered in **LC-A01-PDR §6**. The bands in §3.1 implement both tiers; both numbers are the PDR's.
- **Precision at the operating threshold is a diagnostic, not a criterion.** It is reported for every model and recorded in the validation report, but it does not score and does not fail the validation (see §2.4 and §3.1). The PDR's §6 explicitly does not pre-register precision (LC-A01-PDR §6, the "deliberately not pre-registered" paragraph); this register follows. The operating-threshold rule is the PDR's: Youden-optimal on the training split only, applied unchanged to the held-out set; this register states the rule for the metrics it does score.
- **Class balance.** The target is severely imbalanced (the measured rate is a data property recorded in LC-A03-DS §3 and the validation report, not here; see LC-A03-DS §6 L4 for the snapshot-horizon context). Evaluation uses PR-AUC and precision/recall, not accuracy (LC-A05-MD §3).

### §2.2 Material drift

- **Population stability index (PSI).** PSI < 0.15 stable; 0.15–0.25 moderate; > 0.25 major (2 points). PSI is not assessable in this engagement because no usable date column remains after leakage removal (LC-A03-DS §4, §6 L3). The criterion is therefore recorded as not applicable, 0 points, no penalty — a criterion that cannot be computed must not inflate the score. The status of PSI in any given run is a result and is recorded in the validation report.
- **Calibration (aggregate).** The PDR criterion is aggregate: HL p > 0.05 for at least 3 of 4 model classes (LC-A01-PDR §6). This register implements the aggregate as follows:
  - 0 points if ≥ 3 of 4 models have HL p > 0.05 (the aggregate passes).
  - 2 points if ≥ 2 of 4 models have HL p ≤ 0.05 (the aggregate fails).
  - A single model's HL failure (1 of 4) does not score 2 points; it is recorded as a diagnostic in the validation report and does not fail the aggregate criterion. The per-model p-values are diagnostics; the scored criterion is the aggregate.

### §2.3 Unacceptable disparity

Fairness is evaluated on region (the lowest-cardinality geographic proxy, 4 Census regions), satisfying the ≤ 50-group cardinality cap (FD-05) and the N ≥ 30 group-size minimum (FD-03). The criterion and the bands:

- **The criterion (LC-A01-PDR §6).** DI ≥ 0.80 is the pre-registered floor. A DI below 0.80 fails the criterion and blocks deployment pending remediation. The floor is owned by the PDR.
- **The severity bands (this register).** Within a failure, the severity is classified as:
  - **0.60 ≤ DI < 0.80 — MODERATE.** Elevated disparate impact; 1 risk-score point; remediation required; **deployment blocked pending remediation**.
  - **DI < 0.60 — SEVERE.** Unacceptable disparity; 3 risk-score points; CRITICAL finding; **deployment blocked pending remediation**.

**Consequence language, stated once and unambiguously (v3.2).** Every DI < 0.80 blocks deployment pending remediation (the PDR's floor consequence). The DCR's bands distinguish the severity and point contribution of the failure; **they do not create a separate permission to deploy at MODERATE**. A model at DI = 0.75 is blocked, with a MODERATE severity and 1 point; a model at DI = 0.55 is blocked, with a SEVERE severity and 3 points. If the compliance function prefers a graded posture in which MODERATE deploys with enhanced monitoring and only SEVERE blocks, that is a PDR change — the PDR's §6 "what fail will mean" is the owner of the blocking rule — and this register would follow. The current resolution is the strict reading of the PDR's language.

### §2.4 Triggers for further investigation

Further technical investigation and diagnostic review are triggered by:

- AUC in the 0.60–0.65 investigate band (1 risk-score point).
- HL p exactly 0.0 or 1.0 — flagged as a numerical artifact requiring implementation verification (a diagnostic, not a criterion failure).
- ≥ 1 counterintuitive SHAP direction among the top-10 features — HIGH finding. SHAP direction is a finding trigger with no point contribution to the risk score (see §3.5).
- Precision at the operating threshold below the PDR-derived reference value — **diagnostic only**; the finding is recorded in the validation report and does not score (v3.2; see §3.1).

### §2.5 Failed validation

A validation fails when the composite risk score or a critical automated guard breaches the limits below. The bands:

| Risk score | Rating | Decision |
|---|---|---|
| 0–2 | LOW | APPROVE |
| 3–4 | MODERATE | APPROVE WITH CONDITIONS |
| 5–7 | HIGH | REJECT (hard prohibition on production use) |
| 8–10 | CRITICAL | REJECT |

**Rule.** Any run resulting in a HIGH or CRITICAL rating is a REJECT. The rating in a given run, and the verdict, are recorded in the validation report, not here.

### §2.6 Escalation

The following triggers mandate escalation to the Model Risk Committee (MRC):

- **CRITICAL or HIGH findings.** Any automated guard failure (LC-G1 through LC-G6), such as leakage present (LC-G1), severe disparate impact (LC-G2, DI < 0.60), or weak ranking sharpness (LC-G4, KS < 0.30).
- **Remediation delays.** Remediation tasks at 50% of the timeline.
- **Post-validation discovery.** Any newly discovered CRITICAL finding after validation, requiring re-validation before any consideration of deployment.

## §3. Criterion catalogue

The bands and their consequence mapping. The source column names the document that owns the criterion; where the source is LC-A01-PDR §6, this register implements the criterion and does not restate the threshold definition.

### §3.1 Performance criteria

| Criterion | Band / threshold | Risk-score points / action | Source |
|---|---|---|---|
| AUC-ROC | ≥ 0.65 | 0 points (acceptable) | LC-A01-PDR §6 (floor); this register (bands) |
| AUC-ROC | 0.60–0.65 | 1 point (investigate) | this register |
| AUC-ROC | 0.55–0.60 | 2 points | this register |
| AUC-ROC | < 0.55 | 3 points (unacceptable floor) | this register |
| KS | ≥ 0.40 | 0 points (strong separation) | **LC-A01-PDR §6 (strong tier)** |
| KS | 0.30–0.40 | 1 point (moderate separation) | **LC-A01-PDR §6 (floor tier)** |
| KS | < 0.30 | HIGH finding | LC-A01-PDR §6 (floor failure) |
| Precision | Diagnostic only; reported at the pre-registered operating threshold | **Not scored; finding recorded in the validation report if below the reference value** | **LC-A01-PDR §6 (non-criterion)** |

**Performance component computation.** Performance = AUC points + KS points, capped at 3. Precision is a **diagnostic only** (v3.2) and does not add points; a precision shortfall is recorded in the validation report and does not drive the risk score through this component.

### §3.2 Calibration criteria

| Criterion | Band / threshold | Action / points | Source |
|---|---|---|---|
| HL p, aggregate | > 0.05 for ≥ 3 of 4 models | 0 points (GOOD) | LC-A01-PDR §6 |
| HL p, aggregate | ≤ 0.05 for ≥ 2 of 4 models | 2 points (POOR finding) | LC-A01-PDR §6 (aggregate rule) |
| HL p, per model | exactly 0.0 or 1.0 | SUSPICIOUS — flag as artifact (diagnostic, not a criterion failure) | this register |
| Slope / intercept | slope ≈ 1.0, intercept ≈ 0.0 | diagnostic context (unscored) | this register |

**Calibration component computation.** Calibration = 2 points if the aggregate rule fails (≥ 2 of 4 models with HL p ≤ 0.05), else 0. A single model's HL failure is a diagnostic and does not by itself score 2 points.

### §3.3 Fairness criteria (FD-01, FD-03, FD-05)

| Rule / metric | Threshold / condition | Category / action | Source |
|---|---|---|---|
| DI, criterion | < 0.80 | Fails the PDR floor; **deployment blocked pending remediation** | LC-A01-PDR §6 |
| DI, severity — MODERATE | 0.60 ≤ DI < 0.80 | 1 point; **deployment blocked pending remediation**; remediation required | this register |
| DI, severity — SEVERE | DI < 0.60 | 3 points; CRITICAL finding; **deployment blocked pending remediation** | this register |
| Group size (FD-03) | N ≥ 30 per group | Groups with N < 30 excluded from DI calculation | LC-A05-MD §8 |
| Cardinality (FD-05) | ≤ 50 total groups | Attributes above 50 groups invalid for the 4/5ths test | LC-A05-MD §8 |
| Reference group | Highest selection rate (with tie-break) | Pre-registered; not selected per run | **LC-A05-MD §8** |

**Note on the block consequence.** The "deployment blocked pending remediation" consequence attaches to the criterion failure (DI < 0.80), not to a severity band. MODERATE and SEVERE distinguish the severity of the failure and its point contribution; **neither band creates a permission to deploy**. A model at DI = 0.75 (MODERATE) and a model at DI = 0.55 (SEVERE) are both blocked; the bands differ only in the finding severity and the point contribution.

### §3.4 Stability criteria

| Criterion | Band / threshold | Action / points | Source |
|---|---|---|---|
| PSI | < 0.15 | 0 points (STABLE) | this register |
| PSI | 0.15–0.25 | 1 point (MODERATE) | this register |
| PSI | > 0.25 | 2 points (MAJOR) | this register |
| PSI | not assessable (no date column) | 0 points, no penalty — criterion not applicable | LC-A03-DS §4, §6 L3 |

The PSI status in any given run is a result and is recorded in the validation report.

### §3.5 Explainability criteria

| Criterion | Threshold / condition | Action | Source |
|---|---|---|---|
| SHAP direction | All top-10 features consistent | No finding | this register |
| SHAP direction | ≥ 1 feature opposing credit-risk theory | HIGH finding; no risk-score points | this register |
| Leakage in top-20 | Any leakage feature present | CRITICAL finding (a leakage failure is a guard failure under §4, LC-G1) | this register |

SHAP direction is a finding trigger, not a point-scoring criterion. A run with a counterintuitive direction raises the finding and is recorded in the validation report; it does not change the risk score through this component.

### §3.6 Risk-score components

| Component | Max points | Computation rule |
|---|---|---|
| Performance | 3 | AUC points + KS points, capped at 3 (§3.1) |
| Stability | 2 | PSI points (0 if not assessable) (§3.4) |
| Calibration | 2 | 2 if the aggregate HL rule fails, else 0 (§3.2) |
| Fairness | 3 | DI band points (§3.3) |
| Leakage | 3 | 3 if any leakage guard fires (LC-G1), else 0 (§4) |
| Total | 10 | Sum of the above |

The risk score in any given run is a result and is recorded in the validation report. **Precision is not a component** (v3.2): it is a diagnostic reported in the validation report and does not enter any component's point computation.

## §4. Automated threshold guards (LC-G1 to LC-G6)

Guards are pre-registered trigger conditions. A guard fires when its condition is met; the finding it generates is recorded in the validation report's findings register. This table records the guard and the finding type, not the finding IDs (which are results).

| Guard ID | Triggers when | Finding type | Source |
|---|---|---|---|
| LC-G1 | Leakage features present in the feature matrix | CRITICAL — leakage | LC-A03-DS §5; LC-A04-FDL §2.2 |
| LC-G2 | DI < 0.60 | CRITICAL — disparate impact | §3.3 |
| LC-G3 | HL aggregate fails: ≥ 2 of 4 models with HL p ≤ 0.05 | HIGH — poor calibration | §3.2 |
| LC-G4 | KS < 0.30 | HIGH — weak ranking sharpness | §3.1 |
| LC-G5 | ≥ 1 counterintuitive SHAP direction | HIGH — explainability anomaly | §3.5 |
| LC-G6 | Scope guard: split method is non-temporal (random) | Records the split limitation once; no repeated penalty | LC-A03-DS §4; §3.4 |

**LC-G6 note.** Because the split is random in every run of this engagement, LC-G6 would fire in every run if it were treated as a run-time guard, which would make the risk score non-comparable across runs and would permanently inflate it. It is therefore pre-registered as a scope guard: it records the split limitation (L3/M1) once, contributes no points, and is not re-raised per run. The limitation itself is owned by LC-A03-DS §6 (L3) and LC-A05-MD §9 (M1).

## §5. Change control, versioning, and authority

- **Version.** 3.2. Applied the cross-document resolutions: **precision is a diagnostic only, not a scored criterion** (the PDR's position; the PDR is the owner, and this register does not pre-register precision — the §3.1 source now reads "LC-A01-PDR §6 (non-criterion)"); **KS tiers are sourced to LC-A01-PDR §6 for both the ≥ 0.30 floor and the ≥ 0.40 strong tier**; **the fairness consequence is the three-band strict reading with "deployment blocked pending remediation" on the criterion, MODERATE, and SEVERE rows, plus the note that the block attaches to the criterion failure and not to a band**; and **the fairness reference group is cited to LC-A05-MD §8** (the MD now owns the reference-group choice). No threshold was changed except where it conflicted with the PDR, in which case the PDR's threshold governs.
- **Authority chain.** Developer (proposes) → Validator (reviews) → Model Risk Committee (approves with rationale). The MRC Chair may act as the MRC's delegate; the decision authority is the MRC, per LC-A01-PDR §2 (D1).
- **Sole approver.** The Model Risk Committee is the sole authority for threshold modifications; the Chair may approve on its behalf. An unauthorized threshold change is a major audit finding in subsequent validation cycles.
