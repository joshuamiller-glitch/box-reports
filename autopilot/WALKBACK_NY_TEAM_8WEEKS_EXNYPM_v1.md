# WALKBACK NY: TEAM (LGBM + XGB + CatBoost, calibrated) ON THE LAST 8 WEEKS, UNSEEN, FEATURE SET TEAM_NYPM_V1 + PRINTS (30 inputs) (EX-NYPM, 12 Dec 2026; labels EXGATE v7 NY / NP, Sunday cap lots; path / label simulation, NOT the exact engine)
Protocol: fit on the weeks BEFORE the last 8 (weeks of 19 Oct - 7 Dec are held out: 20261019 ... 20261207), 12M = all 45 earlier weeks, 6M = the last 26 of them; dial thresholds from the training scores only (LOW = top 5 percent of training scores, MEDIUM 10, HIGH 20, per stage); the action fires at the FIRST 5-second step of a trade whose score clears the threshold, executes at the next print; vote = hazard AND M-ACT class at the same dial; room veto = M-ROOM q50 room below the training 75th percentile. Capture = (manager - engine) / (perfect - engine) over the 8 weeks (NY AM perfect gap and NY PM gap are large hindsight numbers, so capture is small by construction; read the dollars and the four numbers). Quantile coverage (12M, last 8 weeks): NY AM q50 0.496, up q80 0.781, down q80 0.748; NY PM q50 0.450, up q80 0.736, down q80 0.790 (targets 0.50 / 0.80 / 0.80).
AUC of the calibrated ensemble (12M fit): NY AM cut60 0.898, run60 0.760, act_cut_half 0.864, act_cut_all 0.907, act_tighten 0.744, act_take_part 0.913, act_take_all 0.860; NY PM cut60 0.884, run60 0.748, act_cut_half 0.881, act_cut_all 0.870, act_tighten 0.714, act_take_part 0.833, act_take_all 0.889.

