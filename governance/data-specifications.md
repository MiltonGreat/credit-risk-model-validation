---
artifact_id: LC-A03-DS
version: 2.0
status: pre-registration
project: Lending Club Consumer Credit Risk Model Validation
document_title: Data Specification
supersedes: DS-001 (see note in §1)
---

# LC-A03-DS — Data Specification

> **What this document is.** This is the pre-registration specification for the data used in the Lending Club validation. It records the data's provenance (source, version, date, hash), its schema, its missingness, its known limitations, and the handling decisions that will be applied to it. It contains no measured results and no findings; those live in the validation report. A data specification is what a reviewer checks execution against — the data is where most failures originate, and it is the part of the analysis the reviewer is least able to check independently.

**Document ID note.** Earlier drafts of the dependent documents (LC-A01-PDR §8, LC-A05-MD §7) refer to "DS-001." That reference is superseded by this document. The dependent documents will be amended to cite **LC-A03-DS** and the section numbers used below.

---

## §1. Provenance

| Element | Value |
|---------|-------|
| Source | Lending Club Loan Data snapshot (`loans_full_schema.csv`) |
| Dataset version | **[TODO: fill in — e.g., release label from the Lending Club archive]** |
| Release / download date | **[TODO: fill in — date the snapshot was retrieved]** |
| File hash | `52872e7d4f8a388b` (immutable file identifier) |
| Format | CSV |
| Records | Exactly 10,000 loan rows — a curated sample of the broader historical Lending Club book |
| Licence | Public dataset; terms permit analytical and model-validation use |
| Access method | Public download from the Lending Club historical data repositories; secured and locked for this project |
| Substitution constraint | No substitution of the data file is permitted. The hash in this table is the enforcement mechanism; a file whose hash does not match is rejected on load. |

The hash identifies the file; the version and date identify the vintage. Both are required: a hash alone does not tell a reviewer whether the underlying book was re-released or the sample redrawn.

---

## §2. Schema

The table lists every column that appears in any handling decision in §3, §4, or §5, plus every column used as a feature, target, identifier, or date. The full column list of `loans_full_schema.csv` is in Appendix A; if a column is absent from both this table and Appendix A, it is not used.

| Column | Type | Role | Description |
|--------|------|------|-------------|
| *(target status column — name as it appears in the file)* | string | target | Loan status; mapped to the binary target per §3. |
| `issue_month` | date/string | date | Origination month. **Excluded** from features (see §5); the only candidate date column, and its exclusion is the reason for the split exception in §4. |
| `total_pymnt` | numeric | excluded | Post-origination payment total (leakage; §5). |
| `total_rec_prncp` | numeric | excluded | Post-origination principal recovered (leakage; §5). |
| `total_rec_int` | numeric | excluded | Post-origination interest recovered (leakage; §5). |
| `total_rec_late_fee` | numeric | excluded | Post-origination late fees (leakage; §5). |
| `recoveries` | numeric | excluded | Post-default recoveries (leakage; §5). |
| `collection_recovery_fee` | numeric | excluded | Post-default collection fees (leakage; §5). |
| `last_pymnt_d` | date/string | excluded | Date of last payment — post-origination observation (leakage; §5). |
| `last_pymnt_amnt` | numeric | excluded | Amount of last payment — post-origination observation (leakage; §5). |
| `last_credit_pull_d` | date/string | excluded | Date of last credit pull — post-origination observation (leakage; §5). |
| `last_fico_range_high` | numeric | excluded | Last FICO range high — post-origination observation (leakage; §5). |
| `last_fico_range_low` | numeric | excluded | Last FICO range low — post-origination observation (leakage; §5). |
| *(remaining feature columns)* | various | feature | Enumerated in Appendix A with type and one-line description. |

**Schema enforcement.** On load, the first notebook in the chain asserts (a) the file hash matches §1, (b) the row count is exactly 10,000, and (c) the column set matches the schema above and Appendix A. A failure at any of these three checks halts the chain; the data is not processed.

---

## §3. Population, unit of analysis, and target mapping

