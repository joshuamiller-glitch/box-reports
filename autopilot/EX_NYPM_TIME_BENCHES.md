## 1. TIME benches per book on the d1 row (ENGINE, whole-book; base d1 income +3804k, max DD 45.1k, worst week -28.9k; 215 candidate benches: ET entry hour, weekday, first / last 30 min per book; equal income = >= 97%)

GREEDY JOINT selection (in-sample, on all 37 months):
| step | bench added | income | max DD | worst week | trades removed |
|---|---|---|---|---|---|
| 1 | AS:V3A21_x8 hour 20 | +3822k (+0.5%) | 39.4k | -28.5k | - |
| 2 | AS:V3A02_x4 hour 23 | +3810k (+0.2%) | 35.5k | -28.5k | - |
| 3 | NY:NP-DOW last30  | +3796k (-0.2%) | 33.6k | -28.5k | - |
| 4 | AS:MX02_x4 hour 22 | +3792k (-0.3%) | 32.8k | -28.5k | - |
| 5 | AS:MX16_x3 weekday Tue | +3741k (-1.7%) | 31.9k | -28.4k | - |
| 6 | LO:LNA03_x4 weekday Wed | +3759k (-1.2%) | 30.4k | -25.0k | - |

Recent: base L26 weekly mean +32.5k, L13 +28.8k; with the 6 benches L26 +32.0k, L13 +27.9k; max DD inside the last 26 weeks: base 33.2k, benches 30.3k.

Best SINGLE benches (income >= 97%, lowest whole-book max DD):
| bench | income | max DD | worst week |
|---|---|---|---|
| AS:V3A21_x8 hour 20 | +3822k | 39.4k | -28.5k |
| AS:V3A21_x8 weekday Tue | +3749k | 40.1k | -28.9k |
| AS:MX16_x3 first30  | +3734k | 40.4k | -25.3k |
| LO:LNC08_x2 hour 7 | +3803k | 40.7k | -28.9k |
| AS:V3A02_x4 weekday Wed | +3752k | 41.0k | -28.3k |
| NY:R2_NPBOND4 hour 15 | +3801k | 41.1k | -29.2k |
| AS:V3A02_x4 hour 23 | +3792k | 41.2k | -26.9k |
| NY:NP-DOW hour 14 | +3780k | 41.6k | -28.4k |

HELD-OUT (10 splits: greedy joint benches chosen on 3 periods at income >= 97%, read on the other 2): DD -4.0%, income -124k per window, DD <= base in 6 of 10, worst week better in 4 of 10; benches picked per split [6, 6, 6, 6, 6, 6, 6, 6, 6, 6]
WALK-FORWARD (greedy refit on prior data, up to 4 benches; 14-day windows 2024-04..2026-10): better share 42% of 67 windows (bar 58%)

## 2. SAME-SIDE STACK CAPS per session (skip an entry when the open lots of the same side in that session plus the new trade exceed the cap; closed-P&L replay on the d1 trades; caps in lots)
| cap per session (A / L / NA / NP) | income | max DD | worst week | worst day | trades skipped |
|---|---|---|---|---|---|
| off / off / off / off | +3804k (+0.0%) | 45.1k | -28.9k | -27.0k | 0 |
| 17 / 11 / 16 / 9 | +3764k (-1.0%) | 45.1k | -28.9k | -27.0k | 19 |
| 15 / 10 / 14 / 8 | +3758k (-1.2%) | 45.1k | -28.9k | -27.0k | 26 |
| 13 / 8 / 13 / 7 | +3692k (-3.0%) | 44.0k | -26.9k | -27.0k | 86 |
| 11 / 7 / 11 / 6 | +3629k (-4.6%) | 44.3k | -24.5k | -27.0k | 208 |
| 10 / 6 / 9 / 5 | +3423k (-10.0%) | 53.9k | -24.7k | -27.0k | 475 |
