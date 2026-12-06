# Stage 01 Collect - Collection Report

- **Date:** 2026-12-05
- **Project:** Local-First Routing (Project Tev)
- **Inventory artifact:** [inventory.json](inventory.json)

## File Counts by Category

| Category | Files | Notes |
| --- | ---: | --- |
| `paper/` | 15 | `.tex`, `.md`, `.bib`, `.pdf`, and LaTeX build artifacts |
| `slides/` | 7 | Beamer `.tex`, `preamble.tex`, `compile.sh`, `.pdf`, build files |
| `results/` | 3 | `task_completion_times.csv`, `backend_comparison.csv`, `README.md` |
| `evals/` | 10 | Datasets, scripts, and pilot JSON summaries |
| `docs/` | 12 | Experimental roadmap (`EXPERIMENTS-AND-USE-CASES.md`) & media drafts |
| `examples/` | 18 | Sanitized runnable reference implementations |
| `images/` | 1 | `ucd-wide.jpg` |

## Metadata & Build System

- **BibTeX (`paper/mybib.bib`):** 6 keys (`atnagulov2026openclaw`, `delaunay2026systemone`, `elmghari2026jev`, `together2026tev1`, `wang2026temporal`, `geminiteam2023gemini`).
- **Citation & Archival:** `CITATION.cff` (`v1.3-empirical`) and `.zenodo.json` parsed cleanly.
- **Build System:** GNU Autotools (`configure.ac`, `Makefile.am`, `bootstrap.sh`) with `PAPER_MD = paper/jetson-tev-cluster-whitepaper.md` and `BIB_SRC = paper/mybib.bib`.
