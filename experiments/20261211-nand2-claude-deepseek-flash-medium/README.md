# NAND2_X1 - Claude Code + deepseek-flash (medium)

## Condition

| Field | Value |
|---|---|
| Date | 2026-12-11 |
| Task | `freepdk45.nangate45-pdk.NAND2_X1` |
| Harness | `claude-code` 2.1.277 |
| Model | `deepseek-flash` (Anthropic-compatible gateway) |
| Effort | `medium` |
| Solve budget | 1 hour |
| Repetitions | 1 |

## Result

**Score: 86.915 / 100 - outcome `pass`**

| Component | Value |
|---|---|
| Validity gate `G` | 1.0 |
| Electrical credit `E` | 0.9177 |
| Area credit `Q` | 0.7857 |
| Output transition | 0.9052 |
| Propagation delay | 0.9233 |
| Supply | 0.9367 |
| Layout bounding box | 0.70 um x 1.63 um = 1.141 um^2 |
| Area target | 0.8965 um^2 |

Weights: area 35%, propagation delay 45%, output transition 20%, supply 0%.
Area is the main source of lost score; electrical checks are all above 0.9.

## Usage and timing

| Metric | Value |
|---|---|
| API duration | 1515.8 s |
| Wall duration | 1573.4 s (~26 min) |
| Input tokens | 7,081,159 (6,501,120 cached, 580,039 uncached) |
| Output tokens | 277,102 (243,832 reasoning) |
| Model cost | not recorded by the framework (`costBasis: unknown`) |

## Artifacts

- `final.gds` - exact scored GDSII (3.2 KB)
- `layout.png` - KLayout render, 1932 x 4096
- `result.json` - evaluator report, score cards and usage

Remote evidence (full evaluator outputs and agent traces):
`/home/agent/experiments/20261211-nand2-claude-deepseek-flash-medium/`

## Notes

- The gateway exposes the model as `deepseek-flash`; `deepseek-flash[1m]` is
  not a valid channel name even though the model reports a 1,000,000-token
  context window.
- The participant runs as the non-root user `agent`.
- Local framework deviation: the CLI was launched without Bubblewrap because
  Claude Code 2.1.277/2.1.341 failed to start the layout MCP server inside
  Bubblewrap (`posix_spawn 'stdio'`). The MCP relay, Docker-hosted EDA
  toolchain and independent scorer were unchanged.