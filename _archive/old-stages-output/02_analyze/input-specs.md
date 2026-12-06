# Stage 02 Analyze - Input Specifications

## Purpose
Define analysis objectives, methods, and data requirements for empirical evaluation.

## Expected Inputs
- Collected artifacts from stage 01 (inventory.json, metadata-extracted/, collection-report.md)
- Existing benchmark datasets (evals/datasets/*)
- Script suites (evals/scripts/*)
- CSV result files (results/*)
- Paper content for method documentation (paper/jetson-tev-cluster-whitepaper.tex, paper/mybib.bib)

## Analysis Jobs
1. **Benchmark Analysis**: Parse CSV results, compute statistics (mean, std, p-values)
2. **Method Extraction**: Document algorithms and evaluation metrics from paper/source code
3. **Script Review**: Audit evals/scripts/* for reproducibility and safety
4. **Performance Correlation**: Cross-reference task completion times with backend comparisons

## Output Deliverables
- `analysis-results/`: Statistical outputs and visualizations
- `method-extraction.md`: Documented evaluation methods
- `benchmark-summary.json`: Aggregated metrics by benchmark type

## Confidence Requirements
- Statistical claims: 95% CI, p<0.05 threshold noted
- Source code analysis: 98%+ (completeness of review)
- Performance data integrity: 100% (direct CSV parsing)
