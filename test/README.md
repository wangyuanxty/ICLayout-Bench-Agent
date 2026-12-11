# Test results

Environment validation and evaluator smoke tests. These are **not** model
benchmark scores; they verify that the toolchain can run the public benchmark
pipeline end to end.

| Directory | Purpose |
|---|---|
| `env-check/` | Verified remote host, tool versions, network workarounds |
| `dummy-eval/` | Dummy GDS evaluated on `NAND2_X1`; expected rejection, proves DRC/LVS/PEX wiring |

Failed or aborted experiment attempts are kept on the remote host under
`/home/agent/test/failed-runs/` rather than in this repository.