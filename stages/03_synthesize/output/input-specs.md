# Stage 03 Synthesize - Input Specifications

## Purpose
Define synthesis objectives for integrating analysis findings into cohesive narrative.

## Expected Inputs
- Analysis results from stage 02 (analysis-results/, method-extraction.md, benchmark-summary.json)
- Original paper draft (paper/jetson-tev-cluster-whitepaper.tex)
- Technical documentation (docs/*)
- Existing slides/slides.tex for presentation alignment

## Synthesis Jobs
1. **Narrative Integration**: Merge empirical results with theoretical framework
2. **Figure Construction**: Generate/reproduce plots using pgfplots and CSV data
3. **Table Formatting**: Create booktabs-style tables from analysis outputs
4. **Cross-Reference Validation**: Ensure consistent terminology and citations

## Output Deliverables
- `synthesized-paper.tex`: Integrated LaTeX source with figures/tables
- `figures/`: High-quality PNG/TikZ figure set
- `cross-reference-map.json`: Document linking validation report

## Confidence Requirements
- Technical accuracy: 98%+ (verified against source equations)
- Narrative coherence: 95%+ (manual review of transitions)
- Figure fidelity: 100% (direct CSV binding)
