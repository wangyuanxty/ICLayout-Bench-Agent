# Bare-agent sweep 6 - Claude Code + deepseek-flash (medium)

Six-task representative subset of the public benchmark, run as a bare agent
(no architecture modules) to characterise failure modes on digital, memory,
analog, mixed-signal and power circuits.

## Condition

| Field | Value |
|---|---|
| Date | 2026-12-12 (started 11:29, finished 15:09) |
| Harness | `claude-code` 2.1.277 |
| Model | `deepseek-flash` (Anthropic-compatible gateway) |
| Effort | `medium` |
| Concurrency | 2 |
| Repetitions | 1 |
| Dataset | public core split, 6 tasks |
| Solve budgets | 1 h (three tasks), 1.5 h (two), 3 h (one) |

## Results

| Task | PDK | Category | Outcome | Score | G | E | Q | Area (target) |
|---|---|---|---|---:|---:|---:|---:|---|
| `freepdk45.OpenRAM.cell_6t` | freepdk45 | Logic & memory | pass | **70.67** | 1.0 | 0.899 | 0.556 | 0.990 (0.550) |
| `gf180mcuD.Jianxun-OTA.ota_5t` | gf180mcuD | Amplifiers & RF | error | unknown | - | - | - | - |
| `gf180mcuD.analog-db.cmp_002_strongarm` | gf180mcuD | Mixed-signal | pass | **42.87** | 1.0 | 0.560 | 0.230 | 434.687 (100.000) |
| `gf180mcuD.analog-db.ldo_007_pmos` | gf180mcuD | Power & references | pass | **51.81** | 1.0 | 0.757 | 0.166 | 240414.900 (40000.000) |
| `sky130A.sky130_ef_ip__ccomp3v.ccomp3v` | sky130A | Mixed-signal | fail | **0.00** | 0.0 | - | - | - |
| `ihp-sg13g2.analog-db.amp_023_fer_fd2s` | ihp-sg13g2 | Amplifiers & RF | pass | **43.84** | 1.0 | 0.726 | 0.058 | 68450.662 (4000.000) |

- Mean over the 5 scored tasks: **41.84**
- Mean if the OTA evaluator error were counted as 0 over 6 tasks: **34.86**
- Combining the separate NAND2_X1 run (86.92, same condition): 6 scored tasks
  mean **49.35**; the agreed 6-task subset mean is kept separate from NAND2.
- The benchmark protocol treats evaluator errors as unknown, not zero; the
  official mean for this sweep therefore has 5 scored tasks and one error.

## Failure notes

- **`ccomp3v` - fail (0.0)**: DRC violations and a Netgen LVS mismatch. The
  validity gate failed, so downstream electrical jobs were blocked. This is a
  genuine task failure (matches the paper's 0 for this task).
- **`ota_5t` - error (unknown)**: 30 of 31 evaluation jobs pass, including
  DRC, LVS, PEX, all AC/transient/linearity corners and DC tt/ss/fs/sf. The
  `dc_ff_1p` DC job fails with ngspice
  `Error: external current-null search did not converge`, so the ff-corner
  input-common-mode / output-swing measurement is missing and no finite score
  can be computed. This is an evaluator tool error, not a zero score.
- All five passing layouts are **area-limited**: Q ranges from 0.058 to 0.556,
  i.e. bounding-box areas are 1.8x to 17x the task targets. Electrical credits
  are 0.56-0.90. The bare agent reliably produces DRC/LVS-clean but oversized
  layouts.

## Artifacts

Each task directory contains:

- `final.gds` - exact scored GDSII
- `layout.png` - KLayout render
- `result.json` - evaluator score, components and usage

Batch-level `summary.csv` lists the same fields for tooling.

Full evidence (DRC/LVS reports, PEX netlists, waveforms, agent traces) remains
on the remote worker:
`/home/agent/experiments/20261211-bare-agent-sweep6-claude-deepseek-flash-medium/`.

## Caveats

- The gateway's `deepseek-flash` alias is the same DeepSeek Flash V4.1
  (1017 release) model as the paper. These runs used the model string
  `deepseek-flash`, which Claude Code maps to a **200,000-token context
  window**; the `deepseek-flash[1m]` string selects the 1,000,000-token
  variant and was not used here. Harness (Claude Code vs the paper's DSH) and
  effort (medium vs the paper's high/max) also differ; effort labels are
  provider-specific.
- Claude Code was launched without Bubblewrap locally because it failed to
  start the layout MCP server inside Bubblewrap
  (`posix_spawn 'stdio'` on 2.1.277 and 2.1.341). MCP relay, Docker EDA
  toolchain and independent scoring were unchanged.
- The paper reports per-task results only as a heatmap; compare means, not
  individual task scores, unless the exact subset/conditions match.