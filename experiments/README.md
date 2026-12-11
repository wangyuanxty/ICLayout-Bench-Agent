# Experiments

Model runs on the public benchmark. Each subdirectory is one condition/task
run and contains the scored candidate (`final.gds`), the rendered layout
(`layout.png`) and the evaluator result (`result.json`).

| Run | Task | Harness / model / effort | Score | Outcome |
|---|---|---|---|---|
| `20261211-nand2-claude-deepseek-flash-medium` | `freepdk45.nangate45-pdk.NAND2_X1` | Claude Code / `deepseek-flash` / medium | **86.92** | pass |

Full evidence trees (DRC/LVS reports, PEX netlists, simulation logs, native
agent traces) remain on the remote worker under
`/home/agent/experiments/<run>/`; only the scored artifacts are stored here.