# EX_V93_FADEPLATEAU: fade / counter-trend cells whose own neighbours hold AND pass the knock-out rule, top 5 per session (EX-LONB, order 2025Z; research only)

Source: gate tables on file (tape ladP, 1 lot, in-sample; P0 = last 6 months, P1 / P2 the two prior 6-month periods, P3 / P4 older). Fade class = WITH on a reject / false-break / fade / revert / vpin / tape-div module, or INV on a break / follow module (classes from the cell trigger name). Knock-out = P0, P1, P2 > 0 and P1, P2 >= 60% of P0; five-of-five positive; plateau = gate tier PASS (bar boundary x0.98 / x1.02, trigger ladder +-1 and bracket +-1 all hold) or FULL-1 (at most one bracket neighbour fails) AND ZERO trigger-neighbour failures. Rank = P0 (recent first), best cell per distinct trigger/row. DD effect on v93 = exact 1-lot series (TL3_HF_<set>, book MF1) added LINEARLY at 1-6 lots to the exact v93 (+3,773k / DD 30.9k / ww -22.8k / 122.2; layers not re-run), best lots by score, luck = 30 shifts (+-3..31 step 2, bar 27), held-out 10 splits, equal-DD WF(a). DRIFT PERCENTILE is NOT computed here (needs EX-GATE nobook_gates.py per book): requested.

## Counts (fade cells with gate data / knock-out / knock-out + five-of-five + plateau with zero trigger failures)
- Asia: 208 fade cells; knock-out 135; knock-out + plateau + five-of-five 61 (of which exact 1-lot set on file: 0)
- London: 430 fade cells; knock-out 388; knock-out + plateau + five-of-five 35 (of which exact 1-lot set on file: 14)
- NY AM: 68 fade cells; knock-out 63; knock-out + plateau + five-of-five 17 (of which exact 1-lot set on file: 10)
- NY PM: 247 fade cells; knock-out 235; knock-out + plateau + five-of-five 25 (of which exact 1-lot set on file: 13)

## Asia: top 5 fade cells with a plateau
| trigger (row) | class | bracket | tier | trigger nb fail/tested | bracket nb fail/tested | bar fail/tested | worst perturbation net | P0 / P1 / P2 / P3 / P4 ($) | exact set | best lots / income k / DD k / ww k / score | luck of 30 | held-out score / DD | WF(a) | DD effect |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| levels_fib15_break (time_s_10) | FADE(INV follow) | e_t40_s60_T0_cd5 | FULL-1 | 0/0 | 1/4 | 0/? | -3889.0 | 40958 / 26371 / 28964 / 21096 / 10776 | none on file | exact run needed | | | | |
| levels_vwap_reject (dib_240) | FADE | e_t120_s120_T0_cd5 | PASS | 0/2 | 0/2 | 0/? |  | 39709 / 32478 / 30070 / 10483 / 4909 | none on file | exact run needed | | | | |
| levels_vwap_break (time_m_2) | FADE(INV follow) | e_t120_s60_T0_cd5 | PASS | 0/2 | 0/3 | 0/? |  | 22803 / 15998 / 14887 / 11641 / 8701 | none on file | exact run needed | | | | |
| levels_fib5_break (dol_500) | FADE(INV follow) | e_t120_s30_T0_cd5 | FULL-1 | 0/0 | 1/3 | 0/? | -5074.0 | 22599 / 25072 / 13737 / 524 / 4914 | none on file | exact run needed | | | | |
| levels_book_walls_loose_reject_native (dlt_100) | FADE | e_t60_s60_T0_cd5 | PASS | 0/1 | 0/4 | 0/? |  | 19612 / 18601 / 14624 / 7089 / 11644 | none on file | exact run needed | | | | |

## London: top 5 fade cells with a plateau
| trigger (row) | class | bracket | tier | trigger nb fail/tested | bracket nb fail/tested | bar fail/tested | worst perturbation net | P0 / P1 / P2 / P3 / P4 ($) | exact set | best lots / income k / DD k / ww k / score | luck of 30 | held-out score / DD | WF(a) | DD effect |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| levels_stack_reject_native (vsess_200) | FADE | e_t120_s120_T0_cd5 | FULL-1 | 0/0 | 1/2 | 0/? | -17196.0 | 23031 / 19542 / 16853 / 24127 / 1784 | none on file | exact run needed | | | | |
| levels_trendline_reject_native (kagi_14) | FADE | e_t120_s120_T0_cd5 | FULL-1 | 0/0 | 1/2 | 0/? | -14463.0 | 22317 / 24264 / 15276 / 10233 / 1568 | none on file | exact run needed | | | | |
| levels_fib5_reject (time_m_7) | FADE | e_t60_s60_T0_cd5 | PASS | 0/0 | 0/4 | 0/? |  | 18161 / 11954 / 11366 / 15825 / 8801 | LNA10 | x1 / 3832 / 29.6 / -20.9 / 129.4 | 29 | 7 / 7 | 71% | DD -1.3k, ww +1.9k vs v93
| barnative_profile_va_fade (tm10) | FADE | e_t120_s120_T60_cd5 | PASS | 0/1 | 0/2 | 0/? |  | 15104 / 9925 / 9853 / 6125 / 11217 | LNA03 | x1 / 3815 / 32.7 / -25.5 / 116.8 | 8 | 1 / 1 | 43% | DD +1.8k, ww -2.7k vs v93
| levels_opens_false_break_native (vsess_120) | FADE | e_t60_s120_T0_cd5 | PASS | 0/1 | 0/3 | 0/? |  | 14980 / 15519 / 16239 / 9007 / 7752 | LNB02 | x1 / 3819 / 33.1 / -21.6 / 115.3 | 8 | 5 / 3 | 61% | DD +2.2k, ww +1.2k vs v93

