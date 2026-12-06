# Stage 05 Publish - CONTEXT Contract

## Purpose

Define inputs, jobs, outputs, and checks for the publish stage of the ICM pipeline.

## Inputs

- Review-stage artifacts: review-report.md, clean-compilation.pdf, validation-summary.json
- Original paper source (paper/jetson-tev-cluster-whitepaper.tex or .md equivalent)
- Preprint submission metadata from previous versions
- Zenodo DOIs from historical releases for citation continuity
- CU Denver formatting standards and repository deposit requirements

## Jobs

1. **Final Quality Gates**: Confirm all review-stage issues resolved; document exceptions with justification
2. **Metadata Generation**: Create publication-ready metadata (title, abstract, keywords, affiliations)
3. **Version Tagging**: Assign semantic version tag reflecting changes from prior releases
4. **DOI Registration**: Submit to Zenodo or institutional repository for persistent identifier
5. **Publication Preparation**: Format final PDF for target venue (journal preprint, conference proceedings, etc.)
6. **Distribution Planning**: Generate links to arXiv, OSF, CU Denver Research Repository as appropriate

## Outputs

Deliverables written to `output/` directory:

- **final-paper.pdf**: Publication-ready compiled document with all corrections applied
- **submission-metadata.json**: Complete metadata package for Zenodo/arXiv/deposit
- **publication-record.md**: Chronological record of publication timeline and decisions
- **distribution-links.json**: URLs to preprint servers, institutional repositories, and DOI landing page
- **archive-checksums.json**: SHA256 hashes of all artifacts for integrity verification

## Checks (4-Gate System)

### Gate 05.1: Publication Compliance
**Check**: Final artifact meets target venue's submission requirements  
**Method**: Validate against journal/conference/style guide checklist
**Pass Criteria**: All formatting/technical requirements satisfied  

### Gate 05.2: Citation Completeness
**Check**: All prior work cited; DOI links valid; acknowledgments complete  
**Method**: Cross-check BibTeX against submitted references list
**Pass Criteria**: 100% citation accuracy; no missing or fabricated sources  

### Gate 05.3: Version Control Integrity
**Check**: Git commit history preserved; version tag matches publication release  
**Method**: Verify git describe --tags and local branch state
**Pass Criteria**: Tagged release with complete audit trail in repo history  

### Gate 05.4: Distribution Redundancy
**Check**: Artifact available at multiple venues (Zenodo, arXiv, institutional) for preservation  
**Method**: Confirm deposit successful across registered platforms
**Pass Criteria**: At least 2 persistent archive locations established  

## Constraints

- **No Unauthorized Changes**: Final publication must match approved review-stage content exactly
- **Disclosure Transparency**: AI method statements preserved in final version
- **Attribution Accuracy**: All contributor names, affiliations, and contributions properly credited
- **License Clarity**: Open-source license or copyright assignment terms clearly stated

## Word Count Limit

Publication record: maximum 500 words summary of publication decisions (full timeline available via `publication-record.md`)

## Confidence Requirements

- Metadata accuracy: 99%+ for title, authors, abstract, keywords
- DOI resolution: 100% working links after 24-hour propagation window
- Distribution success: ≥85% first-attempt deposit acceptance rate across platforms
- Citation preservation: All historical citations maintain validity with confidence ≥80%
