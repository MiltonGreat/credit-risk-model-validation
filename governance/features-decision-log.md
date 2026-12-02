---
artifact_id:    LC-A04-FDL
version:        2.3
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Feature Decision Log
---

# LC-A04-FDL — Feature Decision Log

> **What this document is.** This is the pre-registration log for every feature in the Lending Club validation. For each feature it records the name, the source (the column or columns in the data file it comes from), the availability at the decision the analysis supports, and the inclusion decision. It contains no measured results and no findings; those live in the validation report. The feature log is where leakage is caught: a feature that becomes available only after the decision is leakage, however strong its correlation, and the log forces the analyst to ask the question the correlation cannot answer.

**Relationship to the data specification.** Raw-file leakage exclusions — fields that exist in `loans_full_schema.csv` and are post-origination or post-resolution — are specified in LC-A03-DS §5 and are not restated here. This log records the feature-level decisions: identifiers, high-cardinality free-text, high-missingness, low-signal screening, and constructed features. The two documents are different by construction: LC-A03-DS owns what is in the file and what leaks from it; this log owns what the analyst decides to model.

**Decision context.** Availability is judged against the origination-time decision the model supports (LC-A01-PDR §1): a feature is legitimate if it is observable at the moment a loan is originated. The validation decisions the analysis informs are D1–D3 in LC-A01-PDR §2. Feature usage in the model is recorded in the training notebook (NB02) and explained via SHAP in the validation notebook (NB03); this log records the inclusion decision only.

## §1. Purpose and scope

This log records, for every feature in the Lending Club dataset, the decision to include, exclude, transform, or construct it — and the reason. It is the contract between the feature inventory produced by NB01 and the training in NB02. Any change to a decision is a version bump and a re-run.

