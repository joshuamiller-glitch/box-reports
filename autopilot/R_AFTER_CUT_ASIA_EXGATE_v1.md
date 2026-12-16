# R_AFTER_CUT_ASIA_EXGATE_v1 (EX-GATE; target (2) approximation for Asia: R of the trade with the shipped early cut applied; research only)
Construction: EX-LON's asked fires of the Asia cut3 head (EARLYCUT_AS_cut3_s1_live_oof: 235 fires, trades 2026-07-01..12-08) joined to my Asia entry table (1,629 entries since 07-01; 209 of the fires match an entry) and to the per-second open-R path (all 235 have the open R at the fire second). R_after_cut = bare R + 0.5 x (open R at the fire second - open R at the path end) for the fired trades (half sold at the open R at the fire second, the rest runs to the bare exit; the path-end open R stands in for the part of the bare R the cut replaces: my assumption, not the live exit R, which is not stored); unchanged for the others. Then the target 'R_after_cut < 0'.
Result of the approximation: the cut barely moves R in this construction: mean R 0.0519 bare, 0.0542 after the cut (the 209 fired trades -0.666 -> -0.648); the share of entries below zero is 0.554 both ways. So the 'R after the cut' target is almost the bare-R target, and cannot change the conclusion.
Experiment (one split; the cut data exist only since 2026-07-01, so a trailing walk-forward is not possible): train on 07-01..09-30 (939 entries), test on 10-01..12-09 (690 entries); the shipped pair (LightGBM + logistic) with label 'bare R < 0' or 'R_after_cut < 0'; flag the top 5 / 7.3 / 10 per 100; gain = minus the summed R of the flagged / entries x 100, entry-level bootstrap (3,000 draws, the window is 2.3 months), judged in R_after_cut:
| arm | flags | gain per 100 judged in R_after_cut [90% interval] | in bare R |
|---|---|---|---|
| label bare R<0, 5 per 100 | 34 | -2.87 [-6.57, +0.62] | -2.74 [-6.52, +0.76] |
| label bare R<0, 7.3 per 100 | 50 | -2.73 [-6.89, +1.03] | -2.56 [-6.65, +1.08] |
| label bare R<0, 10 per 100 | 69 | -3.98 [-8.73, +0.31] | -3.78 [-8.70, +0.63] |
| label R_after_cut<0, 5 per 100 | 34 | -3.84 [-7.82, -0.41] | -3.72 [-7.86, -0.22] |
| label R_after_cut<0, 7.3 per 100 | 50 | -3.84 [-8.38, +0.22] | -3.71 [-8.08, +0.19] |
| label R_after_cut<0, 10 per 100 | 69 | -3.69 [-8.66, +0.64] | -3.50 [-8.30, +0.88] |
| random, 5 per 100 | 34 | +1.66 [+0.29, +3.01] | +1.55 [+0.19, +2.82] |
| random, 7.3 per 100 | 50 | +0.89 [-0.86, +2.65] | +0.78 [-0.99, +2.46] |
| random, 10 per 100 | 69 | +0.73 [-1.27, +2.70] | +0.62 [-1.43, +2.61] |

Reading: NOT POSITIVE. Both labels flag entries whose R is on average POSITIVE (sum of the flagged R +19 to +27 on 34-69 flags: the gain is -2.6 to -3.8 R per 100, intervals mostly including zero, one fully below zero); the 'R_after_cut < 0' label is no better than 'bare R < 0'; random flags look positive by chance (+1.7 [+0.3, +3.0] at 5 per 100; the other random rates are not above zero). The R<0 label finds entries that are likely to lose a little and win big. The approximation works as a construction but it changes nothing: the cut as defined adds +0.002 R per entry. Not done: a trailing walk-forward (no cut data before 07-01); the real live cut exit R.
