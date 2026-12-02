---
artifact_id:    LC-A03-DS
version:        2.1
status:         pre-registration
project:        Lending Club Consumer Credit Risk Model Validation
document_title: Data Specification
supersedes:     DS-001 (see note in §1)
---

# LC-A03-DS — Data Specification

> **What this document is.** This is the pre-registration specification for the data used in the Lending Club validation. It records the data's provenance (source, version, date, hash), its schema, its missingness, its known limitations, and the handling decisions that will be applied to it. It contains no measured results and no findings; those live in the validation report. A data specification is what a reviewer checks execution against — the data is where most failures originate, and it is the part of the analysis the reviewer is least able to check independently.

**Document ID note.** Earlier drafts of the dependent documents (LC-A01-PDR §8, LC-A05-MD §7) refer to "DS-001." That reference is superseded by this document. The dependent documents cite LC-A03-DS and the section numbers used below.

## §1. Provenance

| Element | Value |
|---|---|
| Source | Lending Club Loan Data snapshot (`loans_full_schema.csv`), OpenIntro extract |
| Dataset version | **`openintro` R package v2.4.0 data release (2022-09-01)** [citation:1]; *confirm against the file you loaded* |
| Release / download date | **[FILL: date the snapshot was retrieved]** — the OpenIntro extract is 10,000 loans issued Q1 2018 [citation:2] |
| File hash | **`52872e7d4f8a388b`** (from the prior DS; re-confirm on load) |
| Format | CSV |
| Records | Exactly 10,000 loan rows — a curated sample of the broader historical Lending Club book [citation:1][citation:2] |
| Licence | CC BY-SA (OpenIntro extract) [citation:2]; public dataset; terms permit analytical and model-validation use |
| Access method | Public download; secured and locked for this project |
| Substitution constraint | No substitution of the data file is permitted. The hash in this table is the enforcement mechanism; a file whose hash does not match is rejected on load. |

The hash identifies the file; the version and date identify the vintage. Both are required: a hash alone does not tell a reviewer whether the underlying book was re-released or the sample redrawn. The OpenIntro extract is a **Q1 2018 snapshot**, not the full Lending Club book [citation:2]; the version field records the package release that distributes it, and the date records your download.

## §2. Schema

The table lists every column that appears in any handling decision in §3, §4, or §5, plus every column used as a feature, target, identifier, or date. The full column list of `loans_full_schema.csv` is in **Appendix A**. If a column is absent from both this table and Appendix A, it is not used.

| Column | Type | Role | Description |
|---|---|---|---|
| `loan_status` | string | target | Loan status; mapped to the binary target per §3. |
| `issue_month` | string/date | date | Origination month (Jan-2018, Feb-2018, Mar-2018) [citation:2]. Excluded from features (§5); the only candidate date column, and its exclusion is the reason for the split exception in §4. |
| `balance` | numeric | excluded | Current balance on the loan — post-origination observation (leakage; §5). |
| `paid_total` | numeric | excluded | Total paid on the loan — post-origination observation (leakage; §5). |
| `paid_principal` | numeric | excluded | Principal paid — post-origination observation (leakage; §5). |
| `paid_interest` | numeric | excluded | Interest paid — post-origination observation (leakage; §5). |
| `paid_late_fees` | numeric | excluded | Late fees paid — post-origination observation (leakage; §5). |
| *(remaining feature columns)* | various | feature | Enumerated in Appendix A with type and one-line description. |

**Schema enforcement (v2.1, set equality).** On load, the first notebook in the chain asserts **(a)** the file hash matches §1; **(b)** the row count is exactly 10,000; and **(c)** **`set(Appendix A columns) == set(df.columns)`** and each column's role in Appendix A matches the decision in §5 (for leakage) or LC-A04-FDL §5 (for feature decisions). A column present in the file but absent from Appendix A, or vice versa, fails the check. A failure at any of these three checks halts the chain; the data is not processed.

## §3. Population, unit of analysis, and target mapping

- **Population.** U.S. consumer loan applicants who were approved and funded by Lending Club in the observed sample window. The OpenIntro extract is **10,000 personal loans issued in Q1 2018** [citation:2].
- **Unit of analysis.** One loan (one borrower–loan pair). A borrower with multiple loans contributes multiple rows.
- **Selection and coverage.** The 10,000-row file is the authoritative sample for this validation. Its exact historical draw mechanism is undocumented in the public release; this is a known limitation (L2, §6) regarding population representativeness.
- **Exclusions at source.** Applications that were declined, withdrawn, or never funded are absent from the dataset. The analysis is therefore conditional on prior credit approval. This is an inherent selection bias and a known limitation (L1, §6).

