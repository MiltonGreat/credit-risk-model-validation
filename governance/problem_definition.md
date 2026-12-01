---
artifact_id:    LC-A01-PDR
version:        2.1
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Problem Definition Record
---

# LC-A01-PDR — Problem Definition Record

> **What this document is.** This is the pre-registration record for the Lending Club consumer credit risk validation engagement. It fixes the problem, the intended use, the population, the target, the success criteria, and the boundary — before any analysis is run. It deliberately contains no measured results, no pass/fail determinations, and no findings. Those live in the downstream documents named in §10. A PDR that contains its own results cannot demonstrate that its criteria were pre-registered.

## §1. Business problem

The bank holds a book of current consumer loans and has limited collections capacity. It needs a prioritization model: one that ranks current loans by the probability they will become seriously delinquent in the near term, so that collections effort is directed to the accounts most likely to benefit from early intervention.

The model does not decide whether to lend. Origination is historical and fixed in the dataset. The model decides where to look first among loans that already exist.

*What happens without it:* collections effort is allocated by days-past-due buckets alone, which react only after the first missed payment. A model that ranks by predicted default probability allows intervention before the first missed payment, when recovery is cheaper.

## §2. Decisions this validation supports

This PDR defines the problem for the validation engagement. The model's own business purpose is stated in §1; that purpose is the object being validated. The decisions below are the decisions the validation informs.

| ID | Decision | Decision-maker | Frequency |
|---|---|---|---|
| D1 | Whether the model may be used for portfolio risk assessment | Model Risk Committee | Annual |
| D2 | Whether the model's stated performance claim is accurate | Model owner | Once, at validation |
| D3 | Whether the model's disparate-impact exposure is acceptable | Compliance | Once, at validation |

## §3. Decisions this validation does not support

The validation does not support, and the model is not approved for:

| Decision | Why not | Owner of that decision |
|---|---|---|
| Individual loan approval or rejection | The model is not calibrated for individual decisions; the validation is expected to recommend against this use. | Credit team |
| Loan pricing | Set by the platform's risk-based pricing engine. | Pricing |
| Regulatory capital calculations | Out of scope; no capital model is being validated. | Finance / Regulatory Reporting |
| Compensation or performance evaluation | Not a model use. | HR |
| Any decision affecting a specific borrower without human review | The model is a prioritization aid, not an automated decision-maker. | Credit team |

## §4. Population and unit of analysis

- **Population.** U.S. consumer loan applicants who were approved and funded by Lending Club in the observed window (a 2018 snapshot). The analysis sample is a 10,000-row draw from `loans_full_schema.csv` (see §8 for the data dependency).
- **Unit of analysis.** One loan — one borrower–loan pair. Not the borrower: a borrower with two loans contributes two rows.

## §5. Target definition

| Status | Class |
|---|---|
| Charged Off, Late (31–120), In Grace Period, Late (16–30) | 1 — default |
| Fully Paid, Current | 0 — performing |
| Anything else | Excluded from training and evaluation |

**Threshold.** 16+ days past due, deliberately not 30+. Rationale: collections prioritization acts at the first sign of distress; 30+ is an IFRS 9 provisioning threshold, not an operational one.

**Class balance.** The sample is severely imbalanced. Class balance is a property of the data, recorded here because it determines the evaluation metrics; it is not an analysis result. The model will be evaluated on precision/recall and PR-AUC, not accuracy.

**Documented scope restriction.** The 16+ day threshold is not IFRS 9-compliant. This is a scope restriction, not a defect: the model never claims to be an IFRS 9 model. The restriction is recorded here so that it cannot be discovered after the fact and reframed as a finding.

## §6. Pre-registered success criteria

These criteria are fixed in advance and are the standard against which the model will be judged. Measured values, pass/fail determinations, and the overall verdict are recorded downstream (see §10). The separation is deliberate: a criterion is only meaningful if it is separable from the outcome.

