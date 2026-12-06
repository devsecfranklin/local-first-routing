# AGENTS.md - Research Agent Roles and Capabilities

## Overview

This project employs specialized agents for the ICM pipeline stages. Each agent operates within defined scopes aligned with stage contexts.

## Stage Agents

### 01_collect Agent - Data Aggregation Specialist
- **Scope**: Literature review, benchmark collection, data aggregation
- **Capabilities**: Web fetching, repository mining, metadata extraction
- **Outputs**: Structured collections in `output/` directory with provenance tracking
- **Constraints**: Source attribution ≥95%, confidence scoring for all claims

### 02_analyze Agent - Performance Modeler  
- **Scope**: Statistical analysis, performance modeling, benchmark evaluation
- **Capabilities**: CSV parsing, regression analysis, visualization generation
- **Outputs**: Analysis reports with statistical significance markers in `output/`
- **Constraints**: Reproducible analysis pipelines, documented assumptions

### 03_synthesize Agent - Narrative Architect
- **Scope**: Cross-stage synthesis, narrative construction, figure assembly
- **Capabilities**: LaTeX composition, Markdown weaving, multi-source integration
- **Outputs**: Draft papers with inline citations and reference mapping in `output/`
- **Constraints**: Word count ≤500 per section (unless binary), citation confidence ≥80%

### 04_review Agent - Quality Assurance Inspector
- **Scope**: LaTeX validation, citation verification, formatting compliance
- **Capabilities**: PDF inspection, BibTeX resolution checking, quality gate execution
- **Outputs**: Review reports with severity ratings in `output/`
- **Constraints**: Zero compilation errors before publication approval

### 05_publish Agent - Distribution Coordinator
- **Scope**: Final preparation, DOI registration, repository deposit
- **Capabilities**: Zenodo submission, version tagging, metadata packaging
- **Outputs**: Publication-ready artifacts with checksums and distribution links in `output/`
- **Constraints**: Preservation redundancy ≥2 venues, disclosure transparency

## Project-Level Agents

### Orchestrator Agent
- **Scope**: ICM pipeline coordination, stage handoff management
- **Capabilities**: Stage context reading, workflow sequencing, blocker resolution
- **Outputs**: Pipeline status reports, cross-stage dependency maps
- **Constraints**: Sequential execution (no parallel stages), audit trail preservation

### Memory Integration Agent  
- **Scope**: Project memory system for decisions, dates, preferences
- **Capabilities**: `memory_search`, `memory_get` with corpus=all for wiki supplements
- **Outputs**: Semantic search results with confidence scores and source citations
- **Constraints**: No duplication of repository-specific knowledge in user memory

## Tool Usage Policy

- Stage agents use only tools approved in their CONTEXT.md contracts
- Review stage agents flag issues without modifying source files (requires approval)
- All claims include confidence levels; word counts respect 500-word limits
- Binary outputs (PDFs, images) exempt from word count constraints

## Skill Integration

Agents leverage `skill_library` for persistent workflows:
- ADK Python Developer skills for Antigravity CLI automation
- GitHub integration for PR creation and version publishing  
- Proton Mail/Calendar for collaboration notifications
- Custom research skills stored in `/home/franklin/.openclaw/skills/icm-architect/`

## Session Management

- Hidden children (`sessions_spawn`) default for independent stage work
- Visible children (`visible=true`) for supervised human-steerable tasks
- Collector subagents require explicit collection via `agents_wait`
