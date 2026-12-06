# Stage 05 Publish - Publication Record

- **Date:** 2026-12-05
- **Checksums:** [archive-checksums.json](archive-checksums.json)
- **Distribution Links:** [distribution-links.json](distribution-links.json)

## Readiness Checklist

- Stage 04 (`04_review`) passed (`make check-log` and `make sanitize-check` exited `0`; AI disclosure verified in `paper/jetson-tev-cluster-whitepaper.tex`).
- Release artifacts verified on disk with SHA-256 digests recorded in `archive-checksums.json`:
  - `paper/jetson-tev-cluster-whitepaper.pdf` and `paper/jetson-tev-cluster-whitepaper.md`
  - `slides/slides.pdf`
  - `results/task_completion_times.csv` and `results/backend_comparison.csv`
  - `CITATION.cff` and `.zenodo.json`

## Pending Author Sign-Off

Confirm `archive-checksums.json`, `CITATION.cff` (`v1.3.1`), and the release git tag (`v1.3.1`) before pushing a release tag or minting a new Zenodo DOI.
