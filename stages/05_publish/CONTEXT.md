# 05_publish - tag release, checksums, and DOI deposit

One job: package verified artifacts, verify git tag integrity, and record publication links.

## Inputs

- Working (this run): `../04_review/output/review-report.md`
- Working (this run): `../04_review/output/check.md`
- Working (this run): `../../CITATION.cff`
- Working (this run): `../../.zenodo.json`
- Reference (every run): `../../_shared/paper-standards.md`

Do NOT load: `_archive/` or intermediate drafts from stages `01`–`03`.

## Process

1. Stop if `../04_review/output/check.md` does not start with `pass`.
2. Verify `paper/jetson-tev-cluster-whitepaper.pdf` and `slides/slides.pdf` match the approved review build.
3. Generate SHA256 checksums (`archive-checksums.json`) and draft release/Zenodo metadata (`publication-record.md`).
4. Prepare distribution links (`distribution-links.json`) for GitHub Release and Zenodo DOI deposit.

## Outputs

- `archive-checksums.json` -> `output/`
- `publication-record.md` -> `output/`
- `distribution-links.json` -> `output/`

## Check

The author confirms `output/archive-checksums.json`, `CITATION.cff`, and the git tag match before pushing the release or minting the DOI.