- **Population.** U.S. consumer loan applicants who were approved and funded by Lending Club in the observed sample window.
- **Unit of analysis.** One loan (one borrower–loan pair). A borrower with multiple loans contributes multiple rows.
- **Selection and coverage.** The 10,000-row file is the authoritative sample for this validation. Its exact historical draw mechanism is undocumented in the public release; this is a known limitation (**L2**, §6) regarding population representativeness.
- **Exclusions at source.** Applications that were declined, withdrawn, or never funded are absent from the dataset. The analysis is therefore conditional on prior credit approval. This is an inherent selection bias and a known limitation (**L1**, §6) of using the Lending Club public sample as a credit proxy.

**Target mapping** (per LC-A01-PDR §5; the definition lives in the PDR, the data-side mechanics live here):

| Status | Class |
|--------|-------|
| Charged Off, Late (31–120), In Grace Period, Late (16–30) | 1 — default |
| Fully Paid, Current | 0 — performing |
| Anything else | Excluded from training and evaluation |

**Target mechanics.** The mapping is applied by exact string match on the status column after trimming surrounding whitespace. A status string that appears in the data but is not listed in either of the first two rows above is treated as "Anything else" and excluded; the count of such rows is logged by the notebook and reported in the validation report (it is an analysis result, not a data property, and is not stated here).

**Class balance.** The target is severely imbalanced (the default class is a small minority of the sample). The measured rate is a data property and is not stated in this pre-registration document; it is recorded in the validation report. Evaluation therefore uses precision/recall and PR-AUC rather than accuracy (LC-A05-MD §3). The PDR §5 states the class-balance definition and the evaluation consequence; this document does not restate the measured value.

---

## §4. Split

**Split specification.** Random **stratified** 80/20 train/held-out split, stratified on the target, `random_state = 42`. The split is made **after** the target filter in §3 and **before** any fitting. (This matches LC-A05-MD §7 step 3; the two documents must not diverge on whether the split is stratified.)

**Seed.** `RANDOM_STATE = 42` (AS-001 §8). Changing the seed invalidates all reproducibility claims.

**Rationale and scope limitation.** Time-based out-of-time (OOT) validation would be the prescribed split for time-ordered data. It is excluded because the `issue_month` column is removed during leakage elimination (§5), leaving no usable date column. Model generalization is therefore tested via a random stratified hold-out rather than vintage time splits. This carries a formal model-risk limitation regarding economic-cycle stability, recorded as **L3** (§6) and tracked as a planned open item in MAP-RP-001.

---

## §5. Leakage exclusions (handling decisions)

The following columns will be excluded from every feature set in every notebook. Exclusion is a specification, not an execution event: the rule applies in all notebooks, including any re-run.

**Post-origination payment and recovery fields.** These are observable only after origination or after default resolution; including them would inflate performance artificially and invalidate the prioritization use case.

- `total_pymnt`, `total_rec_prncp`, `total_rec_int`, `total_rec_late_fee`, `recoveries`, `collection_recovery_fee`

**Post-origination observation fields.** These are updated after origination by the servicer and therefore carry hindsight information; they are not application-time features.

- `last_pymnt_d`, `last_pymnt_amnt`, `last_credit_pull_d`, `last_fico_range_high`, `last_fico_range_low`

**Temporal / identification fields.** `issue_month` is removed to eliminate structural leakage. Its removal is also the reason for the split exception in §4; the two consequences are recorded together there and here so that a reviewer sees the link.

- `issue_month`

**Rationale (all groups).** These fields are only observable post-origination or post-default resolution. Including them would artificially inflate model performance and invalidate the prioritization use case.

---

## §6. Known limitations

Each limitation is stated here, defined, and given an impact and a downstream consequence. L-codes are used by the dependent documents; a code that does not appear in this table is a defect in the dependent document.