**Target mapping (per LC-A01-PDR §5; the definition lives in the PDR, the data-side mechanics live here):**

| Status | Class |
|---|---|
| Charged Off, Late (31–120), In Grace Period, Late (16–30) | 1 — default |
| Fully Paid, Current | 0 — performing |
| Anything else | Excluded from training and evaluation |

**Target mechanics.** The mapping is applied by exact string match on the status column after trimming surrounding whitespace. The observed status values in this extract are `Current`, `Fully Paid`, `Late (16-30 days)`, `Late (31-120 days)`, `In Grace Period`, `Charged Off` [citation:2]. A status string not listed in either of the first two rows above is treated as "Anything else" and excluded; the count of such rows is logged by the notebook and reported in the validation report (it is an analysis result, not a data property, and is not stated here). Note the hyphen/space difference between the PDR's `Late (16–30)` and the file's `Late (16-30 days)`; the exact-match rule applies to the file's strings, and the PDR's labels are the class names.

**Class balance.** The target is severely imbalanced (the default class is a small minority of the sample). **The snapshot is soon after origination, and nearly all loans are `Current`** [citation:2] — this is a known property of the Q1 2018 extract and a limitation on the observable default count. The measured rate is a data property and is not stated in this pre-registration document; it is recorded in the validation report. Evaluation therefore uses precision/recall and PR-AUC rather than accuracy (LC-A05-MD §3).

## §4. Split

**Split specification.** Random stratified 80/20 train/held-out split, stratified on the target, `random_state = 42`. The split is made after the target filter in §3 and before any fitting. (This matches LC-A05-MD §7 step 3; the two documents must not diverge on whether the split is stratified.)

**Seed.** `RANDOM_STATE = 42`, owned by **LC-A06-PS §6.2**. Changing the seed invalidates all reproducibility claims. A citation to any other section for the seed value is a defect in this document.

**Rationale and scope limitation.** Time-based out-of-time (OOT) validation would be the prescribed split for time-ordered data. It is excluded because `issue_month` is removed during leakage elimination (§5), leaving no usable date column. The extract's `issue_month` covers a **narrow three-month window** (Jan–Mar 2018) [citation:2], so even if retained it would not support a meaningful time split. Model generalization is therefore tested via a random stratified hold-out rather than vintage time splits. This carries a formal model-risk limitation regarding economic-cycle stability, recorded as L3 (§6) and tracked as a planned open item in MAP-RP-001.

## §5. Leakage exclusions (handling decisions)

The following columns will be excluded from every feature set in every notebook. Exclusion is a specification, not an execution event: the rule applies in all notebooks, including any re-run.

**Post-origination payment and balance fields.** These are observable only after origination or after default resolution; including them would inflate performance artificially and invalidate the prioritization use case.

- `balance`, `paid_total`, `paid_principal`, `paid_interest`, `paid_late_fees`

**Temporal / identification fields.** `issue_month` is removed to eliminate structural leakage. Its removal is also the reason for the split exception in §4; the two consequences are recorded together there and here so that a reviewer sees the link.

- `issue_month`

**Rationale (all groups).** These fields are only observable post-origination or are date fields whose retention would create structural leakage. Including them would artificially inflate model performance and invalidate the prioritization use case.

*Note on the prior DS's leakage list:* the earlier v2.0 list named `total_pymnt`, `total_rec_prncp`, `total_rec_int`, `total_rec_late_fee`, `recoveries`, `collection_recovery_fee`, `last_pymnt_d`, `last_pymnt_amnt`, `last_credit_pull_d`, `last_fico_range_high`, `last_fico_range_low`. **Those columns are not present in the OpenIntro `loans_full_schema.csv` extract** [citation:1][citation:3]. The extract's post-origination fields are the `paid_*` and `balance` columns listed above. The v2.1 list is therefore the correct list for *this* file; the v2.0 list was inherited from the full Lending Club schema and is a defect corrected here.

## §6. Known limitations

Each limitation is stated here, defined, and given an impact and a downstream consequence. L-codes are used by the dependent documents; a code that does not appear in this table is a defect in the dependent document.

