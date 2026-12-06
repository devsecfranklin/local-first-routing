# Stage 04 Review - CONTEXT Contract

## Purpose

Define inputs, jobs, outputs, and checks for the review stage of the ICM pipeline.

## Inputs

- Synthesized content from stage 03: synthesized-paper.tex, figures/, tables/, cross-reference-map.json
- Original paper PDF (paper/jetson-tev-cluster-whitepaper.pdf) or v1.3-empirical equivalent
- Peer review checklists and guidelines (docs/* if available)
- University of Colorado Denver formatting standards and disclosure requirements
- AI disclosure policy compliance documents

## Jobs

1. **LaTeX Validation**: Check for warnings/errors using `pdflatex` with full interaction mode
2. **Citation Integrity**: Verify all BibTeX references resolve to valid DOIs/URLs; flag unavailable sources
3. **Figure Quality Audit**: Inspect images at 150 DPI for clarity, resolution, color consistency
4. **Cross-Link Testing**: Ensure all internal PDF links (toc, section refs) work in compiled output
5. **Disclosure Verification**: Confirm AI method disclosure follows n0ctilucent/latex-tips guidelines
6. **Formatting Compliance**: Validate against CU Denver thesis template conventions

## Outputs

Deliverables written to `output/` directory:

- **review-report.md**: Comprehensive QA findings with severity ratings (critical/warning/info)
- **revision-track.json**: Change suggestions with LaTeX line numbers and context windows
- **validation-summary.json**: Pass/fail checklist results per category
- **clean-compilation.pdf**: Latest successful compilation for archival comparison
- **issues-prioritized/**: Categorized issues sorted by severity (critical first)

## Checks (4-Gate System)

### Gate 04.1: Compilation Cleanliness
**Check**: No errors or excessive warnings in final LaTeX build  
**Method**: `pdflatex -interaction=nonstopmode` followed by `bibtex` cycle
**Pass Criteria**: Zero errors, <5 warnings (documented otherwise with remediation plans)  

### Gate 04.2: Citation Resolution
**Check**: All BibTeX entries resolve to valid sources  
**Method**: External tool or manual lookup of .bib citations vs. published works
**Pass Criteria**: 100% resolution for cited DOIs; unavailable but real sources noted

### Gate 04.3: PDF Quality Standards
**Check**: Compiled PDF meets print-quality standards (DPI, fonts, margins)  
**Method**: Inspect rendered pages at native resolution; check font embeddings
**Pass Criteria**: No pixelation, embedded fonts, correct page dimensions  

### Gate 04.4: Disclosure Completeness
**Check**: AI method disclosure follows institutional and publisher guidelines  
**Method**: Verify presence of AI assistance statement in introduction/methods sections
**Pass Criteria**: Required disclosures present with confidence level ≥85%

## Constraints

- **No Content Alteration**: Review flags issues; do not modify source files without explicit approval
- **Audit Trail**: All review findings documented in review-report.md for provenance
- **Preserve Original Artifacts**: Keep synthesized-paper.tex unchanged if revisions pending approval

## Word Count Limit

Review report summaries: maximum 500 words per issue category (detailed logs in separate files)

## Confidence Requirements

- Compilation success: 100% zero errors achievable before publishing
- Warning count: <5 acceptable; >5 requires remediation plan
- Citation resolution: 100% for DOIs, documented for unavailable preprints
- Disclosure presence: 95%+ detection of required AI statements