| ID | Limitation | Impact | Downstream consequence |
|----|-----------|--------|------------------------|
| L1 | Data is conditional on prior credit approval (declined, withdrawn, and unfunded applications are absent). | Inherent selection bias; the model is valid only for the approved-and-funded population. | Residual population risk accepted for this engagement; noted in the validation report. |
| L2 | The historical draw mechanism of the 10,000-row sample is undocumented in the public release. | Representativeness of the broader Lending Club book is unknown. | Residual population risk accepted; noted in the validation report. |
| L3 | No usable date column remains after leakage removal, so time-based OOT validation is excluded. | Model performance cannot be verified against economic-cycle shifts; PSI cannot be computed. | Formal temporal model-risk limitation in the validation report; planned open item in MAP-RP-001. |
| L4 | **[TODO: fill in if additional known data limitations exist — e.g., geographic coverage, vintage concentration, status-string ambiguity]** | — | — |

---

## §7. Missingness

**[TODO: fill in with the missingness profile before commit.]** The table below is the required form. The measured counts and percentages are data properties and are filled in once from the file; the *handling rules* are the pre-registered decisions and are fixed here.

| Column group | Missing count | Missing % | Planned handling |
|--------------|---------------|-----------|------------------|
| *(per column or per group, as appropriate)* | — | — | — |

**Handling rules (pre-registered).**

- A column with a missing rate above the threshold stated here will be **dropped** from the feature set; the threshold is **[TODO: fill in — e.g., 40%]**. The drop is logged by the notebook and reported in the validation report.
- A column below the threshold will be handled by one of: (a) drop rows with missing values, (b) impute with a fixed strategy stated here, or (c) flag-and-impute (add a missing-indicator column and impute). The per-column choice is recorded in the table above.
- No imputation is performed on the target column; rows with a missing or unmapped target status are excluded per §3.
- Missingness is **not** used as a leakage vector: `last_*` columns are excluded entirely (§5) rather than imputed.

---

## Appendix A — Full column list

**[TODO: fill in from `loans_full_schema.csv`.]** For each column: name, type, role (feature / target / excluded / identifier / date), and a one-line description. This appendix is what makes the schema check in §2 complete; a reviewer should be able to diff it against the file header.

## Appendix B — Teaching notes

*(Commentary for instructional use; not part of the formal record.)*

- **§1's hash + version + date** is the provenance lesson: a hash identifies the file, not the vintage. Both are required for a reviewer to check "is this the data the analysis claims."
- **§2's schema table plus the load-time enforcement** is the lesson that a specification is not complete until it says *what will be checked, and what happens on failure*.
- **§6's limitation table** is the positive contrast to v1.2's undefined L-codes. A limitation cited but not defined is false rigor; a limitation defined with an impact and a downstream consequence is checkable.
- **§4's split specification** is the consistency lesson: the data spec and the methodology doc must agree on whether the split is stratified. Trace one decision across documents.
- **§5's tense** is the same lesson as the PDR's "Selected?" column and the MD's "as executed": a specification says what *will* be done. Have students find every past-tense verb in the v1.2 original.
- **§7's missingness table** is the exercise the v1.2 document could not support: have students fill it in from the file, then decide which columns survive the threshold rule and which do not.

## Appendix C — Revision log

| Version | Change |
|---------|--------|
| 1.0 | Initial draft. |
| 1.2 | Added provenance, target mapping, split, leakage list. |
| 2.0 | Added the schema section (§2) and Appendix A placeholder; added the missingness section (§7) with pre-registered handling rules; added version and date to provenance (§1) alongside the hash; replaced undefined L6/L8 citations with a defined limitations table (§6, L1–L3); rewrote §4 to specify a **stratified** 80/20 split matching LC-A05-MD §7 step 3; fixed past-tense leakage exclusions to forward-looking rules (§5); split the leakage list into payment/recovery, post-origination observation, and temporal groups (§5); removed the measured class-balance value from the pre-registration, deferring it to the validation report (§3); added schema enforcement on load (§2); resolved the DS-001 orphaned reference with a document-ID note at the top; moved teaching notes to Appendix B. **Placeholders remain in §1 (version, date), §6 (L4 if needed), §7 (missingness profile and threshold), and Appendix A (full column list); these must be filled before commit.** |
