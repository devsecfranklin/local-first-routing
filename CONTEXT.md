# Local-First Routing - the pipeline

The flow in one line: collect repository artifacts, analyze benchmarks, synthesize paper updates, review build & citations, publish release.

| Stage | Job |
| --- | --- |
| [01_collect](stages/01_collect/CONTEXT.md) | Inventory repo, metadata, and sources |
| [02_analyze](stages/02_analyze/CONTEXT.md) | Compute benchmark stats and check scripts |
| [03_synthesize](stages/03_synthesize/CONTEXT.md) | Integrate results into paper and slides |
| [04_review](stages/04_review/CONTEXT.md) | Validate LaTeX build, citations, disclosures |
| [05_publish](stages/05_publish/CONTEXT.md) | Tag release, archive checksums, deposit DOI |

Each stage's own `CONTEXT.md` holds its exact inputs, outputs, and check.

- **Factory (stable, every run):** [_shared/paper-standards.md](_shared/paper-standards.md)
- **Product (new each run):** each stage's `output/`

Status is whatever exists on disk: a stage is complete when its `output/` holds its expected artifacts and `check.md` (if scripted/model-checked) starts with `pass`.