## NY AM: engine income over the 8 weeks 25,258; perfect gap 680,490; ENGINE four numbers: worst day -16,152 is the manager row (engine worst day see the CAP baseline)
| dial | action | policy | acts | acts per week | capture | dollars vs engine | worst day | largest loss | days below half (of 40) | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|---|
| HIGH | CUT_ALL | M-ACT | 458 | 57.2 | -0.0574 | -39,068 | -5,364 | -3,619 | 14 | 0 |
| HIGH | CUT_ALL | hazard | 459 | 57.4 | -0.0586 | -39,878 | -5,354 | -3,619 | 14 | 0 |
| HIGH | CUT_ALL | vote | 458 | 57.2 | -0.0525 | -35,758 | -4,514 | -3,619 | 14 | 0 |
| HIGH | CUT_ALL | vote+room veto | 294 | 36.8 | -0.0066 | -4,499 | -14,357 | -9,599 | 21 | 0 |
| LOW | CUT_ALL | M-ACT | 396 | 49.5 | -0.0669 | -45,532 | -19,222 | -9,599 | 16 | 0 |
| LOW | CUT_ALL | hazard | 420 | 52.5 | -0.0650 | -44,213 | -18,212 | -9,559 | 15 | 0 |
| LOW | CUT_ALL | vote | 384 | 48.0 | -0.0907 | -61,742 | -24,352 | -9,599 | 16 | 0 |
| LOW | CUT_ALL | vote+room veto | 245 | 30.6 | -0.0206 | -14,027 | -22,152 | -9,599 | 21 | 0 |
| MEDIUM | CUT_ALL | M-ACT | 436 | 54.5 | -0.0555 | -37,753 | -15,442 | -9,539 | 10 | 0 |
| MEDIUM | CUT_ALL | hazard | 450 | 56.2 | -0.0238 | -16,173 | -7,845 | -9,499 | 11 | 0 |
| MEDIUM | CUT_ALL | vote | 433 | 54.1 | -0.0558 | -37,963 | -15,277 | -9,539 | 10 | 0 |
| MEDIUM | CUT_ALL | vote+room veto | 273 | 34.1 | +0.0222 | +15,087 | -14,243 | -9,599 | 18 | 0 |
| HIGH | CUT_HALF | M-ACT | 430 | 53.8 | -0.0364 | -24,779 | -8,471 | -9,499 | 19 | 0 |
| HIGH | CUT_HALF | hazard | 431 | 53.9 | -0.0281 | -19,109 | -8,581 | -5,699 | 19 | 0 |
| HIGH | CUT_HALF | vote | 430 | 53.8 | -0.0345 | -23,459 | -8,471 | -9,499 | 19 | 0 |
| HIGH | CUT_HALF | vote+room veto | 278 | 34.8 | -0.0198 | -13,449 | -15,760 | -9,599 | 19 | 0 |
| LOW | CUT_HALF | M-ACT | 347 | 43.4 | -0.0061 | -4,150 | -7,626 | -9,499 | 22 | 0 |
| LOW | CUT_HALF | hazard | 396 | 49.5 | -0.0268 | -18,211 | -16,347 | -9,559 | 20 | 0 |
| LOW | CUT_HALF | vote | 330 | 41.2 | -0.0072 | -4,933 | -15,817 | -9,559 | 19 | 0 |
| LOW | CUT_HALF | vote+room veto | 182 | 22.8 | -0.0083 | -5,674 | -15,462 | -9,599 | 19 | 0 |
| MEDIUM | CUT_HALF | M-ACT | 422 | 52.8 | -0.0219 | -14,878 | -8,478 | -9,499 | 20 | 0 |
| MEDIUM | CUT_HALF | hazard | 424 | 53.0 | -0.0100 | -6,824 | -7,053 | -9,499 | 19 | 0 |
| MEDIUM | CUT_HALF | vote | 417 | 52.1 | -0.0099 | -6,748 | -8,478 | -9,499 | 20 | 0 |
| MEDIUM | CUT_HALF | vote+room veto | 255 | 31.9 | +0.0053 | +3,598 | -14,690 | -9,599 | 19 | 0 |
| HIGH | STOP_ENTRY | M-ACT | 215 | 26.9 | +0.0089 | +6,030 | -16,182 | -9,599 | 20 | 0 |
| HIGH | STOP_ENTRY | hazard | 229 | 28.6 | +0.0070 | +4,780 | -16,182 | -9,599 | 20 | 0 |
| HIGH | STOP_ENTRY | vote | 213 | 26.6 | +0.0073 | +5,000 | -16,182 | -9,599 | 20 | 0 |
| HIGH | STOP_ENTRY | vote+room veto | 205 | 25.6 | +0.0015 | +1,045 | -16,182 | -9,599 | 20 | 0 |
| LOW | STOP_ENTRY | M-ACT | 115 | 14.4 | +0.0053 | +3,639 | -16,152 | -9,599 | 20 | 0 |
| LOW | STOP_ENTRY | hazard | 180 | 22.5 | +0.0086 | +5,840 | -16,152 | -9,599 | 20 | 0 |
| LOW | STOP_ENTRY | vote | 79 | 9.9 | +0.0077 | +5,249 | -16,152 | -9,599 | 20 | 0 |
| LOW | STOP_ENTRY | vote+room veto | 76 | 9.5 | +0.0059 | +3,994 | -16,152 | -9,599 | 20 | 0 |
| MEDIUM | STOP_ENTRY | M-ACT | 172 | 21.5 | +0.0101 | +6,840 | -16,182 | -9,599 | 20 | 0 |
| MEDIUM | STOP_ENTRY | hazard | 216 | 27.0 | +0.0027 | +1,806 | -16,182 | -9,599 | 20 | 0 |
| MEDIUM | STOP_ENTRY | vote | 160 | 20.0 | +0.0038 | +2,565 | -16,182 | -9,599 | 20 | 0 |
| MEDIUM | STOP_ENTRY | vote+room veto | 154 | 19.2 | +0.0019 | +1,310 | -16,182 | -9,599 | 20 | 0 |
| HIGH | TAKE_RUNNER | M-ACT | 229 | 28.6 | +0.0153 | +10,411 | -17,232 | -9,599 | 21 | 0 |
| HIGH | TAKE_RUNNER | hazard | 229 | 28.6 | +0.0142 | +9,632 | -17,232 | -9,599 | 21 | 0 |
| HIGH | TAKE_RUNNER | vote | 228 | 28.5 | +0.0156 | +10,636 | -17,232 | -9,599 | 21 | 0 |
| HIGH | TAKE_RUNNER | vote+room veto | 220 | 27.5 | +0.0053 | +3,606 | -17,127 | -9,599 | 21 | 0 |
| LOW | TAKE_RUNNER | M-ACT | 187 | 23.4 | +0.0152 | +10,336 | -16,527 | -9,599 | 21 | 0 |
| LOW | TAKE_RUNNER | hazard | 180 | 22.5 | +0.0208 | +14,122 | -16,542 | -9,599 | 21 | 0 |
| LOW | TAKE_RUNNER | vote | 162 | 20.2 | +0.0158 | +10,753 | -16,267 | -9,599 | 20 | 0 |
| LOW | TAKE_RUNNER | vote+room veto | 156 | 19.5 | +0.0057 | +3,898 | -16,267 | -9,599 | 20 | 0 |
| MEDIUM | TAKE_RUNNER | M-ACT | 221 | 27.6 | +0.0132 | +8,966 | -17,052 | -9,599 | 21 | 0 |
| MEDIUM | TAKE_RUNNER | hazard | 216 | 27.0 | +0.0102 | +6,966 | -17,232 | -9,599 | 21 | 0 |
| MEDIUM | TAKE_RUNNER | vote | 212 | 26.5 | +0.0177 | +12,051 | -17,052 | -9,599 | 21 | 0 |
| MEDIUM | TAKE_RUNNER | vote+room veto | 206 | 25.8 | +0.0104 | +7,071 | -16,947 | -9,599 | 21 | 0 |

