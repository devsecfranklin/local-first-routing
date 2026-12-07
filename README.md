# Local-First Routing: Edge-Accelerated Heuristic Triage (Project Tev)

Paired A/B evaluation comparing **WITH `tev1:0.8b`** (System 1 edge gating on 4× NVIDIA Jetson Nano 2GB nodes `node900`–`node903`) vs. **WITHOUT `tev1`** (System 2 workstation or cloud models alone). See [llms.txt](llms.txt) for the full machine-readable artifact index and [AGENTS.md](AGENTS.md) for the ICM pipeline entry point.

## Project Structure

```text
local-first-routing/
├── AGENTS.md              # ICM L0 entry & routing table
├── CONTEXT.md             # ICM L1 pipeline overview
├── _shared/               # Stable research & LaTeX standards (factory)
├── _tools/                # ICM link & index validators (links.py, index.py)
├── stages/                # 5-stage ICM pipeline (01_collect .. 05_publish)
├── paper/                 # LaTeX whitepaper & BibTeX (Autotools)
├── slides/                # Beamer presentation deck (Autotools)
├── results/               # Empirical CSV datasets (N=60, 4-backend comparison)
├── evals/                 # Evaluation datasets & scripts
├── docs/                  # Experimental roadmap & technical guides
├── examples/              # Sanitized runnable reference implementations
├── images/                # Figures and media
├── CITATION.cff           # Citation metadata
└── .zenodo.json           # Zenodo DOI archival config
```

## ICM Pipeline Overview

| Stage | Contract | Purpose |
| --- | --- | --- |
| 01 Collect | [stages/01_collect/CONTEXT.md](stages/01_collect/CONTEXT.md) | Inventory repository files, metadata, and build config |
| 02 Analyze | [stages/02_analyze/CONTEXT.md](stages/02_analyze/CONTEXT.md) | Statistical analysis of `results/*.csv` and `evals/` |
| 03 Synthesize | [stages/03_synthesize/CONTEXT.md](stages/03_synthesize/CONTEXT.md) | Integrate results into `paper/` and `slides/` |
| 04 Review | [stages/04_review/CONTEXT.md](stages/04_review/CONTEXT.md) | Validate LaTeX build, citations, and AI disclosures |
| 05 Publish | [stages/05_publish/CONTEXT.md](stages/05_publish/CONTEXT.md) | Tag release, checksums, and Zenodo/DOI deposit |

## Lead Researcher

**Franklin E. Diaz** — ORCID: [0000-0003-4586-8500](https://orcid.org/0000-0003-4586-8500)  
University of Colorado Denver (Business School — Information Systems) / Bitsmasher Lab

## Citations & License

See [CITATION.cff](CITATION.cff) for citation metadata.  
[![DOI](https://zenodo.org/badge/721994475.svg)](https://doi.org/10.5281/zenodo.1613936)  
White paper, slides, and datasets are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); reference code and evaluation scripts are distributed under the [MIT License](LICENSE).
