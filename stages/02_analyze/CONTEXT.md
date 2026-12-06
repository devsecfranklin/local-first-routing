# 02_analyze - compute benchmark statistics and correlations

One job: run statistical analysis on empirical CSVs and audit evaluation scripts.

## Inputs

- Working (this run): `../01_collect/output/inventory.json`
- Working (this run): `../../results/task_completion_times.csv`
- Working (this run): `../../results/backend_comparison.csv`
- Working (this run): `../../results/README.md`
- Reference (every run): `../../_shared/paper-standards.md`

Do NOT load: `_archive/`, compiled PDFs, or `slides/`.

## Process

1. If an input is missing or empty, stop and report which.
2. Compute descriptive statistics, confidence intervals (95% CI), and paired comparisons from `results/*.csv` without modifying source CSVs.
3. Audit scripts under `evals/` for determinism and reproducibility.
4. Write `statistics.json` and `analysis-report.md` (under 500 words per section) to `output/`.

## Outputs

- `statistics.json` -> `output/`
- `analysis-report.md` -> `output/`

## Check

A script or reviewer verifies every number in `output/statistics.json` and `output/analysis-report.md` against `../../results/*.csv` with 100% CSV fidelity; write `output/check.md` with first line `pass` or `fail: <why>`.
