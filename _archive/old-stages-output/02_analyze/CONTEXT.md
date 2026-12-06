# Stage 02 Analyze - CONTEXT Contract

## Purpose

Define inputs, jobs, outputs, and checks for the analysis stage of the ICM pipeline.

## Inputs

- Collected artifacts from stage 01: inventory.json, metadata-extracted/, collection-report.md
- Existing benchmark datasets (evals/datasets/*)
- Script suites (evals/scripts/*)
- CSV result files (results/task_completion_times.csv, results/backend_comparison.csv)
- Paper content for method documentation (paper/jetson-tev-cluster-whitepaper.tex, paper/mybib.bib)

## Jobs

1. **Benchmark Analysis**: Parse CSV results, compute statistics (mean, std, p-values, confidence intervals)
2. **Method Extraction**: Document algorithms and evaluation metrics from paper/source code comments
3. **Script Review**: Audit evals/scripts/* for reproducibility, safety, and dependency completeness
4. **Performance Correlation**: Cross-reference task completion times with backend comparisons
5. **Statistical Visualization**: Generate plots using existing pgfplots definitions or matplotlib

## Outputs

Deliverables written to `output/` directory:

- **analysis-results/**: Statistical outputs including:
  - `statistics.json`: Descriptive statistics per benchmark
  - `correlations.json`: Cross-variable analysis results
- **method-extraction.md**: Documented evaluation methods with citations
- **benchmark-summary.json**: Aggregated metrics by benchmark type (normalized units)
- **plots/**: Generated visualizations (PNG/PDF formats, 150 DPI minimum)

## Checks (4-Gate System)

### Gate 02.1: Statistical Validity
**Check**: All claims backed by valid statistical tests  
**Method**: Verify sample sizes meet assumptions for chosen tests (t-test, ANOVA, etc.)
**Pass Criteria**: Assumptions documented, alternative tests noted if violated  

### Gate 02.2: Reproducibility Audit
**Check**: Scripts and data pipelines are reproducible  
**Method**: Dry-run `evals/scripts/*` with seed fixes; document environment requirements  
**Pass Criteria**: Zero runtime errors, deterministic outputs with fixed seeds  

### Gate 02.3: Metric Consistency
**Check**: All metrics computed consistently across benchmarks  
**Method**: Cross-check computed values against paper-defined formulas  
**Pass Criteria**: 100% formula alignment, documented deviations  

## Constraints

- **Preserve Raw Data**: Never modify original CSV files in results/ or evals/
- **Transparent Methods**: Document all analysis steps for reproducibility
- **Citation Requirement**: All external methods/libraries must be cited with confidence levels

## Word Count Limit

Method documentation: maximum 500 words per method summary (except code examples)

## Confidence Requirements

- Statistical claims: 95% CI, p<0.05 threshold explicitly noted
- Source code analysis: 98%+ completeness of review
- Performance data integrity: 100% direct CSV parsing fidelity
