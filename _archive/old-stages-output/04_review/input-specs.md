# Stage 04 Review - Input Specifications

## Required Inputs

### Primary Sources
```bash
- synthesized-paper.tex          # LaTeX source from stage 03 output
- figures/                       # Directory of generated images (min. 150 DPI)
- tables/                        # CSV/markdown table data
- cross-reference-map.json       # Internal link mapping document
- paper/jetson-tev-cluster-whitepaper.pdf    # Original for comparison (optional)
```

### Reference Documents
```bash
- docs/*                         # Formatting guidelines if available
- CITATION.cff                   # Citation style reference
- .zenodo.json                   # DOI registration schema
```

## Input Validation Rules

1. **LaTeX Source**: Must compile with `pdflatex -interaction=nonstopmode`
2. **Figures**: All images must be ≥150 DPI, PDF/EPS/TIFF format preferred
3. **Tables**: CSV files must have consistent headers; markdown tables render cleanly
4. **Cross-references**: JSON map must contain valid section ID references

## File Format Requirements

| File Type | Format | Size Limit | Encoding |
|-----------|--------|------------|----------|
| .tex | LaTeX3 compliant | <50MB | UTF-8 |
| .pdf | PDF/A-1b | Unrestricted | - |
| .png/.jpg | PNG ≤300KB, JPG ≤200KB | 2MB | sRGB |
| .csv | TSV with UTF-8 BOM | <50 rows | UTF-8 |
| .json | minified with 2-space indent | N/A | UTF-8 |

## Confidence Thresholds for Inputs

- Compilation success: 100% (must pass before review)
- Warning tolerance: ≤5 acceptable; >5 requires remediation plan
- Image resolution: ≥150 DPI at output size
- Citation availability: DOIs must resolve or be documented as unavailable
