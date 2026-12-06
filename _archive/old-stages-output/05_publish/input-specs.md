# Stage 05 Publish - Input Specifications

## Required Inputs

### Primary Sources
```bash
- review-report.md              # QA findings from stage 04
- clean-compilation.pdf         # Reviewed PDF from stage 04
- validation-summary.json       # Pass/fail checklist results
- synthesized-paper.tex         # Final LaTeX source
- paper/jetson-tev-cluster-whitepaper.pdf    # Original for citation continuity (optional)
```

### Distribution Targets
```bash
- Zenodo DOI registration URL   # https://zenodo.org/deposit
- arXiv submission portal        # If targeting physics/CS venues
- CU Denver Repository           # Institutional repository for thesis
```

## Input Validation Rules

1. **Compilation State**: Zero errors, ≤5 warnings maximum
2. **Review Resolution**: All critical issues resolved; warnings documented with exceptions
3. **Metadata Completeness**: Title, authors, abstract, keywords, affiliations present
4. **License Statement**: CC BY 4.0 or alternative clearly declared

## File Format Requirements

| File Type | Format | Size Limit | Encoding |
|-----------|--------|------------|----------|
| .pdf | PDF/A-1b compliant | <50MB | UTF-8 embedded |
| .json | minified with 2-space indent | N/A | UTF-8 |
| .md | CommonMark 0.30+ compatible | <10KB | UTF-8 |

## Distribution Platform Requirements

### Zenodo Deposit
- Metadata must include: title, authors (ORCID preferred), description, keywords
- License field mandatory; CC BY 4.0 for open research
- DOI minted immediately upon successful deposit

### arXiv Submission (if applicable)
- BibTeX file required for reference list
- Title/abstract in ASCII or LaTeX source format
- Supplemental files allowed but not required

### Institutional Repository
- Follows CU Denver Research Repository schema
- Includes thesis formatting guidelines if applicable
- Privacy settings configurable per content sensitivity

## Confidence Thresholds for Publishing

- Metadata accuracy: ≥99% for title, authors, abstract, keywords
- DOI resolution: 100% after 24-hour propagation window
- License declaration: Mandatory presence required
- Disclosure compliance: AI method statements preserved verbatim