**What this log does not do.** It does not document how the model uses a feature (training in NB02; explainability in NB03). It does not compute feature importance (that is the validation report's SHAP analysis). It records the decision and the evidence for the decision.

**Inventory status.** The list of columns in `loans_full_schema.csv`, with types, is a data property recorded in LC-A03-DS §2 and Appendix A. The decisions below are made against that inventory; the inventory itself is not a modeling result.

## §2. Inclusion and exclusion rules

### §2.1 Inclusion criteria

The default decision is **INCLUDE**. The burden is on the exclusion rule, not on the analyst: a feature is included unless one of the ordered rules in §2.2 fires, or unless it is excluded by a pre-declared exemption (§2.3).

**The one positive criterion.** The feature must be available at origination (i.e., it must not be post-origination information). This is the leakage rule and the most important inclusion criterion. It is applied per feature: the per-feature tables in §5 record, for each feature, its availability (origination, post-origination, post-resolution, unknown) and the evidence for that classification.

### §2.2 Exclusion criteria and rules

Applied in order. Once a rule fires, the feature is excluded and later rules do not matter. Each feature is listed in exactly one exclusion group in §5 — the group of the first rule that fires.

| Order | Rule | What it catches | Examples (illustrative; the full list is in §5) |
|---|---|---|---|
| 1 | Leakage | Post-origination or post-resolution information; knowing it would invalidate the model | `balance`, `paid_*`, `months_since_*` |
| 2 | Identifier or non-modelable free-text | Row indices; free-text fields with no stable encoding | `Unnamed: 0`, `emp_title` |
| 3 | High missingness | Missing rate above the pre-declared threshold; imputation would introduce bias | Joint income/verification fields |
| 4 | Low univariate signal | Information Value below the pre-declared threshold, on features not on the core-factor list | Thin credit-file features |

**Rule 1 (leakage).** The candidate set is the full column list in LC-A03-DS Appendix A. Every column classified as post-origination or post-resolution in LC-A03-DS §5 is excluded here as well; that list is not restated. This log adds only feature-level leakage exclusions, if any, and records their availability evidence in §5.

**Rule 2 (identifier / non-modelable).** Covers row indices and free-text fields that cannot be stably encoded. `emp_title` is excluded here as high-cardinality free-text, not as an identifier; the rule is named to reflect both cases.

**Rule 3 (high missingness).** **Threshold: 50%.** This threshold is owned by **LC-A03-DS §7**, which states the same number. The measured missingness profile is a data property recorded in LC-A03-DS §7 and is not restated here. A feature excluded under Rule 3 is recorded as a documented limitation, not a defect.

**Rule 4 (low univariate signal).** The screening method is Information Value (IV) with standard WOE binning.

- **Formula.** IV = Σ (P(X=x | Y=1) − P(X=x | Y=0)) × WOE(x), where WOE(x) = ln(P(X=x | Y=1) / P(X=x | Y=0)). Numeric features are binned into deciles (or standard 10-bin optimal binning); categorical features are binned by level, with rare levels merged.
- **Bands (pre-registered).** `< 0.02` → low (excluded under Rule 4 unless the feature is on the core-factor list, §2.3); `0.02–0.10` → moderate (included); `0.10–0.30` → strong (included); `> 0.30` → very strong (included); `> 0.50` → flagged suspicious — check for leakage and referred to the validation report. The > 0.50 flag is a leakage net, not an exclusion rule: a feature with IV > 0.50 is not excluded by Rule 4, but it is investigated under Rule 1 before it is accepted.
- **Threshold.** low (< 0.02) is excluded unless the feature is on the core-factor list (§2.3).
- **Change from v1.2 and its consequence.** The v1.2 draft used a heuristic and called it IV. Under true IV the screening must be re-run and the score bands in §5 re-derived. The seven core factors are exempt by rule, so their band does not affect inclusion. The other features' bands may shift, and the included-feature set may grow: a feature that was low under the heuristic may be moderate under true IV and therefore included. The re-derived bands are recorded in the validation report; this log records the decision and the rule.

The screening scores themselves are analysis results and are reported in the validation report; this log records only the score band that the rule acts on.

### §2.3 Core-factor exemption (pre-declared)

Rule 4 does not apply to a pre-declared list of core credit-risk factors. These are retained regardless of their IV band because they are foundational to credit-risk modeling and to the business meaning of the model, not because of their univariate performance. The list is fixed here:

| Core factor | Justification |
|---|---|
| `loan_amount` | Origination size; foundational credit-risk factor. |
| `term` | Loan structure and duration; mandatory underwriting dimension. |
| `interest_rate` | Origination-time price; core risk indicator. |
| `grade` | The platform's own risk grade; core risk indicator (see the proxy note in §4). |
| `annual_income` | Borrower capacity; core affordability metric. |
| `debt_to_income` | Borrower leverage; core affordability metric. |
| `delinq_2y` | Recent delinquency history; critical credit-risk indicator. |

A feature on this list is exempt by rule from Rule 4. It is not an "override"; it does not require analyst judgment at decision time. If a core factor is excluded for a reason other than Rule 4 (e.g., leakage), that exclusion stands and is recorded in §5.

**Analyst override (residual).** For features not on the core-factor list, a Rule-4 exclusion may be overridden only by recording (a) the business reason, (b) the credit-risk-theory justification, and (c) the reviewer who approved it. Overrides are listed in §5.1 and are expected to be rare; a large number of overrides is a signal that the core-factor list is incomplete, and the list should be revised rather than the overrides multiplied.

## §3. Engineered features

Constructed in NB02 Phase 6. Each engineered feature names the raw column(s) it derives from and the transformation; the raw columns are those in LC-A03-DS Appendix A.

| Engineered feature | Source column(s) | Construction | Rationale |
|---|---|---|---|
| `dti_high` | `debt_to_income` | `debt_to_income > 36` (binary) | 36% is the mortgage-industry DTI threshold; used here as a binary "high-DTI" regime indicator, not as a credit-approval cutoff. |
| `int_rate_high` | `interest_rate` | `interest_rate > 15` (binary) | 15% marks the high-cost regime; used as a binary indicator of origination-time price tier, not as a pricing rule. |
| `loan_to_income` | `loan_amount`, `annual_income` | `loan_amount / annual_income`, capped at 5 | Relative loan size; the cap prevents extreme values from dominating. |
| `emp_years` | `emp_length` | String → numeric (`"10+ years"` → 10, `"< 1 year"` → 0.5) | Employment length as a borrower-stability signal; standard conversion. **`emp_years` is the modeled feature name.** The raw `emp_length` column is not modeled directly (see §5.1). |

**`emp_years` guard (specification, not execution).** If `emp_length` is all-missing in the training data, `emp_years` will be dropped and a finding will be recorded in the validation report. Otherwise `emp_years` will be populated. The guard is a conditional specification; whether it fires is an outcome recorded in the validation report, not in this log.

**Threshold justification.** Each constant above is a regime indicator for the model, not a business cutoff. The thresholds are fixed here so that a second analyst reproduces them exactly; they are not tuned.

## §4. Proxy features

**Proxy: `grade` and `sub_grade`.**

- **Intended concept.** Credit risk.
- **Gap.** Grades are assigned by Lending Club's proprietary scoring model, not by the analyst's model. The model therefore partially replicates the platform's underwriting.
- **Mitigation (v2.3).** The model is scoped as a validation of the platform's risk assessment (LC-A01-PDR §2, D1 and the "not supported" decisions in §3). Results will be reported **with and without** `grade`/`sub_grade` to show the effect. **This comparison is a required diagnostic artifact:** NB02 must emit `grade_sensitivity.csv` with columns `Model`, `With_Grade_AUC`, `Without_Grade_AUC`, `Delta_AUC` (contract in LC-A06-PS §4.2). The artifact is a diagnostic, not a selection criterion; the selected model is chosen under the pre-registered rule (LC-A05-MD §1) on the full feature set. A material `Delta_AUC` is recorded in the validation report as context for the proxy limitation, not as a re-selection trigger.

**`region` is not a model feature.** It is used only as the fairness grouping variable (LC-A05-MD §8) and is not eligible for inclusion in any model. It is recorded here so that a reviewer does not look for it in the included-features table.

## §5. Feature decisions

Each feature is listed in exactly one group: the group of the first rule that fires, or the included group if no rule fires. Every entry records availability at origination and the evidence for that classification.

**Availability values.** `origination` (observable at application time), `post-origination` (updated by the servicer after origination), `post-resolution` (observable only after repayment or charge-off), `unknown` (evidence not established; treated as excluded).

**Score bands under true IV.** The bands below are the pre-registered bands from §2.2. The band for each feature is a result of re-running the screen under true IV and is recorded in the validation report. This log records the decision rule and the resulting inclusion group; the per-feature band cells say `(see validation report)` where the band is not fixed by the core-factor exemption. If the re-run moves a feature from §5.5 to moderate, it is included and must be moved to §5.1 before the model is fit. This is the material consequence of the v1.2 → v2.3 screening-method change.

### §5.1 Included features

| Feature | Source column | Type | Availability | Availability evidence | Decision basis | Score band |
|---|---|---|---|---|---|---|
| `loan_amount` | `loan_amount` | Numeric | origination | Application-time field. | Core factor (§2.3). | (exempt from Rule 4) |
| `term` | `term` | Ordinal | origination | Application-time field. | Core factor (§2.3). | (exempt from Rule 4) |
| `interest_rate` | `interest_rate` | Numeric | origination | Application-time field. | Core factor (§2.3). | (exempt from Rule 4) |
| `grade` | `grade` | Ordinal | origination | Platform-assigned at origination (see §4 proxy note). | Core factor (§2.3). | (exempt from Rule 4) |
| `annual_income` | `annual_income` | Numeric | origination | Self-reported at application. | Core factor (§2.3). | (exempt from Rule 4) |
| `debt_to_income` | `debt_to_income` | Numeric | origination | Computed at application. | Core factor (§2.3). | (exempt from Rule 4) |
| `delinq_2y` | `delinq_2y` | Numeric | origination | Credit-bureau field as of application. | Core factor (§2.3). | (exempt from Rule 4) |
| **`emp_years`** | **`emp_length`** | **Numeric (engineered)** | **origination** | **Self-reported at application; constructed in §3.** | **Survives all rules; constructed feature (§3).** | **(see validation report)** |
| `homeownership` | `homeownership` | Categorical | origination | Application-time field. | Survives all rules. | (see validation report) |
| `inquiries_last_12m` | `inquiries_last_12m` | Numeric | origination | Credit-bureau field as of application. | Survives all rules. | (see validation report) |

**`emp_length` (raw column) — not modeled directly.** The raw `emp_length` column is the **source** for `emp_years` (§3); the modeled feature is `emp_years`. `emp_length` does not appear as a separate modeled feature. This split is recorded here so that NB02's feature list, `feature_inventory.csv`, and `monotonicity_check.csv` all use the same feature name (`emp_years`) and no document treats the raw column as a model input.

### §5.2 Excluded — Rule 1 (leakage)

Raw-file leakage exclusions are specified in **LC-A03-DS §5** and are not restated here. The DS §5 list for this file is `balance`, `paid_total`, `paid_principal`, `paid_interest`, `paid_late_fees`, and `issue_month` (temporal). Feature-level leakage exclusions, if any, are listed below with their availability evidence.

| Feature | Availability | Availability evidence |
|---|---|---|
| (none at feature level; all leakage exclusions are raw-file fields owned by LC-A03-DS §5) | — | — |

### §5.3 Excluded — Rule 2 (identifier / non-modelable free-text)

| Feature | Availability | Reason |
|---|---|---|
| `Unnamed: 0` | unknown | Row-index artefact; not a data field. (If the file has a synthetic `loan_id`, list it here with role identifier.) |
| `emp_title` | origination | High-cardinality free-text job title; no stable encoding. |

### §5.4 Excluded — Rule 3 (high missingness)

The missingness profile is a data property recorded in **LC-A03-DS §7**; the measured percentages are not restated here. The threshold is **50%**, owned by LC-A03-DS §7 and cited here. Features caught by an earlier rule are not listed here, even if they are also high-missingness; the rule order in §2.2 governs. **Whether each joint field below actually crosses 50% is a measured property recorded in DS §7; if a joint field measures ≤ 50%, it falls through to Rule 4 and must be moved to §5.5 (or §5.1 if moderate or above).**

| Feature | Availability | Note |
|---|---|---|
| `verification_income_joint` | origination | Joint field; high-missingness candidate. Exclusion is a limitation, not a defect — **conditional on DS §7 measuring > 50%.** |
| `annual_income_joint` | origination | Joint field; high-missingness candidate. Exclusion is a limitation, not a defect — **conditional on DS §7 measuring > 50%.** |
| `debt_to_income_joint` | origination | Joint field; high-missingness candidate. Exclusion is a limitation, not a defect — **conditional on DS §7 measuring > 50%.** |

(`months_since_90d_late` and `months_since_last_delinq` are excluded by Rule 1 in LC-A03-DS §5 and are therefore not listed here.)

### §5.5 Excluded — Rule 4 (low univariate signal)

Features below the Rule-4 threshold (IV < 0.02) under the true-IV screen and not on the core-factor list. Screening scores are in the validation report. This list is provisional until the true-IV screen is re-run: a feature listed here whose true-IV band is moderate or above is included and must be moved to §5.1 before the model is fit.

| Feature | Availability | Score band | Note |
|---|---|---|---|
| `total_credit_lines` | origination | (see validation report) | Credit-history breadth. |
| `open_credit_lines` | origination | (see validation report) | Credit-history breadth. |
| `total_credit_limit` | origination | (see validation report) | Credit capacity. |
| `total_credit_utilized` | origination | (see validation report) | Utilisation. |
| `num_collections_last_12m` | origination | (see validation report) | Collection events. |
| `num_historical_failed_to_pay` | origination | (see validation report) | Historical failures. |
| `current_accounts_delinq` | origination | (see validation report) | Current delinquencies. |
| `total_collection_amount_ever` | origination | (see validation report) | Collection amount. |
| `current_installment_accounts` | origination | (see validation report) | Account count. |
| `accounts_opened_24m` | origination | (see validation report) | Recent account activity. |
| `num_satisfactory_accounts` | origination | (see validation report) | Account quality. |
| `num_accounts_120d_past_due` | origination | (see validation report) | Severe delinquency count. |
| `num_accounts_30d_past_due` | origination | (see validation report) | Delinquency count. |
| `num_active_debit_accounts` | origination | (see validation report) | Debit account count. |
| `total_debit_limit` | origination | (see validation report) | Debit limit. |
| `num_total_cc_accounts` | origination | (see validation report) | Credit-card count. |
| `num_open_cc_accounts` | origination | (see validation report) | Open credit-card count. |
| `num_cc_carrying_balance` | origination | (see validation report) | Credit-card carrying balance. |
| `num_mort_accounts` | origination | (see validation report) | Mortgage account count. |
| `account_never_delinq_percent` | origination | (see validation report) | Delinquency-free percentage. |
| `tax_liens` | origination | (see validation report) | Tax liens. |
| `public_record_bankrupt` | origination | (see validation report) | Bankruptcy. |
| `earliest_credit_line` | origination | (see validation report) | Credit-history start. |
| `months_since_last_credit_inquiry` | origination | (see validation report) | Recent inquiry timing. |

## §6. Fairness implications

**Rule for flagging.** A feature is flagged as a potential fairness-relevant proxy if it is plausibly correlated with a protected class that the data does not observe (race, gender) and is not the fairness grouping variable itself. The flags below are screening hypotheses, not findings; the fair-lending testing in the validation is performed on `region` (LC-A05-MD §8), not on these flags.

| Feature | Why it is a potential proxy |
|---|---|
| `homeownership` | Correlates with wealth, geography, and (historically) race. |
| `emp_years` | Correlates with age and with labor-market access. |
| `annual_income` | Correlates with geography and with group-level income disparities. |
| `debt_to_income` | Correlates with income and with credit-market access. |
| `loan_amount` | Correlates with income and with the loan purposes available to different populations. |
| `grade` | The platform's proprietary score; to the extent the platform's model has disparate impact, `grade` carries it into this model. |

`region` is not a model feature; it is the fairness grouping variable (LC-A05-MD §8) and is recorded here only so that a reviewer does not look for it in §5.1.

## Appendix A — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- §2.1 + §5.1's Availability column is the central lesson: the leakage rule is stated once, but the evidence for each feature's availability is recorded per feature.
- §2.3's core-factor exemption is the pre-registration lesson at its sharpest: an exception that is not itself a rule is not a pre-registration.
- §2.2 Rule 4's true-IV method teaches the difference between a heuristic and a standard measure. A heuristic must be named as a heuristic; a standard measure earns its name. The > 0.50 "suspicious" flag is the positive example: a standard measure has known diagnostics, and the diagnostics can be used as a leakage net.
- The v2.3 Rule 3 threshold is the ownership lesson in its smallest form: the DS owns the number, the FDL cites it, and the citation and the number must match or the specification contradicts itself.
- §3/§5.1's `emp_length`/`emp_years` split is the naming lesson: a feature inventory that lists the raw source and the modeled name as if they were both model inputs produces a SHAP table that cannot be read.
- §4's v2.3 artifact contract is the honesty lesson: a diagnostic that is promised but not emitted is a promise, not a diagnostic. The `grade_sensitivity.csv` contract makes the proxy mitigation checkable.
- §6's flagging rule teaches that a fairness screening section needs a rule for what gets flagged.

## Appendix B — Revision log

| Version | Change |
|---|---|
| 1.0 | Initial draft. |
| 1.2 | Added the four ordered exclusion rules, the proxy discussion, the engineered-feature table, the leakage list, the fairness section. |
| 2.0 | Added per-feature Availability and Source columns; removed measured IV values and missingness percentages; replaced the undefined "Analyst Override" with a pre-declared core-factor exemption; rewrote the `emp_years` guard as a conditional; consolidated leakage ownership to LC-A03-DS §5; fixed double-listing in Rules 1 and 3; removed the redundant stability section; rewrote the fairness section around a flagging rule; fixed stale references. |
| 2.1 | Filled Rule 3 threshold (50%, proposed) and Rule 4 screening method (true IV, proposed); confirmed the seven-feature core-factor list; updated §5.1 score-band column. |
| 2.2 | Confirmed Option B: Rule 4 is true Information Value with standard WOE binning, replacing the v1.2 heuristic. |
| 2.3 | **(a)** Rule 3: threshold confirmed at **50%**, owned by **LC-A03-DS §7**, PROPOSED marker removed; §5.4 joint-field exclusions now explicitly conditional on DS §7 measuring > 50% (if ≤ 50%, move to §5.5/§5.1). **(b)** §3 and §5.1: split `emp_length` (raw source, not modeled) from `emp_years` (engineered, modeled); §3 `emp_years` row states it is the modeled feature name; §5.1 replaces the `emp_length` row with an `emp_years` row and adds the "`emp_length` not modeled directly" note. **(c)** §4: grade/sub_grade sensitivity promise converted to a required artifact — NB02 emits `grade_sensitivity.csv` (`Model`, `With_Grade_AUC`, `Without_Grade_AUC`, `Delta_AUC`), contract in LC-A06-PS §4.2; the comparison remains a diagnostic, not a selection criterion. **(d)** §5.2: DS §5 leakage list restated as the corrected `balance`/`paid_*`/`issue_month` set (matching LC-A03-DS v2.1), not the retired `total_pymnt`/`last_*` list. **(e)** §5.5: added `months_since_last_credit_inquiry` (present in the OpenIntro schema, absent from the prior list). **(f)** Appendix A: added the Rule 3 ownership, `emp_length`/`emp_years` naming, and §4 artifact-contract teaching notes. |
