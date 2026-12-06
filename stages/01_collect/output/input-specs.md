# Stage 01 Collect - Input Specifications

## Purpose
Define input sources and collection criteria for the ICM pipeline.

## Expected Inputs
- Source repository metadata (README, CITATION.cff, .zenodo.json)
- Existing project structure (paper/, slides/, results/, evals/, docs/, examples/, images/)
- Build system configuration (configure.ac, Makefile.am, bootstrap.sh)
- Core technical documents (jetson-tev-cluster-whitepaper.md, llms.txt)

## Collection Jobs
1. **Inventory Scan**: Recursively list all repository files with paths and timestamps
2. **Metadata Extraction**: Parse YAML frontmatter, BibTeX entries, citation metadata
3. **Build System Audit**: Document autotools components and dependencies
4. **Content Classification**: Categorize files by type (paper, data, docs, examples)

## Output Deliverables
- `inventory.json`: Complete file tree with metadata
- `metadata-extracted/`: Structured metadata per file category
- `collection-report.md`: Summary of collected artifacts

## Confidence Requirements
- Path resolution: 100% (verbatim paths)
- File content integrity: 95%+ (binary files excluded)
- Metadata accuracy: 90%+ (manual verification flagged <85%)
