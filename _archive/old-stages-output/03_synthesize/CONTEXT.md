# Stage 03 Synthesize - CONTEXT Contract

## Purpose

Define inputs, jobs, outputs, and checks for the synthesis stage of the ICM pipeline.

## Inputs

- Analysis results from stage 02: analysis-results/, method-extraction.md, benchmark-summary.json
- Original paper draft (paper/jetson-tev-cluster-whitepaper.tex)
- Technical documentation (docs/* including EXPERIMENTS-AND-USE-CASES.md)
- Existing slides/slides.tex for presentation alignment
- Figures from stage 02 analysis plots/

## Jobs

1. **Narrative Integration**: Merge empirical results with theoretical framework in LaTeX
2. **Figure Construction**: Generate/reproduce plots using pgfplots definitions and CSV data
3. **Table Formatting**: Create booktabs-style tables from analysis outputs (avoid floating point in headers)
4. **Cross-Reference Validation**: Ensure consistent terminology, figure/table numbering, citation keys
5. **Slide Deck Update**: Integrate new findings into presentation slides where relevant

## Outputs

Deliverables written to `output/` directory:

- **synthesized-paper.tex**: Integrated LaTeX source with embedded figures and tables
- **figures/**: High-quality PNG/TikZ figure set (150 DPI minimum) mapped to paper references
- **tables/**: booktabs-formatted table definitions in .latex format
- **cross-reference-map.json**: Document linking validation (all refs resolve correctly)
- **slides-v*.tex**: Updated presentation source if modifications made

## Checks (4-Gate System)

### Gate 03.1: Compilation Success
**Check**: LaTeX compiles without errors or critical warnings  
**Method**: Run `pdflatex -interaction=nonstopmode synthesized-paper.tex`
**Pass Criteria**: Zero errors, <5 acceptable warnings (documented otherwise)  

### Gate 03.2: Cross-Reference Integrity
**Check**: All internal refs (\ref{}, \label{}, \cite{}) resolve  
**Method**: Parse .aux files post-compilation; flag undefined references
**Pass Criteria**: 100% reference resolution, zero orphaned labels  

### Gate 03.3: Figure/Table Fidelity
**Check**: All figures/tables match source CSV data and paper descriptions  
**Method**: Sample spot-checks comparing plot values to original CSV rows
**Pass Criteria**: 100% data fidelity (within display precision)  

## Constraints

- **Preserve Source Equations**: Never alter original mathematical notation or variable definitions
- **LaTeX Style Compliance**: Follow n0ctilucent/latex-tips conventions and CU Denver formatting standards
- **No Hardcoding**: Figures must bind to CSV data, not hardcoded values
- **Accessibility**: Generate alt-text for all figures (file in figures-alt-text/)

## Word Count Limit

Paper narrative sections: maximum 500 words per subsection unless explicitly multi-section

## Confidence Requirements

- Technical accuracy: 98%+ verified against source equations
- Narrative coherence: 95%+ manual review of paragraph transitions
- Figure fidelity: 100% direct CSV binding (no data fabrication)