| ID | Limitation | Impact | Downstream consequence |
|---|---|---|---|
| L1 | Data is conditional on prior credit approval (declined, withdrawn, and unfunded applications are absent). | Inherent selection bias; the model is valid only for the approved-and-funded population. | Residual population risk accepted for this engagement; noted in the validation report. |
| L2 | The historical draw mechanism of the 10,000-row sample is undocumented in the public release. | Representativeness of the broader Lending Club book is unknown. | Residual population risk accepted; noted in the validation report. |
| L3 | No usable date column remains after leakage removal, so time-based OOT validation is excluded. `issue_month` covers only Jan–Mar 2018 [citation:2], so it would not support a time split even if retained. | Model performance cannot be verified against economic-cycle shifts; PSI cannot be computed. | Formal temporal model-risk limitation in the validation report; planned open item in MAP-RP-001. |
| L4 | **The extract is a Q1 2018 snapshot taken soon after origination; nearly all loans are `Current`** [citation:2]. The observed default count is therefore small and the binary target is measured on a short horizon. | The model is trained on a snapshot in which most outcomes are unresolved; the default class is both a small minority and potentially not representative of eventual charge-off. Discrimination and calibration estimates carry snapshot-horizon risk. | Recorded in the validation report as a snapshot-horizon limitation; the model's prioritization use is scoped accordingly; no claim of long-horizon default prediction is made. |

## §7. Missingness

**Threshold (pre-registered, owned here).** A column with a missing rate **above 50%** is dropped from the feature set. This threshold is the single owner of the Rule 3 threshold; **LC-A04-FDL §2.2 Rule 3 cites this section and must state 50%**. If the measured profile shows a column between 45% and 55% missing, the threshold decision is recorded explicitly rather than left to the boundary.

**Imputation rule (pre-registered).** Imputation is fit on the **training split only** and applied unchanged to the held-out set; fitting on the full dataset is a leakage and is prohibited.

| Column group | Missing count | Missing % | Planned handling |
|---|---|---|---|
| *(per column or per group)* | — | — | — |
| `emp_length` | **[FILL]** | **≈ 8%** [citation:2] | Below threshold; impute with training-split median, or flag-and-impute (missing-indicator + median) — state the choice per column |
| `debt_to_income` | **[FILL]** | **small** [citation:2] | Below threshold; training-split median impute |
| `annual_income_joint`, `verification_income_joint`, `debt_to_income_joint` | **[FILL]** | **high (joint fields)** | Apply the 50% rule; if > 50%, drop under Rule 3 and record as limitation (FDL §5.4) |
| *(all other columns)* | **[FILL from file]** | **[FILL]** | Drop if > 50%; else median (numeric) / `"MISSING"` level + indicator (categorical) |

**Handling rules (pre-registered).**

1. A column with a missing rate above **50%** is dropped from the feature set. The drop is logged by the notebook and reported in the validation report.
2. A column at or below 50% is handled by one of: **(a)** drop rows with missing values (only if the loss is negligible and stated here), **(b)** impute with the training-split median (numeric) or a `"MISSING"` level plus missing-indicator (categorical), or **(c)** flag-and-impute. The per-column choice is recorded in the table above.
3. No imputation is performed on the target column; rows with a missing or unmapped target status are excluded per §3.
4. Missingness is not used as a leakage vector: `paid_*` and `balance` columns are excluded entirely (§5) rather than imputed.
5. Imputation statistics are computed on the training split only and applied to the held-out set unchanged.

## Appendix A — Full column list

**Source of truth:** the OpenIntro `openintro` package `loans_full_schema` documentation (55 columns, 10,000 observations) [citation:1][citation:3]. Roles follow §5 (leakage) and LC-A04-FDL §5 (feature decisions). **Every column in the file must appear here exactly once**, and the §2 set-equality check enforces it.