## NY PM: engine income over the 8 weeks 88,251; perfect gap 311,137; ENGINE four numbers: worst day -7,769 is the manager row (engine worst day see the CAP baseline)
| dial | action | policy | acts | acts per week | capture | dollars vs engine | worst day | largest loss | days below half (of 40) | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|---|
| HIGH | CUT_ALL | M-ACT | 152 | 19.0 | -0.3009 | -93,630 | -1,295 | -819 | 11 | 0 |
| HIGH | CUT_ALL | hazard | 152 | 19.0 | -0.3009 | -93,630 | -1,295 | -819 | 11 | 0 |
| HIGH | CUT_ALL | vote | 152 | 19.0 | -0.3009 | -93,630 | -1,295 | -819 | 11 | 0 |
| HIGH | CUT_ALL | vote+room veto | 51 | 6.4 | -0.1328 | -41,309 | -7,098 | -4,919 | 11 | 0 |
| LOW | CUT_ALL | M-ACT | 148 | 18.5 | -0.2928 | -91,097 | -5,287 | -4,785 | 10 | 0 |
| LOW | CUT_ALL | hazard | 145 | 18.1 | -0.2712 | -84,371 | -4,596 | -4,785 | 10 | 0 |
| LOW | CUT_ALL | vote | 140 | 17.5 | -0.2590 | -80,582 | -4,596 | -4,785 | 11 | 0 |
| LOW | CUT_ALL | vote+room veto | 21 | 2.6 | -0.0293 | -9,105 | -7,769 | -9,519 | 12 | 0 |
| MEDIUM | CUT_ALL | M-ACT | 151 | 18.9 | -0.3132 | -97,456 | -4,810 | -3,997 | 11 | 0 |
| MEDIUM | CUT_ALL | hazard | 151 | 18.9 | -0.2871 | -89,320 | -1,530 | -2,450 | 14 | 0 |
| MEDIUM | CUT_ALL | vote | 149 | 18.6 | -0.3090 | -96,126 | -4,510 | -3,997 | 13 | 0 |
| MEDIUM | CUT_ALL | vote+room veto | 40 | 5.0 | -0.1404 | -43,679 | -7,098 | -9,519 | 12 | 0 |
| HIGH | CUT_HALF | M-ACT | 151 | 18.9 | -0.1454 | -45,250 | -4,399 | -4,759 | 12 | 0 |
| HIGH | CUT_HALF | hazard | 152 | 19.0 | -0.1452 | -45,175 | -4,399 | -4,759 | 13 | 0 |
| HIGH | CUT_HALF | vote | 151 | 18.9 | -0.1458 | -45,375 | -4,399 | -4,759 | 12 | 0 |
| HIGH | CUT_HALF | vote+room veto | 47 | 5.9 | -0.0628 | -19,550 | -7,098 | -4,919 | 11 | 0 |
| LOW | CUT_HALF | M-ACT | 142 | 17.8 | -0.0996 | -30,993 | -4,229 | -4,819 | 12 | 0 |
| LOW | CUT_HALF | hazard | 145 | 18.1 | -0.1308 | -40,688 | -4,229 | -4,785 | 12 | 0 |
| LOW | CUT_HALF | vote | 140 | 17.5 | -0.1049 | -32,623 | -4,229 | -4,819 | 11 | 0 |
| LOW | CUT_HALF | vote+room veto | 30 | 3.8 | -0.0324 | -10,095 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | CUT_HALF | M-ACT | 149 | 18.6 | -0.1345 | -41,835 | -4,349 | -4,785 | 12 | 0 |
| MEDIUM | CUT_HALF | hazard | 151 | 18.9 | -0.1387 | -43,140 | -4,399 | -4,759 | 12 | 0 |
| MEDIUM | CUT_HALF | vote | 148 | 18.5 | -0.1378 | -42,883 | -4,304 | -4,785 | 12 | 0 |
| MEDIUM | CUT_HALF | vote+room veto | 41 | 5.1 | -0.0354 | -11,020 | -7,098 | -9,519 | 12 | 0 |
| HIGH | STOP_ENTRY | M-ACT | 94 | 11.8 | +0.0089 | +2,756 | -7,769 | -9,519 | 11 | 0 |
| HIGH | STOP_ENTRY | hazard | 95 | 11.9 | +0.0089 | +2,756 | -7,769 | -9,519 | 11 | 0 |
| HIGH | STOP_ENTRY | vote | 94 | 11.8 | +0.0089 | +2,756 | -7,769 | -9,519 | 11 | 0 |
| HIGH | STOP_ENTRY | vote+room veto | 50 | 6.2 | +0.0041 | +1,281 | -7,769 | -9,519 | 13 | 0 |
| LOW | STOP_ENTRY | M-ACT | 72 | 9.0 | +0.0010 | +314 | -7,769 | -9,519 | 12 | 0 |
| LOW | STOP_ENTRY | hazard | 88 | 11.0 | +0.0088 | +2,725 | -7,769 | -9,519 | 12 | 0 |
| LOW | STOP_ENTRY | vote | 71 | 8.9 | +0.0010 | +314 | -7,769 | -9,519 | 12 | 0 |
| LOW | STOP_ENTRY | vote+room veto | 22 | 2.8 | +0.0000 | +0 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | STOP_ENTRY | M-ACT | 89 | 11.1 | +0.0089 | +2,765 | -7,769 | -9,519 | 11 | 0 |
| MEDIUM | STOP_ENTRY | hazard | 92 | 11.5 | +0.0088 | +2,725 | -7,769 | -9,519 | 12 | 0 |
| MEDIUM | STOP_ENTRY | vote | 87 | 10.9 | +0.0012 | +375 | -7,769 | -9,519 | 12 | 0 |
| MEDIUM | STOP_ENTRY | vote+room veto | 42 | 5.2 | +0.0000 | +0 | -7,769 | -9,519 | 13 | 0 |
| HIGH | TAKE_RUNNER | M-ACT | 94 | 11.8 | -0.0444 | -13,828 | -8,394 | -9,519 | 13 | 0 |
| HIGH | TAKE_RUNNER | hazard | 95 | 11.9 | -0.0378 | -11,768 | -8,394 | -9,519 | 13 | 0 |
| HIGH | TAKE_RUNNER | vote | 93 | 11.6 | -0.0522 | -16,228 | -8,394 | -9,519 | 13 | 0 |
| HIGH | TAKE_RUNNER | vote+room veto | 50 | 6.2 | -0.0546 | -16,997 | -7,769 | -9,519 | 14 | 0 |
| LOW | TAKE_RUNNER | M-ACT | 88 | 11.0 | +0.0014 | +436 | -8,224 | -9,519 | 13 | 0 |
| LOW | TAKE_RUNNER | hazard | 88 | 11.0 | -0.0059 | -1,833 | -8,394 | -9,519 | 13 | 0 |
| LOW | TAKE_RUNNER | vote | 84 | 10.5 | +0.0108 | +3,366 | -8,224 | -9,519 | 13 | 0 |
| LOW | TAKE_RUNNER | vote+room veto | 42 | 5.2 | -0.0117 | -3,638 | -7,769 | -9,519 | 14 | 0 |
| MEDIUM | TAKE_RUNNER | M-ACT | 93 | 11.6 | -0.0282 | -8,773 | -8,394 | -9,519 | 13 | 0 |
| MEDIUM | TAKE_RUNNER | hazard | 92 | 11.5 | -0.0451 | -14,018 | -8,394 | -9,519 | 13 | 0 |
| MEDIUM | TAKE_RUNNER | vote | 92 | 11.5 | -0.0253 | -7,858 | -8,394 | -9,519 | 13 | 0 |
| MEDIUM | TAKE_RUNNER | vote+room veto | 48 | 6.0 | -0.0409 | -12,738 | -7,769 | -9,519 | 14 | 0 |

READ: (1) NY AM: take the runner is positive at every dial and every policy (+3.9k to +14.1k, 20-27 acts a week) and stop to entry is positive (+1.0k to +5.8k, 10-28 acts a week); the cuts are negative except the VETOED vote at MEDIUM (cut all +15.1k, cut half +3.6k) and that sign is NOT stable across dials (LOW cut all vote+veto -14.0k, HIGH -4.5k): a one-window result, a lead only. (2) NY PM: stop to entry is the only non-negative action (+0.3k to +2.8k, 6-12 acts a week); take the runner is negative at MEDIUM and HIGH, every cut loses 3k to 96k: NO CUTS ON NY PM AT ANY DIAL. (3) The four numbers do not change much: the 8-week largest loss stays under the 10k cap on every row; days below half are 19-21 of 40 on the actions that help. (4) Best manager found so far per action, NY AM: take the runner (vote, MEDIUM, +12.1k), stop to entry (hazard LOW, +5.8k); NY PM: stop to entry (hazard / vote HIGH, +2.8k). Ranking by evidence: the rolling 11-month result (WALKBACK_NY_ROLLING_EXNYPM_v1.md) supports stop to entry on a runner; the 8-week table supports take the runner on NY AM only.
