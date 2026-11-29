# IRX_FORWARD_ALL: clean forward test of the IR leads (IRX_ agent, 29 Nov 2026, first full page ~13:45Z; research only, nothing bought, nothing live touched)

**UPDATE (order 1447Z item 2): Asia / NY PM / London books with exact-engine rows and Asia build packs are in autopilot/IRX_ASIA_BOOKS.md.**

Labels on every number. **TT-RM** = tick-tape estimator on run-merged prints, 1 lot, $4.84 round trip, 150 ms (IRW method). **1-s quick-sim** = the W-PLAN-AS stage-2 path (1-second bars, target counted when traded through by one tick, entry +1 tick, stop slip 0.25 pt, fee 0.242 pt), **money at 2 lots ($40 per point)**, the same simulator that picked the original books. **Neither is the exact engine**; no exact-engine row was run here. **In-sample / train** = months used for the pick; **forward** = later months not used for any choice. "Full stops" = trades that hit the stop. Verdict rule (as IRV): HOLDS = forward income per month >= 70% of train income per month and net > 0; LOWER = positive but below 70%; LUCK = forward net <= 0.

## PLAIN-WORDS TABLE

| question | answer | basis |
|---|---|---|
| Job A: do the 8 finest bar configs (ur_12, ur_24, cr_16, rg_16, vol_150, dol_150, tik_200, dlt_60) add anything? | **No new lead.** All 26 configs now covered. Of the top-20 lists (8 groups x 20 = 160 picks) only 16 picks at the 2025-09 cut come from the finest bars (13 positive forward, median forward ratio 1.0), 16 at the 2025-06 cut (12 positive), 35 at the earlier cut (4 positive, median -0.7). The only fine-bar NY AM names are rg_16 level-reject (sdx3 rej #3 fade, targets 15-25 / stop 150): full 43 months ratio 3.3-5.5 (TT-RM) / 3.0-5.0 (IR2 scorer), max DD $22-28k, i.e. far below NY09; and vol_150 on-reject fade 4/150 (rank 6-17 on early months, ratio 14.9, then loses $8-10k forward; full 43 months ratio 0.2-0.3 on TT-RM, 1.1-1.8 on the IR2 scorer). | TT-RM, IN-SAMPLE for ranking, FORWARD for the later months |
| Job A: does adding the 8 configs change the wave verdict? | **No.** Pooled top-20 forward, all 26 configs: 88 of 160 positive at the 2025-09 cut (82 with 18 configs), median ratio 10.7 in-sample -> 0.1 forward; 72 of 160 at 2025-06 (64); 42 of 160 at the fold-A cut (52). The ur_64 prior-day reject fade (W1) ranks 7 / 12 / 21 of 6,963 / 6,191 / 4,655 NY AM gate passers (60-min exit) at the three cuts and still holds forward (15.8 / 13.3 on fold B and 2025-06 cuts) = LOWER than NY09 on the IR2 scorer, unchanged. | TT-RM, FORWARD |
| Job B: with selection redone using months through 2025-06 or through 2025-09 only, would the same books have been picked? | **Mostly not.** Of the 40 original books only 16 (cut 2025-06) and 17 (cut 2025-09) have ANY bracket that passes the gates at the cut, and only 7 / 4 pass at their own original bracket. NY09's cell passes at both cuts but with 6/150 (rank 35 of 1,032 and 12 of 1,319 NY AM gate passers), not 4/150. NY01, NY07, NY10, AS04 pass at both cuts; NY06 only at 2025-09 (6/150, rank 34); **AS01, AS02, NY05 never pass stage 1** (consistent with the LUCK verdicts IRV gave AS02 / NY05); NP03 only at 2025-06 (fails forward); NP06 only at 2025-09 (4/150 rank 6, forward ratio 0.8, DD $11.9k, 4 stops). | 1-s quick-sim, selection TRAIN only |
| Job B: how did the books it WOULD have picked (top 10 per session by the original order) do forward? | **Asia is the only session that beats the chance replicates at both cuts** (8 of 10 and 6 of 10 positive vs 0-4 of 10 in every shuffled replicate). NY AM: 6 of 10 at the 2025-06 cut (shuffled 1-4), but 4 of 10 at 2025-09 (shuffled 2-6) = NOT separable from chance there. London (4 of 10 both cuts) and NY PM (0 and 6) = at chance level. All 40: 18 positive at the 2025-06 cut and 20 at 2025-09, against 8-12 and 10-15 in the three shuffled replicates. | 1-s quick-sim, FORWARD, 2 lots |
| Job B: per original book verdict, clean selection | NY01 HOLDS (4/150 at 2025-06 rank 9, ratio 8.6, 0 full stops; 8/150 at 2025-09 rank 8, ratio 2.9); NY07 HOLDS (4/150 rank 26 / 11, ratio 4.3 / 3.6); NY10 HOLDS (8/150, rank 40 / 20, ratio 3.0 / 2.5); **NY09 HOLDS at 2025-06 (6/150 ratio 3.9, income $1,338 vs $1,587 per month) and LOWER at 2025-09 (6/150 ratio 2.4, income $1,048 vs $1,688)**; NY06 HOLDS at 2025-09 only; AS04 HOLDS both; NP06 HOLDS at 2025-09 (ratio 0.8, weak); AS01 / AS02 / NY05 never selected (no stage-1 pass). Verdict on the earlier IRV claim: the books that held (NY09, NY07, NY06, NY01, NY10) hold again under a clean selection, but not as the top picks and not at the published brackets. | 1-s quick-sim, FORWARD |

(The table above mixes two methods on purpose and says which is which; no row is an exact-engine result.)

## 1. Job A: the 8 finest bar configs and the 26-config forward cuts

Method. The IRW wave code (code/irw/IRV_run.py: same bars, 230 trigger sets, with / fade, three entry orders, both exits, 150 ms, brackets T 4/8/15/25 x S 100/150 as IRV) was run for the 8 finest configs in 16 trigger chunks each (128 tasks): 80 on server C (77 processes), 48 on server D (38 processes). Then IRV_forward.py (unchanged) was run over all 26 configs (the 18 stored IRV files plus the 8 new ones) at the three cuts (code/irx/IRX_forward_report.py).
Bookkeeping. (a) A chunked run of ur_64 (chunk 0 of 16, 14 trigger sets, 1,344 cells x 4 sessions x 43 months) reproduces the stored whole-config IRV file with 0 mismatches in fills, net and per-day net. (b) The four fine-bar cells I replayed trade by trade (code/irx/IRX_recount.py, 3 conventions, both exits): trade counts equal the IRW scorer's fills on all 8 rows (e.g. rg_16 sdx3 rej#3 stop-market 25/150 60-min: 1,740 = 1,740), net from the scorer, the per-day table and the trade log equal ($131,423 all three), net = gross - slippage - $4.84 on every trade (max error 0.0), no overlapping trades, no duplicate fill times. (c) 8 configs x 16 chunks all finished (128 of 128 logs end in DONE). Results: irx/IRV_forward_all_{24,27,30}.csv, irx/IRV_forward_top20_*.csv, irx/fwd_report_*.txt, irx/trades_FINE.pkl.

| cut (train through) | pooled top-20, 8 groups: positive forward (26 configs / old 18) | median ratio in-sample -> forward | picks from the 8 fine configs | of those positive |
|---|---|---|---|---|
| fold A (2025-03), test 2025-04..2026-10 | 42 / 52 | 16.8 -> -0.6 | 35 | 4 |
| 2025-06 | 72 / 64 | 11.5 -> -0.1 | 16 | 12 |
| 2025-09 | 88 / 82 | 10.7 -> 0.1 | 16 | 13 |

Reading. Adding the finest bars adds 14,974 gate-passing cells (about 27% more) and does not change the shape: the in-sample ratios of the top lists are 9-17 and decay to about 0 forward at every cut. Pooled over all gate passers the fine bars are positive forward in 47% of cells (other bars 43%), median forward ratio -0.07 (others -0.18): no edge from going finer. NY AM fine-bar picks: none beats NY09 (rg_16 level-reject fade has DD $22-25k over 43 months; vol_150 on-reject is a clean example of selection luck: top-17 on the early months, forward net -$8k to -$10k, full-period ratio 0.3). Per-session counts (cut 2025-09): Asia bell 11 / m60 9, London 6 / 9, NY AM 15 / 14, NY PM 13 / 11 of 20 positive; NY AM and NY PM remain the better sessions (medians 0.5-0.7).

## 2. Job B: clean forward test of the ORIGINAL IR ranking

Method (what was re-run). The W-PLAN-AS chain on the stored library (396 event files now, 395 in the original page): stage 1 (code/th_planas/ir1.py logic, moved to the cut by code/irx/IRX_s1.py: window 6 months and the last 3 months counted back from the cut; reproduces the stored stage-1 files exactly on the two files tested, 7,680 rows, 0 differences), screen n >= 60, mean > 0, t >= 2, last 3 months > 0 (ir_screen.py), stage 2 one-position trades (ir2.py, causal, so cutting by entry date is exact), scorecard (ir3 logic, code/irx/IRX_s3.py: only trades entered before the cut, folds A / B at the same 56 / 44 split of the training months (B starts 2024-07 for the 2025-06 cut, 2024-09 for 2025-09), last 6 / 3 months back from the cut), gates (net > 0, both folds > 0, last 6 and 3 months > 0, walk-forward >= 0.58, through-2-ticks > 0). Pick order = the IR_FIRST_LOOK order: fewest full stops per 100, then max DD, then net; top 10 per session; duplicates (same trade series) dropped. Run on the real pool AND the 3 same-day shuffled replicates (same chance charge), at both cuts. Check: the same rule on the full history returns 32 of the 40 original book rows (8 of 10 in each session). Server C ran the whole chain (77 processes stage 1); server D ran job A and the tape. Money 2 lots.

### 2a. Chance-charged gate counts (counts of combinations; real vs three shuffled replicates)

| gate (cut c06) | pool | Asia | London | NY PM | NY AM |
|---|---|---|---|---|---|
| stage-1 pass | REAL | 6567 | 5932 | 3079 | 4732 |
|  | shuffled 1 | 3757 | 6644 | 3752 | 4377 |
|  | shuffled 2 | 3860 | 6469 | 3713 | 4739 |
|  | shuffled 3 | 3742 | 6770 | 3765 | 4108 |
| all gates | REAL | 3273 | 1020 | 642 | 1129 |
|  | shuffled 1 | 617 | 1252 | 682 | 700 |
|  | shuffled 2 | 595 | 1255 | 776 | 608 |
|  | shuffled 3 | 597 | 1145 | 714 | 521 |
| gates + <=1 full stop per 100 | REAL | 627 | 252 | 23 | 71 |
|  | shuffled 1 | 176 | 269 | 29 | 39 |
|  | shuffled 2 | 188 | 256 | 24 | 33 |
|  | shuffled 3 | 168 | 230 | 27 | 18 |
| gates + <=2 per 100 | REAL | 1216 | 488 | 89 | 163 |
|  | shuffled 1 | 275 | 578 | 93 | 123 |
|  | shuffled 2 | 276 | 551 | 98 | 115 |
|  | shuffled 3 | 283 | 489 | 96 | 85 |
| gates + session-benchmark | REAL | 62 | 252 | 0 | 3 |
|  | shuffled 1 | 0 | 347 | 0 | 0 |
|  | shuffled 2 | 4 | 265 | 0 | 0 |
|  | shuffled 3 | 1 | 252 | 0 | 0 |

| gate (cut c09) | pool | Asia | London | NY PM | NY AM |
|---|---|---|---|---|---|
| stage-1 pass | REAL | 4647 | 5467 | 5984 | 6730 |
|  | shuffled 1 | 4635 | 11839 | 7955 | 3939 |
|  | shuffled 2 | 5437 | 12191 | 8013 | 4182 |
|  | shuffled 3 | 4736 | 12253 | 7832 | 3554 |
| all gates | REAL | 1615 | 1235 | 872 | 1442 |
|  | shuffled 1 | 499 | 2106 | 1511 | 637 |
|  | shuffled 2 | 610 | 2040 | 1608 | 493 |
|  | shuffled 3 | 533 | 2080 | 1504 | 405 |
| gates + <=1 full stop per 100 | REAL | 336 | 349 | 39 | 44 |
|  | shuffled 1 | 115 | 395 | 33 | 27 |
|  | shuffled 2 | 160 | 411 | 29 | 19 |
|  | shuffled 3 | 147 | 428 | 50 | 19 |
| gates + <=2 per 100 | REAL | 584 | 639 | 151 | 141 |
|  | shuffled 1 | 202 | 951 | 171 | 105 |
|  | shuffled 2 | 252 | 950 | 156 | 67 |
|  | shuffled 3 | 228 | 1013 | 175 | 69 |
| gates + session-benchmark | REAL | 11 | 191 | 0 | 7 |
|  | shuffled 1 | 0 | 283 | 0 | 0 |
|  | shuffled 2 | 1 | 241 | 0 | 0 |
|  | shuffled 3 | 0 | 253 | 0 | 0 |

Reading: Asia is above chance at every gate and both cuts (all gates 3,273 vs about 600 at the 2025-06 cut, 1,615 vs 500-610 at 2025-09; with <= 1 full stop 627 vs 168-188 and 336 vs 115-160). NY AM is above chance at the gates (1,129 vs 521-700; 1,442 vs 405-637) and at <= 1 stop (71 vs 18-39; 44 vs 19-27), about 2x. London and NY PM are at chance (shuffled counts equal or higher). The session-benchmark gate leaves London only (real 252 / 191 vs shuffled 252-347 / 241-283): nothing new there.

### 2b. Forward result of the picks (top 10 per session, 40 books per pool)

Cut 2025-06 (forward 2025-07..2026-10, 16 months):

| pool (40 picks = top 10 x 4 sessions) | positive in forward | HOLDS | LOWER | LUCK | median train ratio | median forward ratio | total forward net $ |
|---|---|---|---|---|---|---|---|
| REAL | 18 of 40 | 7 | 11 | 22 | 3.5 | -0.33 | -168452 |
| shuffled 1 | 8 of 40 | 1 | 7 | 32 | 3.9 | -0.50 | -561692 |
| shuffled 2 | 12 of 40 | 4 | 8 | 28 | 3.2 | -0.34 | -333180 |
| shuffled 3 | 9 of 40 | 6 | 3 | 31 | 3.3 | -0.42 | -364602 |

| session | REAL positive of 10 | REAL median fwd ratio | shuffled positive of 10 (3 replicates) | shuffled median fwd ratio |
|---|---|---|---|---|
| Asia | 8 | 0.33 | 1, 4, 0 | -0.66 |
| London | 4 | -0.40 | 2, 3, 4 | -0.33 |
| NY AM | 6 | 0.52 | 2, 4, 1 | -0.33 |
| NY PM | 0 | -0.58 | 3, 1, 4 | -0.38 |

Cut 2025-09 (forward 2025-10..2026-10, 13 months):

| pool (40 picks = top 10 x 4 sessions) | positive in forward | HOLDS | LOWER | LUCK | median train ratio | median forward ratio | total forward net $ |
|---|---|---|---|---|---|---|---|
| REAL | 20 of 40 | 11 | 9 | 20 | 3.1 | -0.02 | -46916 |
| shuffled 1 | 15 of 40 | 5 | 10 | 25 | 3.0 | -0.33 | -179664 |
| shuffled 2 | 10 of 40 | 2 | 8 | 30 | 3.4 | -0.69 | -561303 |
| shuffled 3 | 10 of 40 | 7 | 3 | 30 | 2.8 | -0.56 | -545828 |

| session | REAL positive of 10 | REAL median fwd ratio | shuffled positive of 10 (3 replicates) | shuffled median fwd ratio |
|---|---|---|---|---|
| Asia | 6 | 0.14 | 0, 0, 0 | -0.53 |
| London | 4 | -0.33 | 3, 1, 4 | -0.52 |
| NY AM | 4 | -0.30 | 6, 5, 2 | -0.22 |
| NY PM | 6 | 0.19 | 6, 4, 4 | -0.08 |

Reading. Real picks beat the shuffled picks on count of positive books (18 and 20 of 40 vs 8-12 and 10-15) and on the number of HOLDS (7 and 11 vs 1-6 and 2-7), but only about half are positive at all; London has median forward ratios below zero at both cuts, the same as chance, and NY PM is 0 of 10 at 2025-06 but 6 of 10 at 2025-09 (shuffled 4-6). The ordering "fewest full stops first" is a weak ranking: the median forward ratio of the picks is 0.1-0.3 in Asia at both cuts and 0.5 in NY AM at 2025-06, but -0.3 in NY AM at 2025-09.

### 2c. NY AM top 10 that clean selection would have made

Cut 2025-06:

| # | cell (bar / trigger / variant) | way | T/S | train trades | train net $ | train DD $ | train full stops | train ratio | fwd trades | fwd net $ | fwd DD $ | fwd full stops | fwd ratio | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | med_qmid_B080|momentum_er|trend_z | with | 4/90 | 281 | 28980 | -2438 | 0 | 11.9 | 186 | 5470 | -6093 | 5 | 0.9 | LOWER |
| 2 | med_qmid_B080|momentum_er|trend_z | with | 4/120 | 281 | 28980 | -2438 | 0 | 11.9 | 186 | 15190 | -4369 | 1 | 3.5 | HOLDS |
| 3 | med_qmid_B080|momentum_er|trend_z | with | 4/150 | 281 | 28980 | -2438 | 0 | 11.9 | 186 | 13990 | -5569 | 1 | 2.5 | HOLDS |
| 4 | time_m_120|pullback_ema|depth_native | fade | 4/150 | 297 | 13415 | -10033 | 0 | 1.3 | 155 | -12760 | -21596 | 0 | -0.6 | LUCK |
| 5 | time_m_120|pullback_ema|depth_native | fade | 4/150 | 305 | 11428 | -10391 | 0 | 1.1 | 165 | -11257 | -21446 | 0 | -0.5 | LUCK |
| 6 | time_m_45|bands_donchian|break_native | fade | 4/150 | 450 | 25264 | -9887 | 1 | 2.6 | 286 | -11778 | -16142 | 5 | -0.7 | LUCK |
| 7 | lbrk_3_20|trend_ma_ema|cross_native | fade | 4/150 | 386 | 24054 | -7807 | 1 | 3.1 | 239 | -2544 | -14002 | 4 | -0.2 | LUCK |
| 8 | tick_5000|bands_avwap0830|break_0830 | with | 4/150 | 1013 | 51784 | -9882 | 3 | 5.2 | 647 | 2257 | -15212 | 9 | 0.1 | LOWER |
| 9 | vrb_70000|trend_ma_ema|price_native | with | 4/150 | 326 | 15964 | -10305 | 1 | 1.5 | 194 | 21862 | -2528 | 0 | 8.6 | HOLDS |
| 10 | vrb_70000|trend_ma_ema|price_native | with | 6/150 | 325 | 27244 | -9425 | 1 | 2.9 | 194 | 20772 | -7769 | 2 | 2.7 | HOLDS |

Cut 2025-09:

| # | cell (bar / trigger / variant) | way | T/S | train trades | train net $ | train DD $ | train full stops | train ratio | fwd trades | fwd net $ | fwd DD $ | fwd full stops | fwd ratio | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | lbrk_3_20|trend_ma_ema|cross | with | 4/150 | 506 | 24452 | -10991 | 0 | 2.2 | 251 | -14800 | -23025 | 5 | -0.6 | LUCK |
| 2 | lbrk_3_20|trend_ma_ema|cross | with | 6/150 | 493 | 37538 | -12548 | 1 | 3.0 | 246 | -3321 | -16332 | 6 | -0.2 | LUCK |
| 3 | lbrk_3_20|trend_ma_ema|cross | with | 8/150 | 481 | 60804 | -9868 | 1 | 6.2 | 239 | -9604 | -22813 | 9 | -0.4 | LUCK |
| 4 | swing_atr_0.25|bands_keltner|break | with | 4/150 | 345 | 24320 | -8545 | 1 | 2.8 | 139 | -3916 | -10091 | 3 | -0.4 | LUCK |
| 5 | lbrk_3_10|book_ice|fade_native | with | 4/150 | 627 | 21301 | -9525 | 2 | 2.2 | 123 | 5949 | -5869 | 1 | 1.0 | LOWER |
| 6 | time_m_4|levels_fvg5|break_native | with | 4/150 | 1197 | 51033 | -16524 | 5 | 3.1 | 507 | -20738 | -26309 | 9 | -0.8 | LUCK |
| 7 | lbrk_3_20|trend_ma_ema|cross | with | 10/150 | 472 | 69901 | -13559 | 2 | 5.2 | 236 | -25304 | -39918 | 14 | -0.6 | LUCK |
| 8 | vrb_70000|trend_ma_ema|price_native | with | 8/150 | 360 | 36115 | -11026 | 2 | 3.3 | 156 | 22140 | -7609 | 3 | 2.9 | HOLDS |
| 9 | vrb_70000|trend_ma_ema|price_native | with | 10/150 | 358 | 51915 | -10873 | 2 | 4.8 | 156 | 19390 | -9285 | 5 | 2.1 | HOLDS |
| 10 | swing_atr_0.25|bands_keltner|break | with | 6/150 | 345 | 33620 | -11522 | 2 | 2.9 | 139 | 6724 | -8011 | 3 | 0.8 | LOWER |

Cut 2025-09 NY AM is the weak spot: four of the ten picks are one ma_ema cross family (lbrk_3_20, brackets 4 to 10 / 150) that loses forward. The only picks that hold at both cuts are the vrb_70000 ma_ema price_native family (the original NY01-NY04 duplicates; 4/150 and 6/150 at 2025-06 ranks 9-10, 8/150 and 10/150 at 2025-09 ranks 8-9) and the med_qmid_B080 momentum_er trend_z family at 2025-06.

### 2d. Asia top 10

Cut 2025-06:

| # | cell (bar / trigger / variant) | way | T/S | train trades | train net $ | train DD $ | train full stops | train ratio | fwd trades | fwd net $ | fwd DD $ | fwd full stops | fwd ratio | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tsf_10_120|trend_ma_kama|price_native | with | 4/90 | 254 | 18661 | -2239 | 0 | 8.3 | 227 | 6553 | -7239 | 4 | 0.9 | LOWER |
| 2 | tsf_10_120|trend_ma_kama|price_native | with | 4/120 | 254 | 18661 | -2239 | 0 | 8.3 | 226 | 1602 | -10767 | 4 | 0.1 | LOWER |
| 3 | tsf_10_120|trend_ma_kama|price_native | with | 4/150 | 254 | 18661 | -2239 | 0 | 8.3 | 225 | 2822 | -14367 | 3 | 0.2 | LOWER |
| 4 | tsf_10_120|trend_ma_kama|price_native | with | 8/90 | 245 | 40698 | -2337 | 0 | 17.4 | 223 | 2861 | -20275 | 12 | 0.1 | LOWER |
| 5 | tsf_10_120|trend_ma_kama|price_native | with | 8/120 | 245 | 40698 | -2337 | 0 | 17.4 | 221 | -12159 | -32896 | 12 | -0.4 | LUCK |
| 6 | tsf_10_120|trend_ma_kama|price_native | with | 8/150 | 245 | 40698 | -2337 | 0 | 17.4 | 219 | -21690 | -40026 | 11 | -0.5 | LUCK |
| 7 | tsf_10_120|trend_ma_kama|price_native | with | 6/90 | 249 | 30010 | -2434 | 0 | 12.3 | 225 | 16402 | -9938 | 6 | 1.7 | HOLDS |
| 8 | tsf_10_120|trend_ma_kama|price_native | with | 6/120 | 249 | 30010 | -2434 | 0 | 12.3 | 224 | 8972 | -13538 | 6 | 0.7 | LOWER |
| 9 | tsf_10_120|trend_ma_kama|price_native | with | 6/150 | 249 | 30010 | -2434 | 0 | 12.3 | 223 | 7791 | -17138 | 5 | 0.5 | LOWER |
| 10 | tsf_10_120|trend_ma_kama|price | with | 4/90 | 265 | 18265 | -2682 | 0 | 6.8 | 247 | 10699 | -9656 | 4 | 1.1 | HOLDS |

Cut 2025-09:

| # | cell (bar / trigger / variant) | way | T/S | train trades | train net $ | train DD $ | train full stops | train ratio | fwd trades | fwd net $ | fwd DD $ | fwd full stops | fwd ratio | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | tsf_10_120|trend_ma_kama|price_native | with | 4/90 | 281 | 19110 | -2239 | 0 | 8.5 | 200 | 6104 | -7239 | 4 | 0.8 | HOLDS |
| 2 | tsf_10_120|trend_ma_kama|price_native | with | 4/120 | 281 | 19110 | -2239 | 0 | 8.5 | 199 | 1154 | -10767 | 4 | 0.1 | LOWER |
| 3 | tsf_10_120|trend_ma_kama|price_native | with | 4/150 | 281 | 19110 | -2239 | 0 | 8.5 | 198 | 2373 | -14367 | 3 | 0.2 | LOWER |
| 4 | tsf_10_120|barnative_avwap|cross | with | 8/120 | 221 | 32851 | -2957 | 0 | 11.1 | 193 | 7192 | -10761 | 7 | 0.7 | LOWER |
| 5 | tsf_10_120|barnative_avwap|cross | with | 8/150 | 221 | 32851 | -2957 | 0 | 11.1 | 191 | 13951 | -13062 | 4 | 1.1 | HOLDS |
| 6 | mrenko_56|momentum_willr|break_native | with | 4/120 | 281 | 20810 | -3146 | 0 | 6.6 | 294 | -10266 | -25603 | 9 | -0.4 | LUCK |
| 7 | mrenko_56|momentum_willr|break_native | with | 4/150 | 281 | 20810 | -3146 | 0 | 6.6 | 290 | -14377 | -29715 | 7 | -0.5 | LUCK |
| 8 | tick_5000|xmarket_commod|with_CL | fade | 4/120 | 219 | 15520 | -3726 | 0 | 4.2 | 263 | -2646 | -11473 | 4 | -0.2 | LUCK |
| 9 | tick_5000|xmarket_commod|with_CL | fade | 4/150 | 219 | 15520 | -3726 | 0 | 4.2 | 262 | -7306 | -16133 | 3 | -0.5 | LUCK |
| 10 | vsess_30|trend_ma_ema|cross | with | 4/120 | 269 | 13386 | -3874 | 0 | 3.5 | 180 | 7518 | -4369 | 2 | 1.7 | HOLDS |

### 2e. The original books under clean selection (cell passes stage 1 / gates at the cut? where does its best bracket rank? forward result)

| book | cut | passed stage 1 at the cut | original bracket passes gates | rank of best bracket among session gate passers | best bracket T/S | train ratio | fwd net $ | fwd DD $ | fwd full stops | fwd ratio | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | c06 | yes (16 combos, 16 pass gates) | no (combo not scored) | 35 of 1032 | 6/150 | 4.4 | 21411 | -5559 | 4 | 3.9 | HOLDS |
| IR_NY09 | c09 | yes (13 combos, 13 pass gates) | no (combo not scored) | 12 of 1319 | 6/150 | 5.2 | 13617 | -5789 | 4 | 2.4 | LOWER |
| IR_NY06 | c06 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_NY06 | c09 | yes (9 combos, 7 pass gates) | no (combo not scored) | 34 of 1319 | 6/150 | 1.0 | 23956 | -6910 | 2 | 3.5 | HOLDS |
| IR_NY01 | c06 | yes (7 combos, 7 pass gates) | yes | 9 of 1032 | 4/150 | 1.5 | 21862 | -2528 | 0 | 8.6 | HOLDS |
| IR_NY01 | c09 | yes (5 combos, 5 pass gates) | no (combo not scored) | 8 of 1319 | 8/150 | 3.3 | 22140 | -7609 | 3 | 2.9 | HOLDS |
| IR_NY07 | c06 | yes (10 combos, 5 pass gates) | yes | 26 of 1032 | 4/150 | 2.9 | 25632 | -6020 | 2 | 4.3 | HOLDS |
| IR_NY07 | c09 | yes (16 combos, 14 pass gates) | yes | 11 of 1319 | 4/150 | 3.5 | 21904 | -6020 | 2 | 3.6 | HOLDS |
| IR_NY10 | c06 | yes (24 combos, 3 pass gates) | no | 40 of 1032 | 8/150 | 3.7 | 32169 | -10611 | 6 | 3.0 | HOLDS |
| IR_NY10 | c09 | yes (7 combos, 3 pass gates) | no (combo not scored) | 20 of 1319 | 8/150 | 4.1 | 26730 | -10611 | 6 | 2.5 | HOLDS |
| IR_NY05 | c06 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_NY05 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_NY08 | c06 | yes (2 combos, 1 pass gates) | no (combo not scored) | 538 of 1032 | 15/90 | 2.7 | 5016 | -16565 | 43 | 0.3 | LOWER |
| IR_NY08 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_AS02 | c06 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_AS02 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_AS01 | c06 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_AS01 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_AS04 | c06 | yes (26 combos, 23 pass gates) | yes | 26 of 3002 | 4/120 | 5.0 | 16380 | -5937 | 3 | 2.8 | HOLDS |
| IR_AS04 | c09 | yes (35 combos, 30 pass gates) | yes | 13 of 1436 | 4/120 | 5.7 | 13639 | -5937 | 3 | 2.3 | HOLDS |
| IR_NP03 | c06 | yes (4 combos, 4 pass gates) | no (combo not scored) | 220 of 588 | 4/45 | 5.6 | -1242 | -7326 | 12 | -0.2 | LUCK |
| IR_NP03 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |
| IR_NP06 | c06 | yes (19 combos) | no | not a gate passer | - | - | - | - | - | - | NOT PICKED |
| IR_NP06 | c09 | yes (5 combos, 2 pass gates) | yes | 6 of 822 | 4/150 | 2.4 | 9717 | -11855 | 4 | 0.8 | HOLDS |
| IR_NP01 | c06 | yes (16 combos) | no | not a gate passer | - | - | - | - | - | - | NOT PICKED |
| IR_NP01 | c09 | yes (27 combos, 9 pass gates) | no | 19 of 822 | 10/150 | 2.0 | 30457 | -6969 | 1 | 4.4 | HOLDS |
| IR_LO09 | c06 | yes (5 combos, 3 pass gates) | no (combo not scored) | 170 of 945 | 25/150 | 2.1 | 22001 | -15512 | 9 | 1.4 | HOLDS |
| IR_LO09 | c09 | NO (no combination of this cell passed) | - | - | - | - | - | - | - | - | NOT PICKED |

Notes: "rank ... of N" = rank among the session's deduplicated gate passers in the pick order, not among all combinations. "original bracket passes gates: no (combo not scored)" means that exact bracket did not pass stage 1 at the cut while other brackets of the same cell did. Forward windows are 16 / 13 months; forward ratios are net over weekly max DD of that window (short windows, a single stop sets the DD).

## 3. Bookkeeping checks (as AUD_NUMBERS_AFTER_BUG)

| check | result |
|---|---|
| Stage 1 reproduces the stored stage-1 file | 2 files, 7,680 rows, 0 differences in n, sum |
| Job A chunked run vs stored whole-config run | ur_64 chunk 0/16: 1,344 cells, 0 mismatches |
| Job A fine-bar cells replayed trade by trade | counts, net (scorer = per-day = trade log), net = gross - slip - $4.84 (0.0 error), 0 overlaps, 0 duplicate fill times on 24 trade sets |
| Job B picks (320 picks over 4 pools x 2 cuts) | stop trades = -S - 0.25 - 0.242 and target trades = T - 0.242 pt to 0.0 error; 0 overlapping trades; trade count before the cut = scorecard count on all 320; fold A + fold B = total on all 320; 1 duplicate entry second in one shuffled-pool pick (a trade exiting in the second the next one enters, not an overlap) |
| Rule reproduction | same gates + order on the full history return 32 of the 40 original books |
| Not checked | exact engine; the build's all-day pre-market bar row for W1; TT-IR2 tick-tape re-scoring of the new picks (only the 1-s quick-sim was run for job B) |

## 4. What this changes

1. The wave leads (fine bars included) stay LEADS at the level IRV gave: nothing in the 8 finest configs beats NY09 and the forward decay of the pooled top-20 is the same (about 100%).
2. The original IR ranking survives a clean re-selection only in part: the Asia and NY AM "wide stop, small target" families carry above-chance counts and above-chance forward picks; London and NY PM do not. NY09 would have been found (cell passes at both cuts) but not at the 4/150 bracket and not as a top-10 book; its forward income per month is about 0.8x (2025-06) and 0.6x (2025-09) of the train rate = HOLDS then LOWER on this simulator. The IRV verdict "NY09 HOLDS" therefore stands on the shared-bracket test but is softer under a clean pick at 2025-09.
3. AS02 and NY05 never pass the stage-1 screen at either cut: they would not have been chosen (LUCK stands).
4. Files: irx/IRX_picks_all.csv (320 picks incl. shuffled pools), irx/IRX_orig_books_all.csv (the 40 original books x 2 cuts), irx/b/counts_*.csv, irx/IRV_forward_*.csv, irx/fwd_report_*.txt, code/irx/*.
