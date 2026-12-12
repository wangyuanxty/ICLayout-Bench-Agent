# Experiments

Model runs on the public benchmark. Each subdirectory is one run (a single
task or a batch) and contains the scored candidates (`final.gds`), rendered
layouts (`layout.png`) and evaluator results (`result.json`).

| Run | Tasks | Harness / model / effort | Score | Outcome |
|---|---|---|---|---|
| `20261211-nand2-claude-deepseek-flash-medium` | `NAND2_X1` | Claude Code / `deepseek-flash` / medium | **86.92** | pass |
| `20261211-bare-agent-sweep6-claude-deepseek-flash-medium` | 6 public tasks | Claude Code / `deepseek-flash` / medium | mean **41.84** (5 scored) | 4 pass, 1 fail, 1 error |

Full evidence trees (DRC/LVS reports, PEX netlists, simulation logs, native
agent traces) remain on the remote worker under
`/home/agent/experiments/<run>/`; only the scored artifacts are stored here.