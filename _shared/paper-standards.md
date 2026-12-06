# Paper & Research Standards (Factory Reference)

Stable rules that apply across pipeline stages. Do not duplicate these inside stage `CONTEXT.md` files.

## Source & Data Integrity

- **Preserve raw artifacts:** Never modify raw CSVs in `results/` or `evals/`, or existing LaTeX/Markdown sources without explicit stage output separation.
- **No data fabrication:** Plots and tables must bind directly to `results/*.csv` (e.g., `pgfplots` reading `../results/task_completion_times.csv`). Never hardcode summary numbers that disagree with CSVs.
- **Verbatim paths:** Record exact repository-relative paths.

## Statistical & Citation Rules

- Report sample sizes, confidence intervals (95% CI where applicable), and $p < 0.05$ thresholds explicitly.
- Preserve existing mathematical notation and variable definitions ($T_{\text{with}} = T_1 + (1-d)T_2 < T_2 \iff d > T_1/T_2$).
- All BibTeX entries in `paper/mybib.bib` must resolve to real DOIs, URLs, or verified preprints; never fabricate citations.

## Formatting & Compilation

- **LaTeX:** Zero `--shell-escape`, zero compilation errors, and `<5` documented warnings (`make check-log` and `make sanitize-check` must pass).
- **Summaries:** Keep narrative stage summaries concise (under ~500 words per section; binary PDFs/images and code exempt).
- **Disclosures & Attribution:** Preserve AI method disclosures, CC BY 4.0 license terms, ORCID (`0000-0003-4586-8500`), and CU Denver / Bitsmasher Lab affiliation.
