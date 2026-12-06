# Stage 02 Analyze - Benchmark & Script Audit

- **Date:** 2026-12-05
- **Data Artifact:** [statistics.json](statistics.json)
- **Sources:** `results/task_completion_times.csv`, `results/backend_comparison.csv` (unmodified)

## Task Completion Times (`N = 60` across 6 workflows)

- **Deflection rate (`deflection_pct`):** mean `45.0%`, range `0.0%` (`memory_compaction`) to `80.0%` (`ats_opportunity_triage`).
- **Without `tev1` (`p50`):** mean `134.03 ms` (`123.7 ms`–`152.5 ms`).
- **With `tev1` (`p50`, Jetson Nano 2GB CUDA 10.2 CPU fallback):** mean `11,204.58 ms` (`9,020.1 ms`–`14,174.2 ms`), yielding a `70.8x`–`99.5x` median latency overhead under CPU-fallback `tev1` inference.

## Backend Comparison (4 Arms)

| Arm | Model | Acc Parity | Wakeup Cost (No -> With USD) | Cost Delta |
| --- | --- | --- | --- | --- |
| `local_chonk` | `qwen3.5:9b` | `90.0%` == `90.0%` | `$0.0000` -> `$0.0000` | `0.0%` |
| `gemini_flash` | `gemini-2.5-flash` | `95.0%` == `95.0%` | `$0.2490` -> `$0.1343` | `-46.1%` |
| `openrouter_deepseek` | `deepseek/deepseek-chat` | `95.0%` == `95.0%` | `$0.4485` -> `$0.2418` | `-46.1%` |
| `openrouter_sonnet` | `anthropic/claude-sonnet-5.5` | `93.3%` == `93.3%` | `$5.0250` -> `$2.7098` | `-46.1%` |

- Every arm achieved exact accuracy parity (`0` accuracy drop) while reducing cloud context-wakeup spend by **46.1%** across all three cloud backends.

## Evaluation Scripts Audit (`evals/scripts/`)

- `bench_callout_deflection.py`, `bench_systems_metrics.py`, and `build_pilot_dataset.py` all pass `py_compile`.
- None of the three scripts hardcode RNG seeds (`uses_seed: false`), as the pilot corpus (`evals/datasets/pilot_corpus.jsonl`) is fixed and deterministic.