| Column | Type | Role | Description |
|---|---|---|---|
| `emp_title` | string | excluded (Rule 2) | Job title; high-cardinality free-text (FDL §5.3). |
| `emp_length` | numeric | feature (transformed → `emp_years`) | Years in job, 0–10 (10 = 10+); ≈8% missing [citation:2]; FDL §3. |
| `state` | string | feature (fairness grouping only) | Two-letter state code; `region` derived from it is the fairness grouping variable, **not a model feature** (FDL §4). |
| `homeownership` | string | feature | `MORTGAGE`, `RENT`, `OWN` [citation:2]; FDL §5.1. |
| `annual_income` | numeric | feature | Self-reported annual income; core factor (FDL §2.3). |
| `verified_income` | string | feature | `Verified`, `Source Verified`, `Not Verified` [citation:2]. |
| `debt_to_income` | numeric | feature | Debt-to-income ratio; core factor; small missingness [citation:2]. |
| `annual_income_joint` | numeric | excluded (Rule 3 if > 50%) | Joint annual income; high-missingness joint field (FDL §5.4). |
| `verification_income_joint` | string | excluded (Rule 3 if > 50%) | Joint income verification; high-missingness joint field. |
| `debt_to_income_joint` | numeric | excluded (Rule 3 if > 50%) | Joint DTI; high-missingness joint field. |
| `delinq_2y` | numeric | feature | Delinquencies in last 2 years; core factor (FDL §2.3). |
| `months_since_last_delinq` | numeric | excluded (Rule 1) | Months since last delinquency; post-origination observation (DS §5). |
| `earliest_credit_line` | numeric | excluded (Rule 4) | Year of earliest credit line; low-signal provisional (FDL §5.5). |
| `inquiries_last_12m` | numeric | feature | Credit inquiries in last 12 months; FDL §5.1. |
| `total_credit_lines` | numeric | excluded (Rule 4) | Total credit lines; provisional low-signal (FDL §5.5). |
| `open_credit_lines` | numeric | excluded (Rule 4) | Open credit lines; provisional (FDL §5.5). |
| `total_credit_limit` | numeric | excluded (Rule 4) | Total available credit; provisional (FDL §5.5). |
| `total_credit_utilized` | numeric | excluded (Rule 4) | Total credit balance excluding mortgage; provisional (FDL §5.5). |
| `num_collections_last_12m` | numeric | excluded (Rule 4) | Collections in last 12 months; provisional (FDL §5.5). |
| `num_historical_failed_to_pay` | numeric | excluded (Rule 4) | Derogatory public records; provisional (FDL §5.5). |
| `months_since_90d_late` | numeric | excluded (Rule 1) | Months since 90-days-late; post-origination (DS §5). |
| `current_accounts_delinq` | numeric | excluded (Rule 4) | Currently delinquent accounts; provisional (FDL §5.5). |
| `total_collection_amount_ever` | numeric | excluded (Rule 4) | Total collection amount; provisional (FDL §5.5). |
| `current_installment_accounts` | numeric | excluded (Rule 4) | Installment accounts; provisional (FDL §5.5). |
| `accounts_opened_24m` | numeric | excluded (Rule 4) | New lines in last 24 months; provisional (FDL §5.5). |
| `months_since_last_credit_inquiry` | numeric | excluded (Rule 4) | Months since last inquiry; provisional (FDL §5.5). |
| `num_satisfactory_accounts` | numeric | excluded (Rule 4) | Satisfactory accounts; provisional (FDL §5.5). |
| `num_accounts_120d_past_due` | numeric | excluded (Rule 4) | Accounts 120d past due; provisional (FDL §5.5). |
| `num_accounts_30d_past_due` | numeric | excluded (Rule 4) | Accounts 30d past due; provisional (FDL §5.5). |
| `num_active_debit_accounts` | numeric | excluded (Rule 4) | Active bank cards; provisional (FDL §5.5). |
| `total_debit_limit` | numeric | excluded (Rule 4) | Total bank-card limits; provisional (FDL §5.5). |
| `num_total_cc_accounts` | numeric | excluded (Rule 4) | Total credit-card accounts; provisional (FDL §5.5). |
| `num_open_cc_accounts` | numeric | excluded (Rule 4) | Open credit-card accounts; provisional (FDL §5.5). |
| `num_cc_carrying_balance` | numeric | excluded (Rule 4) | Cards carrying a balance; provisional (FDL §5.5). |
| `num_mort_accounts` | numeric | excluded (Rule 4) | Mortgage accounts; provisional (FDL §5.5). |
| `account_never_delinq_percent` | numeric | excluded (Rule 4) | Percent never delinquent; provisional (FDL §5.5). |
| `tax_liens` | numeric | excluded (Rule 4) | Tax liens; provisional (FDL §5.5). |
| `public_record_bankrupt` | numeric | excluded (Rule 4) | Bankruptcies; provisional (FDL §5.5). |
| `loan_purpose` | string | feature | Stated purpose (e.g. Debt Consolidation) [citation:2]; not in FDL §5.1 as a core factor — record its decision. |
| `application_type` | string | feature | `individual` or `joint`; record decision. |
| `loan_amount` | numeric | feature | Amount borrowed; core factor (FDL §2.3). |
| `term` | numeric | feature | 36 or 60 months; core factor (FDL §2.3). |
| `interest_rate` | numeric | feature | Interest rate as percentage [citation:2]; core factor (FDL §2.3). |
| `installment` | numeric | feature | Monthly payment; record decision. |
| `grade` | string | feature | Letter grade A–G; core factor; proxy note (FDL §4). |
| `sub_grade` | string | feature | Finer grade (e.g. `C3`); proxy note (FDL §4). |
| `issue_month` | string | excluded (leakage, §5) | Origination month; Jan–Mar 2018 [citation:2]. |
| `loan_status` | string | **target** | Maps to binary target per §3; observed values include `Current`, `Fully Paid`, `Late (16-30 days)`, `Late (31-120 days)`, `In Grace Period`, `Charged Off` [citation:2]. |
| `initial_listing_status` | string | excluded (Rule 2) | Listing status; non-modelable administrative field. |
| `disbursement_method` | string | excluded (Rule 2) | Disbursement method; non-modelable administrative field. |
| `balance` | numeric | excluded (Rule 1) | Current balance; post-origination (DS §5). |
| `paid_total` | numeric | excluded (Rule 1) | Total paid; post-origination (DS §5). |
| `paid_principal` | numeric | excluded (Rule 1) | Principal paid; post-origination (DS §5). |
| `paid_interest` | numeric | excluded (Rule 1) | Interest paid; post-origination (DS §5). |
| `paid_late_fees` | numeric | excluded (Rule 1) | Late fees paid; post-origination (DS §5). |

