# 03_synthesize - integrate results into paper and slides

One job: draft or update whitepaper and slide content from verified analysis outputs.

## Inputs

- Working (this run): `../02_analyze/output/statistics.json`
- Working (this run): `../02_analyze/output/analysis-report.md`
- Working (this run): `../../paper/jetson-tev-cluster-whitepaper.tex`
- Working (this run): `../../paper/jetson-tev-cluster-whitepaper.md`
- Working (this run): `../../slides/slides.tex`
- Reference (every run): `../../_shared/paper-standards.md`

Do NOT load: `_archive/`, `01_collect` raw inventories, or `evals/` logs.

## Process

1. If an input is missing or empty, stop and report which.
2. Propose narrative, table, and figure updates aligned with `statistics.json` and bound to `results/*.csv` (no hardcoded metrics).
3. Keep mathematical notation and Markdown/LaTeX parity intact.
4. Write `synthesis-diff.md` and `cross-reference-map.json` to `output/`.

## Outputs

- `synthesis-diff.md` -> `output/`
- `cross-reference-map.json` -> `output/`

## Check

The author reviews `output/synthesis-diff.md` against `output/cross-reference-map.json` and approves changes before editing `paper/` or `slides/` in place.
