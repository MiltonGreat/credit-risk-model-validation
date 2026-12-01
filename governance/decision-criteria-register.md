---
artifact_id: LC-A07-DCR
version: 3.1
status: pre-registration
project: Lending Club Consumer Credit Risk Model Validation
document_title: Decision Criteria Register (LC-DCR-001)
---

# LC-A07-DCR — Decision Criteria Register (LC-DCR-001)

[Header block unchanged from v3.0]

## §1. Purpose and scope

[unchanged from v3.0]

## §2. Core decision framework

### §2.1 Acceptable performance

Acceptable performance requires meeting the pre-registered minimum floors from LC-A01-PDR §6:

- **Discrimination.** AUC-ROC ≥ 0.65. The finer AUC bands in §3.1 are this register's consequence mapping; the ≥ 0.65 floor is the PDR criterion.
- **Ranking sharpness.** KS ≥ 0.30 (floor) and ≥ 0.40 (strong), per LC-A01-PDR §6. The bands in §3.1 implement both tiers.
- **Precision at the operating threshold.** **Precision ≥ 0.08** at the operating threshold (LC-A01-PDR §6, where the derivation is stated). The threshold rule is also the PDR's: Youden-optimal on the training split only, applied unchanged to the held-out set. This register implements the precision consequence in §3.1; it cites the PDR for the floor because the PDR owns the number.
- **Class balance.** The target is severely imbalanced (the measured rate is a data property recorded in LC-A03-DS §3 and the validation report, not here). Evaluation uses PR-AUC and precision/recall, not accuracy (LC-A05-MD §3).

### §2.2 Material drift

- **Population stability index (PSI).** PSI < 0.15 stable; 0.15–0.25 moderate; > 0.25 major (2 points). **PSI is not assessable in this engagement** because no usable date column remains after leakage removal (LC-A03-DS §4, §6 L3). The criterion is therefore recorded as **not applicable, 0 points, no penalty** — a criterion that cannot be computed must not inflate the score. The *status* of PSI in any given run is a result and is recorded in the validation report.
- **Calibration (aggregate).** The PDR criterion is **aggregate**: HL p > 0.05 for at least 3 of 4 model classes (LC-A01-PDR §6). This register implements the aggregate as follows:
  - **0 points** if ≥ 3 of 4 models have HL p > 0.05 (the aggregate passes).
  - **2 points** if ≥ 2 of 4 models have HL p ≤ 0.05 (the aggregate fails).
  - **A single model's HL failure (1 of 4)** does **not** score 2 points; it is recorded as a diagnostic in the validation report and does not fail the aggregate criterion.
  The per-model p-values are diagnostics; the scored criterion is the aggregate.

### §2.3 Unacceptable disparity

Fairness is evaluated on region (the lowest-cardinality geographic proxy, 4 Census regions), satisfying the ≤ 50-group cardinality cap (FD-05) and the N ≥ 30 group-size minimum (FD-03). The criterion and the bands:

- **The criterion (LC-A01-PDR §6).** DI ≥ 0.80 is the pre-registered floor. **A DI below 0.80 fails the criterion and blocks deployment pending remediation.** The floor is owned by the PDR.
- **The severity bands (this register).** Within a failure, the severity is classified as:
  - **0.60 ≤ DI < 0.80 — MODERATE.** Elevated disparate impact; 1 risk-score point; remediation required.
  - **DI < 0.60 — SEVERE.** Unacceptable disparity; 3 risk-score points; CRITICAL finding; deployment blocked pending remediation.