**Count check:** 55 rows above, matching the documented 55 variables [citation:1][citation:3]. If your file has 56 columns (some distributions add a synthetic `loan_id` [citation:2]), add that row with role `identifier` and update the count check. The §2 set-equality assertion is the enforcement; this table is its ground truth.

## Appendix B — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- §1's hash + version + date is the provenance lesson: a hash identifies the file, not the vintage. Both are required for a reviewer to check "is this the data the analysis claims."
- §2's schema table plus the load-time enforcement is the lesson that a specification is not complete until it says what will be checked, and what happens on failure. v2.1 adds the set-equality form: check the *set*, not just a count.
- §6's limitation table is the positive contrast to v1.2's undefined L-codes. A limitation cited but not defined is false rigor. v2.1's L4 is the snapshot-horizon lesson: a Q1 2018 extract with nearly all `Current` loans is a different data-generating process from a resolved book, and the specification must say so.
- §4's split specification is the consistency lesson: the data spec and the methodology doc must agree on whether the split is stratified. Trace one decision across documents.
- §5's tense is the same lesson as the PDR's "Selected?" column: a specification says what will be done. v2.1 also shows the correction lesson: the v2.0 leakage list named columns that are not in this extract. A leakage list inherited from a different schema is not a leakage list.
- §7's missingness table is the exercise the v1.2 document could not support: fill it in from the file, then decide which columns survive the threshold rule. v2.1 pre-registers the 50% threshold and the train-only imputation rule; the measured cells are data properties, not criteria.

## Appendix C — Revision log

| Version | Change |
|---|---|
| 1.0 | Initial draft. |
| 1.2 | Added provenance, target mapping, split, leakage list. |
| 2.0 | Added §2 schema and Appendix A placeholder; added §7 missingness with pre-registered handling; added version/date to §1; defined limitations L1–L3; rewrote §4 as stratified 80/20; fixed past-tense leakage rules; removed measured class balance. |
| 2.1 | **(a)** §1: version set to `openintro` v2.4.0 (2022-09-01) [citation:1] with a confirm-on-load instruction; release date flagged `[FILL]`; licence set to CC BY-SA per the OpenIntro extract [citation:2]. **(b)** §2: added the schema **set-equality** sentence (`set(Appendix A) == set(df.columns)` + role match). **(c)** §4: seed citation changed to **LC-A06-PS §6.2** (sole owner); split-exception rationale now cites the three-month `issue_month` window [citation:2]. **(d)** §5: **leakage list corrected to the OpenIntro extract's actual post-origination fields** (`balance`, `paid_*`) and the v2.0 list's non-existent columns (`total_pymnt`, `last_*`, etc.) explicitly retired; added the note explaining the inheritance defect. **(e)** §6: **L4 filled** as the snapshot-horizon limitation (Q1 2018, nearly all `Current`) [citation:2]. **(f)** §7: **threshold fixed at 50%** (owned here; FDL Rule 3 must match), **train-only imputation rule** added, and the profile template populated with the known `emp_length` ≈8% [citation:2] and the joint-field high-missingness rows; remaining cells flagged `[FILL]` as data properties. **(g)** Appendix A: **full 55-column list populated with types, roles, and descriptions** from the OpenIntro schema [citation:1][citation:3]; role for every column aligned to DS §5 / FDL §5; `region` explicitly excluded from model features; count check and 56-column (`loan_id`) contingency added. **(h)** Appendix B: added the set-equality, snapshot-horizon, and inherited-leakage-list teaching notes. |