| Criterion | Target | What "fail" will mean |
|---|---|---|
| AUC-ROC | ≥ 0.65 | Discrimination below the pre-registered floor; deployment not justified on performance grounds alone. |
| KS statistic | ≥ 0.30 (floor) and ≥ 0.40 (strong) | Below 0.30: tail separation insufficient for the stated prioritization use (HIGH finding). 0.30–0.40: floor met, moderate separation (DCR §3.1 maps this to 1 risk-score point). ≥ 0.40: strong separation. |
| Region-level disparate impact (DI) | ≥ 0.80 | Fairness finding; deployment blocked pending remediation. |
| Calibration (Hosmer–Lemeshow p) | > 0.05 for at least 3 of 4 model classes | Predicted probabilities not reliable for threshold-based decisions. |
| SHAP direction check | Sign of the top-ranked SHAP features consistent with credit-risk theory; fail on sign reversal for a pre-specified set of features | Model learned a relationship contrary to established credit-risk direction; conceptual soundness finding. |

**Precision is deliberately not pre-registered.** Precision at the operating threshold is a business-cost decision made post hoc and recorded in the DCR. This is a known limitation of the pre-registration and is stated here rather than disguised as a criterion.

## §7. Scope and exclusions

### In scope

- Binary default prediction on the historical Lending Club sample.
- Comparison of four model classes under identical hyperparameter search budgets.
- Fairness testing on region as a protected-attribute proxy (accepted for internal compliance sign-off; see the residual-risk note below).
- Calibration and stability assessment on the held-out set.
- SHAP-based direction check against credit-risk theory (criterion in §6).

### Excluded

| Exclusion | Reason | Model risk limitation / mitigation |
|---|---|---|
| IFRS 9 provisioning | Target threshold misaligned (16 vs 30 days); the model is not designed for expected credit loss. | Scope restriction; the model makes no IFRS 9 claim. |
| Canadian portfolios | U.S. data only. | No validation on the Canadian population; out of scope for this engagement. |
| Direct race/gender fairness testing | The dataset has no protected attributes; region is a proxy. | Region-level DI is an initial screen. Deemed sufficient for internal compliance sign-off, but residual fair-lending risk remains because race and gender are not directly observed and no imputation (e.g., BISG) is performed. |
| Macroeconomic stress testing | No macro factors in the dataset. | Out of scope; residual macro risk is a known limitation. |
| Time-based (out-of-time) validation | No usable date column remains after leakage removal (see LC-A03-DS §6 L3). | Temporal OOT validation is excluded, so performance cannot be verified against economic-cycle shifts. This introduces residual temporal model risk, which will carry a formal limitation in the validation report and must be monitored via post-deployment drift tracking. |
| Production scoring | No scoring service exists; the model is not approved. | Out of scope until a deployment decision is made. |

## §8. Assumptions and dependencies

### Assumptions

1. Historical default patterns in the Lending Club sample are representative of the operational book, notwithstanding the temporal-validation limitation in §7.
2. 16+ days past due is the operationally relevant distress threshold for collections.
3. Region is an acceptable operational proxy for protected attributes the model cannot observe — sufficient for internal compliance sign-off, with residual risk noted in §7.
4. The four-model comparison is informative regardless of which model the pre-registered criteria in §6 select.

### Dependencies

| Category | Dependency |
|---|---|
| Data | `loans_full_schema.csv` (hash recorded in LC-A03-DS §1) — no substitution permitted. |
| Upstream documents | LC-A03-DS (Data Specification), LC-A05-MD (Methodology), LC-A06-PS (Pipeline Specification), LC-A07-DCR (Decision Criteria Register), LC-A04-FDL (Feature Decisions). |
| Notebooks | NB01 → NB02 → NB03 → NB04 → NB05, in order; each notebook asserts its upstream contracts. |
| External tools | `fairlearn` (fairness metrics), `shap` (explainability), `scikit-learn`, `xgboost`, `lightgbm`. |
| Seed | `RANDOM_STATE = 42` (owned by LC-A06-PS §6.2); changing it invalidates all reproducibility claims. |

## §9. Failure modes and consequences

This section names what goes wrong if the model is wrong, and which named decision (§2) is affected.

