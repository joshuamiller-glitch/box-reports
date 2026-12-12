# KO-RVWB RUNNER, EXACTLY (EX-LON, 12 Dec 2026; 32 weeks, 237 runner legs after the engine half at 0.5 T = 30 points of the 60-point target; stop after the half -30 points (-0.5 R), entry from 0.67 T; chain level; runner exit price as implied by EX-GATE LEGS_v1; take-now = the runner lots leave at the first row after the half at the next print less a tick)
OUTCOMES: reached T 84 (35%), back to entry 67 (28%), time exit 52 (22%), stopped 34 (14%)
  back to entry: runner points per lot median 0.0 (10/90th -1.9 / 1.6); seconds from the fill to the half median 492; NQ 30-s change at the half median +10.5; take-now gain per leg median +2380
  reached T: runner points per lot median 59.9 (10/90th 58.2 / 61.8); seconds from the fill to the half median 614; NQ 30-s change at the half median +12.2; take-now gain per leg median -2476
  stopped: runner points per lot median -26.6 (10/90th -29.5 / -19.7); seconds from the fill to the half median 464; NQ 30-s change at the half median +10.8; take-now gain per leg median +4338
  time exit: runner points per lot median 53.2 (10/90th 3.0 / 58.9); seconds from the fill to the half median 1694; NQ 30-s change at the half median +7.5; take-now gain per leg median -1756
TAKE-NOW at the half for EVERY leg: +44012 dollars (237 legs; positive weeks 16 of 32); tighten-to-entry on every leg: -696

| model-free rule: take the rest at the half when ... | AUC for "taking beats running" | leave-one-week-out gain $ (threshold from the other weeks) | positive weeks | flagged legs |
|---|---|---|---|---|
| seconds from the fill to the half (slow = weak) | 0.455 | -33032 | 7 of 32 | 42 |
| NQ 30-s price change at the half (low = weak) | 0.530 | +24300 | 17 of 32 | 107 |
| NQ 60-s price change at the half (low = weak) | 0.521 | +19440 | 13 of 32 | 118 |
| pullback after the first push, points (deep = weak) | 0.510 | +23556 | 15 of 32 | 125 |
| size of the first push, points (small = weak) | 0.561 | +43320 | 18 of 32 | 137 |
| seconds since the best price at the half (stale = weak) | 0.540 | +37116 | 16 of 32 | 133 |
| EX-LON hazard-model weak-runner flag (top 25% of trades by the half-time score) | 0.505 | +21032 (the model is leave-one-week-out; the 25% is fixed) | 16 of 32 | 60 |
| ALWAYS take now | - | +44012 | 16 of 32 | 237 |