**Consequence language, stated once and unambiguously.** Every DI < 0.80 blocks deployment pending remediation (the PDR's floor consequence). The DCR's bands distinguish the *severity and point contribution* of the failure; they do not create a separate permission to deploy at MODERATE. A model at DI = 0.75 is blocked, with a MODERATE severity and 1 point; a model at DI = 0.55 is blocked, with a SEVERE severity and 3 points. *(If the compliance function prefers a graded posture in which MODERATE deploys with enhanced monitoring and only SEVERE blocks, that is a PDR change — the PDR's §6 "what fail will mean" is the owner of the blocking rule — and this register would follow. The current resolution is the strict reading of the PDR's language.)*

### §2.4 Triggers for further investigation

[unchanged from v3.0]

### §2.5 Failed validation

[unchanged from v3.0]

### §2.6 Escalation

[unchanged from v3.0]

## §3. Criterion catalogue

### §3.1 Performance criteria

| Criterion | Band / threshold | Risk-score points / action | Source |
|-----------|------------------|----------------------------|--------|
| AUC-ROC | ≥ 0.65 | 0 points (acceptable) | LC-A01-PDR §6 (floor); this register (bands) |
| AUC-ROC | 0.60–0.65 | 1 point (investigate) | this register |
| AUC-ROC | 0.55–0.60 | 2 points | this register |
| AUC-ROC | < 0.55 | 3 points (unacceptable floor) | this register |
| KS | ≥ 0.40 | 0 points (strong separation) | LC-A01-PDR §6 (strong tier) |
| KS | 0.30–0.40 | 1 point (moderate separation) | LC-A01-PDR §6 (floor tier) |
| KS | < 0.30 | HIGH finding | LC-A01-PDR §6 (floor failure) |
| Precision | ≥ 0.08 at the pre-registered operating threshold | Finding if below; the floor is the PDR's | LC-A01-PDR §6 |

**Performance component computation.** Performance = AUC points + KS points, capped at 3. Precision is a finding trigger (LC-A01-PDR §6) and does not add points; a precision failure is recorded in the validation report and may drive the verdict through the PDR criterion, not through this component.

### §3.2 Calibration criteria

| Criterion | Band / threshold | Action / points | Source |
|-----------|------------------|------------------|--------|
| HL p, aggregate | > 0.05 for ≥ 3 of 4 models | 0 points (GOOD) | LC-A01-PDR §6 |
| HL p, aggregate | ≤ 0.05 for ≥ 2 of 4 models | 2 points (POOR finding) | LC-A01-PDR §6 (aggregate rule) |
| HL p, per model | exactly 0.0 or 1.0 | SUSPICIOUS — flag as artifact (diagnostic, not a criterion failure) | this register |
| Slope / intercept | slope ≈ 1.0, intercept ≈ 0.0 | diagnostic context (unscored) | this register |

**Calibration component computation.** Calibration = 2 points if the aggregate rule fails (≥ 2 of 4 models with HL p ≤ 0.05), else 0. A single model's HL failure is a diagnostic and does not by itself score 2 points.

### §3.3 Fairness criteria (FD-01, FD-03, FD-05)

| Rule / metric | Threshold / condition | Category / action | Source |
|---------------|-----------------------|-------------------|--------|
| DI, criterion | < 0.80 | Fails the PDR floor; deployment blocked pending remediation | LC-A01-PDR §6 |
| DI, severity — MODERATE | 0.60 ≤ DI < 0.80 | 1 point; remediation required | this register |
| DI, severity — SEVERE | DI < 0.60 | 3 points; CRITICAL finding; deployment blocked pending remediation | this register |
| Group size (FD-03) | N ≥ 30 per group | Groups with N < 30 excluded from DI calculation | LC-A05-MD §8 |
| Cardinality (FD-05) | ≤ 50 total groups | Attributes above 50 groups invalid for the 4/5ths test | LC-A05-MD §8 |

### §3.4 Stability criteria

[unchanged from v3.0]

### §3.5 Explainability criteria

[unchanged from v3.0]

### §3.6 Risk-score components

[unchanged from v3.0]

## §4. Automated threshold guards (LC-G1 to LC-G6)

| Guard ID | Triggers when | Finding type | Source |
|----------|---------------|--------------|--------|
| LC-G1 | Leakage features present in the feature matrix | CRITICAL — leakage | LC-A03-DS §5; LC-A04-FDL §2.2 |
| LC-G2 | DI < 0.60 | CRITICAL — disparate impact | §3.3 |
| LC-G3 | HL aggregate fails: ≥ 2 of 4 models with HL p ≤ 0.05 | HIGH — poor calibration | §3.2 |
| LC-G4 | KS < 0.30 | HIGH — weak ranking sharpness | §3.1 |
| LC-G5 | ≥ 1 counterintuitive SHAP direction | HIGH — explainability anomaly | §3.5 |
| LC-G6 | Scope guard: split method is non-temporal (random) | Records the split limitation once; no repeated penalty | LC-A03-DS §4; §3.4 |

**LC-G6 note.** [unchanged from v3.0]

## §5. Change control, versioning, and authority

- **Version.** 3.1. Applied the three cross-document resolutions: precision floor is now **0.08** (the PDR's number; this register cites it), calibration consequence is the **aggregate** "≥ 2 of 4 fail" rule (matching the PDR's "≥ 3 of 4 pass"), and the fairness consequence language is the **three-band strict reading** (every DI < 0.80 blocks; MODERATE and SEVERE distinguish severity and points). Removed the `[cite: 2]` tokens. No threshold was changed except where it conflicted with the PDR, in which case the PDR's threshold governs.
- **Authority chain.** Developer (proposes) → Validator (reviews) → Model Risk Committee (approves with rationale). The MRC Chair may act as the MRC's delegate; the decision authority is the MRC, per LC-A01-PDR §2 (D1).
- **Sole approver.** The Model Risk Committee is the sole authority for threshold modifications; the Chair may approve on its behalf. An unauthorized threshold change is a major audit finding in subsequent validation cycles.

## Appendix A — Teaching notes

[unchanged from v3.0, plus:]

- **The precision floor's derivation** is the lesson that a pre-registered number must be *derived by a rule*, not chosen because it is round. The rule is stated in the PDR §6; the number is 0.08; a reviewer can check the rule even if they disagree with the number.
- **The calibration aggregate** is the lesson that a consequence mapping must implement the criterion's *aggregation level*, not a different level. A model-level consequence for an aggregate criterion is a silent disagreement.
- **The fairness consequence language** is the lesson that "blocking" attaches to the *criterion failure* (the floor), not to a severity band. The bands distinguish severity; they do not create a permission.

## Appendix B — Revision log

| Version | Change |
|---------|--------|
| 1.0 | Initial draft. |
| 2.2 | Structural reorganization; DCR guard renaming to LC-G; REJECT definition added. (Results and verdict sections present.) |
| 3.0 | Moved the results and verdict sections to MAP-VR-LC-001; reconciled precision, KS, calibration aggregation, fairness consequence, and decision-maker language with the PDR; added component computation rules; converted the guard table to finding types; retired LC-G6 as a scope guard; removed the `[cite: 2]` tokens; fixed the RVP reference. |
| 3.1 | Applied the resolved cross-document values: **precision floor 0.08** (PDR §6, with derivation); **calibration aggregate "≥ 2 of 4 fail"** (PDR's "≥ 3 of 4 pass"); **fairness strict three-band reading** (every DI < 0.80 blocks; MODERATE/SEVERE distinguish severity and points). Tokens removed throughout. |
