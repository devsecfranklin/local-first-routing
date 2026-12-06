# 04_review - validate LaTeX build, citations, and disclosures

One job: verify clean Autotools compilation, BibTeX resolution, and AI disclosure compliance.

## Inputs

- Working (this run): `../03_synthesize/output/synthesis-diff.md`
- Working (this run): `../../paper/jetson-tev-cluster-whitepaper.tex`
- Working (this run): `../../paper/mybib.bib`
- Working (this run): `../../slides/slides.tex`
- Reference (every run): `../../_shared/paper-standards.md`

Do NOT load: `_archive/`, `stages/01_collect/`, or `stages/02_analyze/`.

## Process

1. If an input is missing or empty, stop and report which.
2. From the workspace root, run `make check-log` and `make sanitize-check`.
3. Verify all BibTeX keys in `paper/mybib.bib` resolve and AI method disclosures are present.
4. Write `review-report.md` (with critical/warning/info severity) to `output/` without modifying source `.tex` files.

## Outputs

- `review-report.md` -> `output/`

## Check

Confirm `make check-log` and `make sanitize-check` exit 0 with zero LaTeX errors and `<5` warnings; write `output/check.md` with first line `pass` or `fail: <why>`.
