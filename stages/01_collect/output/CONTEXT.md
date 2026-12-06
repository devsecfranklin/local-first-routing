# Stage 01 Collect - CONTEXT Contract

## Purpose

Define inputs, jobs, outputs, and checks for the collection stage of the ICM pipeline.

## Inputs

- Source repository metadata (README, CITATION.cff, .zenodo.json)
- Existing project structure: paper/, slides/, results/, evals/, docs/, examples/, images/
- Build system configuration: configure.ac, Makefile.am, bootstrap.sh
- Core technical documents: jetson-tev-cluster-whitepaper.md, llms.txt

## Jobs

1. **Inventory Scan**: Recursively list all repository files with paths and modification timestamps
2. **Metadata Extraction**: Parse YAML frontmatter, BibTeX entries, citation metadata from Zenodo/CFF files
3. **Build System Audit**: Document autotools components (configure.ac, Makefile.am) and dependencies
4. **Content Classification**: Categorize files by type:
   - `paper` → paper/*.tex, paper/*.pdf
   - `data` → results/*.csv, evals/datasets/*
   - `docs` → docs/*, README.md
   - `code` → examples/*, evals/scripts/*
   - `media` → images/*

## Outputs

Deliverables written to `output/` directory:

- **inventory.json**: Complete file tree with paths, sizes, timestamps (verbatim)
- **metadata-extracted/**: Structured metadata per file category:
  - `paper/`: LaTeX files, bibliography, compiled PDFs
  - `data/`: CSV datasets, benchmark results
  - `docs/`: Markdown documentation, guides
  - `code/`: Python scripts, configuration files
  - `media/`: Images, figures, diagrams
- **collection-report.md**: Human-readable summary with file counts by category

## Checks (4-Gate System)

### Gate 01.1: Path Resolution
**Check**: All internal paths resolve correctly after collection  
**Method**: Run `find . -type f ! -path '*/output/*' | sort` and validate against inventory.json  
**Pass Criteria**: 100% path resolution, zero broken symlinks  

### Gate 01.2: Metadata Integrity  
**Check**: All metadata files parse successfully  
**Method**: JSON/YAML parsers on README, .zenodo.json, CITATION.cff; BibTeX validity check  
**Pass Criteria**: No parsing errors, all required fields present  

### Gate 01.3: File Classification Accuracy  
**Check**: Correct categorization of all files by type  
**Method**: Automated classifier with manual spot-checks on ambiguous cases  
**Pass Criteria**: >95% automated classification accuracy, edge cases documented  

## Constraints

- **Preserve Existing Content**: Never modify or delete original repository files
- **Non-Destructive Overlay**: All new content goes under `stages/*/output/`
- **Git History Intact**: Commit only when explicitly requested
- **Path Preservation**: Maintain verbatim paths as recorded in conversation context
- **Build System Compatible**: Autotools workflow must remain functional

## Word Count Limit

Stage outputs: maximum 500 words per generated document (unless binary/compiled artifacts)

## Confidence Requirements

- Path resolution: 100% (verbatim paths)
- File content integrity: 95%+ (binary files excluded from word count)
- Metadata accuracy: 90%+ (manual verification flagged for <85%)