Scored plateau fades with an exact set, best 5 by v93 score (London):
| set | trigger | lots | income k | DD k | ww k | score | luck | held-out | WF(a) |
|---|---|---|---|---|---|---|---|---|---|
| LND03 | xmarket_commod_against_CL (rng_28) | x5 | 4107 | 31.4 | -22.0 | 130.8 | 30 | 9 / 3 | 57% |
| LNB10 | xmarket_commod_against_CL (rng_28) | x2 | 3862 | 29.7 | -22.0 | 129.8 | 30 | 6 / 6 | 52% |
| LNA10 | levels_fib5_reject (time_m_7) | x1 | 3832 | 29.6 | -20.9 | 129.4 | 29 | 7 / 7 | 71% |
| LND05 | xmarket_commod_against_CL (rng_28) | x1 | 3820 | 30.9 | -25.1 | 123.7 | 11 | 5 / 4 | 58% |
| LNC07 | levels_fib5_reject (time_m_7) | x1 | 3799 | 30.8 | -20.0 | 123.3 | 20 | 7 / 7 | 61% |

## NY AM: top 5 fade cells with a plateau
| trigger (row) | class | bracket | tier | trigger nb fail/tested | bracket nb fail/tested | bar fail/tested | worst perturbation net | P0 / P1 / P2 / P3 / P4 ($) | exact set | best lots / income k / DD k / ww k / score | luck of 30 | held-out score / DD | WF(a) | DD effect |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| levels_fib60_false_break (pasl_20) | FADE | e_t120_s120_T0_cd5 | PASS | 0/1 | 0/2 | 0/? |  | 53143 / 33927 / 36566 / 24716 / 25451 | none on file | exact run needed | | | | |
| levels_stack_break_native (rng_20) | FADE(INV follow) | e_t120_s120_T0_cd5 | FULL-1 | 0/0 | 1/2 | 0/? | -16324.0 | 50136 / 34411 / 30879 / 5526 / 7649 | none on file | exact run needed | | | | |
| levels_prior_day_false_break (tm30) | FADE | e_t60_s120_T60_cd5 | PASS | 0/1 | 0/3 | 0/? |  | 35259 / 37535 / 22552 / 12775 / 18585 | NMA05 | x1 / 3829 / 30.9 / -23.7 / 124.0 | 25 | 7 / 7 | 58% | DD +0.0k, ww -0.9k vs v93
| levels_opens_false_break_native (time_m_13) | FADE | e_t60_s60_T0_cd5 | PASS | 0/1 | 0/4 | 0/? |  | 21966 / 17524 / 13578 / 12047 / 18004 | NMB10 | x1 / 3841 / 32.3 / -23.9 / 118.8 | 9 | 3 / 3 | 36% | DD +1.4k, ww -1.1k vs v93
| levels_prior_day_break (tm30) | FADE(INV follow) | e_t40_s60_T0_cd5 | PASS | 0/0 | 0/4 | 0/? |  | 13178 / 13714 / 10706 / 934 / 2314 | NMA01 | x3 / 3845 / 30.9 / -22.5 / 124.5 | 26 | 3 / 4 | 41% | DD +0.0k, ww +0.3k vs v93

Scored plateau fades with an exact set, best 5 by v93 score (NY AM):
| set | trigger | lots | income k | DD k | ww k | score | luck | held-out | WF(a) |
|---|---|---|---|---|---|---|---|---|---|
| NMC02 | levels_prior_day_false_break_native (renko_40) | x6 | 3906 | 30.9 | -25.7 | 126.5 | 29 | 4 / 4 | 48% |
| NMA04 | levels_prior_day_false_break (tm30) | x1 | 3861 | 30.9 | -23.6 | 125.0 | 16 | 5 / 5 | 58% |
| NMA02 | levels_prior_day_false_break (tm30) | x1 | 3847 | 30.9 | -23.6 | 124.6 | 24 | 6 / 5 | 45% |
| NMA01 | levels_prior_day_break (tm30) | x3 | 3845 | 30.9 | -22.5 | 124.5 | 26 | 3 / 4 | 41% |
| NMB03 | levels_opens_false_break_native (time_m_13) | x2 | 3885 | 31.2 | -25.9 | 124.5 | 22 | 5 / 4 | 48% |

