# Dummy GDS evaluation smoke test

A 1 x 1 um rectangle on layer 1/0 with top cell `NAND2_X1` was submitted to the
official evaluator as an invalid candidate. This is a pipeline test, not a
model result.

## Outcome

| Job | Status | Reason |
|---|---|---|
| artifact | passed | top cell and non-empty geometry accepted |
| drc | failed | `Unexpected DRC violations found` |
| lvs | failed | circuit/device/connectivity mismatch |
| geometry / parasitics / nominal | blocked | prerequisites did not pass |
| score | 0.0 | validity gate `G = 0` (expected) |

The completed DRC/LVS rejections (rather than infrastructure errors) confirm
that the EDA image, PDK preparation, KLayout DRC/LVS, scoring and report export
all work.

## Files

- `dummy-gds/dummy.gds` - the 178-byte candidate
- `eval-out/report.json` - full evaluator report
- `eval-out/artifacts/` - content-addressed evidence