# CLAUDE.md — grr-analysis-tool

Gauge R&R (GR&R) analysis following AIAG MSA 4th Edition (crossed Average & Range method), plus an `msa_toolkit` package (ANOVA, capability, SPC control charts). Produces console, PDF, HTML-dashboard, JSON and `TestEvidence` outputs. Context: 21 CFR 820.72. See `README.md`, `README_TOOLKIT.md`, `overview_architecture.md`, `CHANGELOG.md`.

## Claude role
**Maintainer / optional narrator.** The only runtime Claude call is `--explain` (`msa_toolkit/explainer.py`): it turns a GR&R JSON summary into a short plain-English narrative. It is best-effort and never blocks report generation.
- NEVER let the narrative be the verdict. Status (ACCEPTABLE / MARGINAL / UNACCEPTABLE) is computed by `compute_grr`, not by a model.
- NEVER commit secrets. `ANTHROPIC_API_KEY` is read from the environment; `.env*` is gitignored.
- NEVER change existing `grr_tool.py` behaviour when extending: `README_TOOLKIT.md` states every toolkit feature is additive and the PDF output of `--test-evidence` runs is byte-identical.

## Non-negotiable constraints
- `pathlib.Path` for CLI paths. Secrets via the environment (`os.environ.get`, in `explainer.py`).
- AIAG constants (`K1_BY_TRIALS`, `K2_BY_OPERATORS`, `K3_BY_PARTS`, `NDC_MINIMUM = 5`) are pinned by `tests/test_grr_calc.py` against the AIAG MSA 4th Ed. reference study; do not edit them without re-running that test.
- Acceptance bands are %GR&R <= 10 acceptable, 10-30 marginal, > 30 unacceptable, plus ndc >= 5 (README).
- JSON contracts are versioned: `--json` carries `schema_version: 1`; `--test-evidence` output must validate against `schemas/test-evidence.schema.json` (consumed by `traceability-matrix-dhf`; `foremode` reads `metrics.status` and `metrics.ndc` from `--json`). Keep field names stable.
- `TestEvidence` result rule: `pass` needs ACCEPTABLE and ndc >= 5; UNACCEPTABLE is `fail`; everything else `conditional`. The id is `GRR-` plus 12 hex chars of the SHA-256 of the input CSV.
- Pydantic is not used here (dataclasses + JSON Schema file). `num_workers` / multiprocessing does not apply.
- Output is a measurement-system evaluation aid, not a compliance claim.

## Layout
- `grr_tool.py` core tool and CLI (`__version__` 2.0.0): load, compute (crossed, nested, linearity, bias, attribute), PDF, dashboard, JSON, TestEvidence, `--compare`
- `msa_toolkit/` `anova`, `capability`, `control_charts`, `report`, `dashboard`, `grr` (re-export), `explainer`, `__main__` (`python -m msa_toolkit {grr,anova,capability,chart}`); its own `__version__` 0.1.0
- `schemas/test-evidence.schema.json`; `tests/`; `sample_grr*.csv` and committed example PDFs/dashboard; `BRANCHES.md` (example-branch scheme)

## Commands
```
pip install -r requirements.txt pytest pytest-cov jsonschema
pytest --cov=grr_tool --cov=msa_toolkit --cov-report=term     # as in CI
python grr_tool.py --input sample_grr.csv --output grr_report.pdf --dashboard grr_dashboard.html
python grr_tool.py --input sample_grr.csv --json out.json --explain narrative.md
```
CI: `.github/workflows/ci.yml` runs pytest with coverage on Python 3.9, 3.11, 3.12 (ubuntu). No lint job or coverage threshold is configured.

## Conventions
- Dataclasses for results (`GRRResults`, `NestedGRRResults`, `AttributeGRRResults`, `StudySummary`); `matplotlib` for charts, `reportlab` for PDF, hand-built Chart.js HTML for dashboards.
- CSV layout: `Part,Operator,Trial1..TrialN` (2-5 trials, 2-5 operators, 2-10 parts).
- `.gitignore` ignores `*.pdf` and `*.html` except the three named example reports and the example dashboard.
- Note the filename: the existing changelog is uppercase `CHANGELOG.md` (Keep a Changelog); do not add a second `Changelog.md`.
