# 01_collect - inventory repository artifacts and metadata

One job: scan repository files, citation metadata, and build configuration into a clean inventory.

## Inputs

- Working (this run): `../../llms.txt`
- Working (this run): `../../CITATION.cff`
- Working (this run): `../../.zenodo.json`
- Working (this run): `../../configure.ac`
- Working (this run): `../../Makefile.am`
- Reference (every run): `../../_shared/paper-standards.md`

Do NOT load: `paper/` PDFs, `slides/` PDFs, `_archive/`, or raw CSV rows in `results/`.

## Process

1. If any listed input is missing or empty, stop and report which path failed.
2. Inventory tracked and working files across `paper/`, `slides/`, `results/`, `evals/`, `docs/`, `examples/`, and `images/`.
3. Parse `CITATION.cff`, `.zenodo.json`, and `paper/mybib.bib` keys for metadata completeness.
4. Write `inventory.json` and a concise `collection-report.md` (under 500 words) to `output/`.

## Outputs

- `inventory.json` -> `output/`
- `collection-report.md` -> `output/`

## Check

Run `python3 _tools/links.py` from the workspace root and verify every file listed in `output/inventory.json` exists on disk with zero broken symlinks; write `output/check.md` with first line `pass` or `fail: <why>`.