| Failure mode | Who is harmed | Decision affected | Mitigation owner |
|---|---|---|---|
| Temporal instability (performance degrades across economic cycles) | Collections team (misallocated effort); borrowers (missed early intervention) | D1 | Model owner — post-deployment drift monitoring |
| Proxy bias in region-level fairness | Borrowers in under-served regions | D3 | Compliance — residual-risk acceptance or remediation |
| Poor calibration | Collections team (threshold-based prioritization unreliable) | D1, D2 | Model owner — recalibration before deployment |
| Discrimination below pre-registered floor | Model Risk Committee (cannot justify deployment) | D1 | Model owner — redevelopment or retirement |
| Model used for individual loan decisions despite §3 | Individual borrowers | — (out-of-scope use) | Credit team — usage controls and human-review requirement |

## §10. Pre-registration boundary

This PDR fixes the problem, the intended use, the population, the target, the pre-registered criteria, and the scope. It does not decide:

| Question | Where the answer lives |
|---|---|
| Did the model meet the success criteria? | LC-DCR-001 (measured thresholds, pass/fail per criterion) and MAP-VR-LC-001 (verdict) |
| What is the model's risk rating and recommendation? | MAP-VR-LC-001 |
| Is the model fair across protected groups? | MAP-VR-LC-001 (fairness section) and the fairness validation artifact |
| Is the model IFRS 9-compliant? | MAP-VR-LC-001 (conceptual soundness) — and the answer is no, by design, because the target threshold was set for collections, not provisioning |
| What remediation is required, by whom, and by when? | MAP-RP-001 (Model Risk Remediation Plan) |
| Can the model be deployed? | MAP-VR-LC-001 (deployability determination) |

The separation is deliberate. This record ends at the pre-registration. Everything downstream is in the documents listed above.

## Appendix A — Teaching notes

*(This appendix is commentary for instructional use and is not part of the formal record.)*

- §1 is the model of narrowing a problem until it is decidable: name the decision, name what is not being decided, give the operational rationale.
- §6 is the core lesson. Pair it with a deliberately bad PDR that contains its own AUC, and have students identify the circularity.
- §10 is the routing artifact. Have students fill in "where the answer lives" for a new question and check that no answer points back into the PDR.
- §7 teaches that an exclusion is not a free pass: every exclusion carries a named residual risk and, where applicable, a monitoring owner.
- §3 and §9 together teach the distinction between a decision that is out of scope and a failure mode of an in-scope decision. The §9 table is the check: every in-scope decision should have at least one failure mode, and every failure mode should map to a decision.
- The v2.1 KS tier is the ownership lesson: a consequence band (the DCR's 1-point mapping for 0.30–0.40) is not a criterion. The criterion owns the tier; the register owns the points. Two documents that each claim the other owns a number is how a threshold loses its owner.

## Appendix B — Revision log

| Version | Change |
|---|---|
| 1.0 | Initial draft. |
| 1.2 | Restructured decisions into supported/unsupported tables; added exclusion/mitigation table. |
| 2.0 | Removed all measured values, pass/fail language, and findings references. Folded "not supported" decisions out of the supported table into §3. Added SHAP direction criterion to §6. Recast precision as an explicit non-criterion. Rewrote §9 as a failure-mode table. Replaced the "Random Forest selected" assumption with a neutral statement. Separated teaching notes into Appendix A. |
| 2.1 | **(a)** §6 KS row: added the ≥ 0.40 strong tier as a second pre-registered tier (decision 3); the "what fail will mean" cell now names the 0.30–0.40 band and cites the DCR §3.1 point mapping so the criterion/points ownership is explicit. **(b)** §8 Dependencies: seed citation changed from "AS-001 §8" to "LC-A06-PS §6.2" (sole owner, decision 7a). **(c)** §7 excluded table: time-based validation citation updated from "DS-001 §7" to "LC-A03-DS §6 L3" to match the current data specification. **(d)** §8 upstream documents: "DS-001 / AS-001" replaced with the current artifact IDs (LC-A03-DS, LC-A05-MD, LC-A06-PS, LC-A07-DCR, LC-A04-FDL). **(e)** Appendix A: added the v2.1 KS-tier teaching note. |