## NY PM: top 5 fade cells with a plateau
| trigger (row) | class | bracket | tier | trigger nb fail/tested | bracket nb fail/tested | bar fail/tested | worst perturbation net | P0 / P1 / P2 / P3 / P4 ($) | exact set | best lots / income k / DD k / ww k / score | luck of 30 | held-out score / DD | WF(a) | DD effect |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| bands_atrchan_fade_ext (tm60) | FADE | e_t120_s60_T60_cd5 | PASS | 0/1 | 0/3 | 0/? |  | 22053 / 21253 / 15655 / 39657 / 12702 | NPA07 | x1 / 3846 / 33.8 / -21.3 / 113.9 | 5 | 4 / 3 | 48% | DD +2.9k, ww +1.5k vs v93
| tape_div_conf_fade (vol_500) | FADE | e_t120_s30_T60_cd5 | PASS | 0/0 | 0/3 | 0/? |  | 19416 / 32413 / 23380 / 17638 / 34878 | NPA06 | x1 / 3851 / 30.9 / -19.6 / 124.7 | 26 | 6 / 5 | 62% | DD +0.0k, ww +3.2k vs v93
| tape_div_div_fade (urenko_28) | FADE | e_t60_s120_T0_cd5 | FULL-1 | 0/0 | 1/3 | 0/? | -2811.0 | 19318 / 19956 / 12136 / 856 / 24637 | NPB05 | x2 / 3920 / 30.9 / -20.5 / 126.9 | 23 | 7 / 7 | 52% | DD +0.0k, ww +2.3k vs v93
| tape_div_div_fade (time_s_15) | FADE | e_t120_s120_T0_cd5 | FULL-1 | 0/0 | 1/2 | 0/? | -5805.0 | 19301 / 16106 / 14926 / 12195 / 23286 | none on file | exact run needed | | | | |
| tape_vpin_fade_native (time_m_15) | FADE | e_t60_s120_T0_cd5 | PASS | 0/0 | 0/3 | 0/? |  | 18524 / 16278 / 35881 / 9326 / 28023 | NPA09 | x1 / 3838 / 30.8 / -22.9 / 124.8 | 24 | 5 / 4 | 51% | DD -0.1k, ww -0.1k vs v93

Scored plateau fades with an exact set, best 5 by v93 score (NY PM):
| set | trigger | lots | income k | DD k | ww k | score | luck | held-out | WF(a) |
|---|---|---|---|---|---|---|---|---|---|
| NPA02 | bands_avwap0930_fade_0930_native (time_m_10) | x4 | 3916 | 30.0 | -24.6 | 130.5 | 29 | 4 / 4 | 54% |
| NPB03 | bands_avwap0930_fade_0930 (time_m_10) | x5 | 3968 | 30.9 | -25.7 | 128.5 | 27 | 7 / 5 | 57% |
| NPC04 | tape_div_div_fade (time_s_15) | x3 | 3945 | 30.9 | -22.9 | 127.7 | 29 | 7 / 7 | 54% |
| NPB05 | tape_div_div_fade (urenko_28) | x2 | 3920 | 30.9 | -20.5 | 126.9 | 23 | 7 / 7 | 52% |
| NPC01 | levels_fvg5_false_break_native (kagi_28) | x3 | 3918 | 30.9 | -25.8 | 126.9 | 28 | 5 / 4 | 52% |

## READ
- Every session has fade cells that hold on the tape gate and pass the knock-out rule (Asia 61, London 35, NY AM 17, NY PM 25 before collapsing same-trigger duplicates). NY AM is not empty on this table: prior-day false-break (tm30), opens false-break (time_m_13), fib60 false-break (pasl_20).
- On v93 none lowers whole-book DD below 29.6k; the best DD effect is LNA10 (29.6k; needs L2) and NPD12 (NY PM tape_div_div_fade, time_s_15: DD 30.9k, ww -19.4k, held-out 10/10, WF(a) 70%, but luck 18 of 30: fails), then worst-week-only effects: NPA06 ww -19.6k, NPB05 -20.5k, LNC07 -20.0k. Luck >= 27: LND03 30, LNB10 30, NMC02 29, LNA10 29, NPA02 29, NPC04 29, NPC01 28, NPB03 27, NPD19 27.
- Asia fade cells have no exact 1-lot set on file: exact runs and the full neighbour / drift tool are needed (requested).
- Drift percentile, parameter-grid plateau from the cell catalogue (code/hf/cat) and the exact rows are NOT done here.
