# Changelog

All notebook versions are recorded here. The version of each notebook is
carried on every artifact it produces (`notebook_version` column / field).
The artifact revision logs (in the specification documents) record
specification changes; this file records **notebook** changes.

## [v3.1] — 2026-12-03

### NB03 v3.1
- SHAP normalisation fix: `(n, f, 2)` array from `TreeExplainer.shap_values`
  is now sliced to `(n, f)` before correlation.
- `F-03.07` added: "No model meets all pre-registered criteria."
- `F-03.08` added: SHAP failure is a HIGH finding (not a silent "not evaluated").
- `performance_summary_v2.json` carries `fairness_calibration_summary` for NB04.

### NB05 v3.1
- Loader adapted to the German-named, comma-separated variant of German Credit
  (`buerge` spelling, `famges` 1/2/3/4 codes, `kredit` 0/1 target).
- Option C framing: fairness **profile** comparison, not mitigation transfer.
- `delta_DI` rule: `|delta| < 0.10 → SMALL_DIRECTIONAL`, else `LARGE_DIRECTIONAL`.

## [v3.0] — 2026-12-02

### NB01 v3.0
- Leakage is two artifacts: `leakage_findings.csv` (DS §5 set) and
  `leakage_scan_findings.csv` (diagnostic).
- Schema set-equality assertion at load (DS §2).
- True WOE-based IV replaces the `|corr| * 0.3` heuristic (FDL §2.2 Rule 4).
- Missingness exclusion threshold 50% (DS §7); 20% is diagnostic only.
- Finding IDs renumbered to `F-01.XX`.

### NB02 v3.0
- Set-equality reconciliation against `leakage_findings.csv`.
- `_hl_assess` rewritten; the bogus `e < len(obs)` guard removed.
- `grade_sensitivity.csv` emitted (FDL v2.3 §4, MD v2.2 §2).
- Precision finding downgraded to a diagnostic note (DCR v3.2 §3.1).
- `does_not_contain` field asserted at runtime (PS v1.1 §4.2).

### NB03 v3.0
- Component provenance: keys exactly `{Performance, Stability, Calibration,
  Fairness, Leakage}` (DCR §3.6).
- KS two tiers applied (PDR v2.1 §6); Option A for below-floor (1 pt).
- Fairness reference group = highest selection rate (MD v2.2 §8).
- DI severity bands (MODERATE/SEVERE) both block (DCR v3.2 §3.3).
- PSI not assessable (DS §6 L3); 0 pts, no penalty.

### NB04 v3.0
- Verdict inheritance: equality assertion, no re-derivation.
- `F-03.07` recorded as an OSFI E-23 gap.
- SHAP reversal recorded as an OPEN condition.
- Fairness residual-risk note (36 defaults across 2,000 rows).

## [v2.1] — 2026-11-18

- Initial pipeline (NB01–NB05 v2.1). Earlier run: AUC 0.631, DI 0.5414
  SEVERE, risk score 6/10 REJECT, 11 validation findings.
