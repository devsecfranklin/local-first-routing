# Local-First Routing (Project Tev)

Empirical whitepaper and reference implementations for edge-accelerated heuristic triage (`tev1:0.8b` on 4x NVIDIA Jetson Nano 2GB nodes). See [llms.txt](llms.txt) for the machine-readable artifact map.

## Where things live

| Folder | What it holds |
| --- | --- |
| `stages/` | 5-stage research pipeline (`01_collect` through `05_publish`) |
| `_shared/` | factory rules that never change per run ([paper-standards.md](_shared/paper-standards.md)) |
| `_tools/` | validation scripts (`links.py`, `index.py`) |
| `paper/`, `slides/` | LaTeX whitepaper and Beamer deck (Autotools build) |
| `results/`, `evals/` | empirical CSV datasets and evaluation scripts |
| `docs/`, `examples/` | experimental roadmap and runnable reference code |

## Route by what just happened

| If | Go to | Then stop at |
| --- | --- | --- |
| orienting on the pipeline | [CONTEXT.md](CONTEXT.md) | stage list |
| starting a new run | [01_collect](stages/01_collect/CONTEXT.md) | stage 01 check |
| previous stage passed its check | next numbered stage in `stages/` | that stage's check |
| asked for status | scan `stages/*/output/` and any `check.md` | report what exists on disk |
| building PDFs/slides | [Makefile.am](Makefile.am) (`./bootstrap.sh && make`) | `make check-log` |

## The one rule

One agent reads only the current stage's `CONTEXT.md` and its named inputs. Nothing moves to the next stage until the current stage's check passes.
