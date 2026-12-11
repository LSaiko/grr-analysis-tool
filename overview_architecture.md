# Architecture overview — grr-analysis-tool

## Purpose
Evaluate a measurement system with the AIAG MSA 4th Edition GR&R method and emit audit-ready outputs: how much of total variation is equipment (EV, repeatability), appraiser (AV, reproducibility) and part (PV), combined into %GR&R and ndc. Medical-device framing is 21 CFR 820.72 (inspection, measuring and test equipment); README also gives example studies for other industries.

## Module map
| Path | Role |
|---|---|
| `grr_tool.py` | Single-file core (~2,650 lines): `load_data`, `compute_grr`, `compute_nested_grr`, `compute_linearity`, `compute_bias`, `compute_attribute_grr`, `detect_nelson_violations`, `build_pdf_report`, `build_dashboard`, `build_attribute_dashboard`, `build_comparison_report`, `write_json_export*`, `build_test_evidence`, `main` |
| `msa_toolkit/grr.py` | Re-exports the `grr_tool` public API |
| `msa_toolkit/anova.py` | Two-way crossed ANOVA with variance components (scipy optional for p-values) |
| `msa_toolkit/capability.py` | Cp, Cpk, Pp, Ppk, Cpm, PPM, yield |
| `msa_toolkit/control_charts.py` | XbarR, XbarS, IMR, PChart, CChart with Western Electric rules |
| `msa_toolkit/report.py`, `dashboard.py` | Shared ReportLab and Chart.js building blocks |
| `msa_toolkit/explainer.py` | Optional Claude narrative for `--explain` |
| `schemas/test-evidence.schema.json` | Contract for `--test-evidence` |
| `tests/` | pytest suite, one file per area |

## Data flow
```
CSV (Part, Operator, Trial1..N) -> load_data -> MeasurementRecord list
  -> compute_grr: per-operator R-bar/X-bar -> EV = R-bar-bar*K1, AV from X_diff*K2 (EV-corrected),
     GRR = sqrt(EV^2+AV^2), PV = Rp*K3, TV = sqrt(GRR^2+PV^2) -> %contributions, ndc, status
  -> GRRResults -> console report | PDF | HTML dashboard | --json (schema_version 1)
                 | --test-evidence (TestEvidence) | --explain (Claude narrative from the JSON payload)
```
Other `--study-type` values (`nested`, `linearity`, `bias`), `--attribute` (kappa-based agreement) and `--compare` (multi-study PDF) branch inside `main()`.

## Key decisions (from code and history)
- **Reference-pinned maths (2026-09-23, PR #1).** `tests/test_grr_calc.py` checks `compute_grr` against the published AIAG reference study and a hand-calculated 2x2x2 case, plus the K tables re-derived from d2*. The test docstring records a known residual gap from the tool's rounded K constants (e.g. 3.05 vs 3.043).
- **Additive toolkit (2026-05-29).** `msa_toolkit` extends rather than modifies `grr_tool.py`; the package re-exports it.
- **Machine-readable outputs for sibling tools (2026-09).** `--json` was added so a downstream pFMEA generator could read %GRR/ndc/status without parsing PDF/HTML; `foremode` consumes `metrics.status` and `metrics.ndc`. `--test-evidence` emits a `traceability-matrix-dhf` record with a content-derived id so re-runs are idempotent.
- **Conditional result.** MARGINAL, or ACCEPTABLE with ndc < 5, maps to `conditional`, leaving the call to documented engineering judgement.
- **Claude as explainer only (2026-09-13).** The narrative is built from the JSON summary, skipped with a notice if the key or `anthropic` package is missing, and `max_tokens` was later raised (1024) to fix truncation.
- **Branch-per-industry examples** are described in `BRANCHES.md`; only the medical-device examples live on the default branch per that file (README currently shows more; see limitations).

## Constraints
Python >= 3.9 (reportlab 4.x). Required: pandas, numpy, matplotlib, reportlab. Optional: scipy (p-values, PPM), `anthropic` (`--explain`), jsonschema (tests). `grr_tool.py` selects a non-interactive matplotlib backend for headless use. Study size limits: 2-5 trials, 2-5 operators, 2-10 parts.

## Known limitations and open questions
- AIAG average-and-range method with rounded K constants; the ANOVA method lives only in `msa_toolkit`.
- `pyproject.toml` declares `requires-python >= 3.7` and `build-backend = "setuptools.backends.legacy:build"`, which conflicts with the Python 3.9 floor in README/requirements and is not the usual setuptools backend name; packaging/install via `pip install -e .` was not verified here.
- `Changelog.md` has no entries for the `--json`, Kappa dashboard or `--explain` work dated 2026-09-13 (only 2.0.0 and an Unreleased block); `README_TOOLKIT.md` still says Python >= 3.7.
- Test suite could not be executed in the authoring environment (scipy not installed); counts are not stated.
- `BRANCHES.md` lists example branches that were not checked against the remote.

## Regulatory framing (as used in the repo)
21 CFR 820.72 and AIAG MSA 4th Edition are cited in README and module docstrings; no validation or compliance claim is made.
