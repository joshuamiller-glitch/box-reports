# EX-GATE: gates on the OTHER fades (order of 3 Dec 21:50Z; trigger definitions from the cell files, EX-LONB's FADEPLATEAU table)

Labels: tape estimator (ko_sf / hf_core path, 1 lot, $4.84, in-sample, the bar row and filter of the cell file), cells from session_proc/EX_V93_FADEPLATEAU_cells.csv (best plateau cell per trigger / row; definition = row, LAD base tag, filter variant, bracket), code code/gate/v93_fade2_run.py / v93_fade2_read.py. Each cell: real P0..P4, knock-out by HALF-YEAR (H0 2026-04-30..10-30, H1 2025-10-30..2026-04-29, H2 2025-04-30..10-29, H3, H4; rule: H0, H1, H2 > 0 and H1, H2 >= 60% of H0; tape trade list), own 72-bracket grid (rank / % of the best bracket / brackets positive in >= 4 of 5 periods), bracket neighbours (one step of target / stop), trigger neighbours (gate.trig_neighbours: one step of the trigger parameter) and row neighbours (adjacent numeric bar rows), each counted as 'holds' if >= 4 of 5 periods positive and net > 0; drift percentile (random-trigger draws A, same side B random side, C always long; 60 draws). Reproduction check = tape P0..P4 against the cell file's P0..P2.

## Table
| Session | Cell (row, trigger, bracket) | Reproduction | Half-years H0..H4 (k$) | Knock-out | Own grid rank / % of best / plateau | Bracket nb | Trigger nb | Row nb | Drift A/B/C | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| Asia | dib_240 levels_vwap_reject e_t120_s30_T0 | P0..P2 36.5 / 32.9 / 30.7 vs file 34.4 / 48.7 / 30.6 (P1 lower) | 34.6 / 47.3 / 23.1 / 10.4 / 16.0 | PASS (keep 1.37 / 0.67) | 1 / 100% / 11 | 3/3 | 2/2 | 1/1 | 100/100/100 | HOLDS: full gate pass |
| Asia | time_s_10 levels_fib15_break INV e_t120_s120_T0 | exact (52.0 / 31.6 / 40.2) | 76.8 / 26.5 / 12.1 / 5.7 / 6.5 | FAIL (H1 = 35% of H0) | 1 / 100% / 14 | 2/2 | none | 1/1 | 100/100/100 | gate holds, knock-out fails |
| London | vsess_200 levels_stack_reject_native e_t120_s120_T0 (needs L2_ofi5) | PARTIAL (P1 3.3k vs file 37.3k; L2 reader) | 9.0 / 9.6 / 10.5 / 1.5 / 0.6 | PASS (keep 1.07 / 1.17) | 1 / 100% / 1 | 0/2 | 0/2 | 1/2 | 83/87/73 | island: no plateau (1 bracket), drift weak |
| London | kagi_14 levels_trendline_reject_native e_t120_s120_T0 | exact | 22.3 / 14.2 / 24.3 / -2.1 / -0.1 | PASS | 3 / 62% / 6 | 1/2 | none | 2/2 | 93/97/92 | thin: plateau 6, P3 / P4 flat; marginal |
| London | tm10 barnative_profile_va_fade (LNA03) e_t120_s120_T60 | exact | 14.6 / 17.7 / 1.3 / 12.5 / 6.4 | FAIL (H2 9%) | 1 / 100% / 24 | 2/2 | 1/1 | none | 100/98/98 | knock-out fails (v93 luck 8) |
| NY AM | pasl_20 levels_fib60_false_break e_t120_s120_T0 | exact (53.7 vs 53.1 ...) | 56.1 / 40.2 / 34.7 / 25.7 / 16.2 | PASS (keep 0.72 / 0.62) | 2 / 99% / 26 | 2/2 | 1/1 | 1/1 | 100/100/100 | HOLDS: full gate pass |
| NY AM | tm30 levels_prior_day_false_break e_t60_s120_T60 (NMA02 / NMA04 / NMA05 family) | exact | 35.1 / 44.2 / 19.7 / 9.8 / 18.4 | FAIL (H2 = 56% of H0) | 3 / 92% / 23 | 3/3 | 1/1 | none | 100/100/100 | gate holds, knock-out misses by 4 points |
| NY AM | time_m_13 levels_opens_false_break_native e_t60_s60_T0 (NMB03 / NMB10) | exact | 20.8 / 15.9 / 15.2 / 14.2 / 16.7 | PASS (keep 0.76 / 0.73) | 6 / 75% / 37 | 4/4 | 1/1 | 2/2 | 100/100/100 | HOLDS: full gate pass; exact v93 rows have luck 9 (EX-LONB) |
| NY PM | tm60 bands_atrchan_fade_ext e_t120_s60_T60 (NPA07) | exact | 24.0 / 6.9 / 33.6 / 27.2 / 19.5 | FAIL (H1 29%) | 1 / 100% / 15 | 3/3 | 1/1 | none | 100/100/100 | knock-out fails (v93 luck 5) |
| NY PM | vol_500 tape_div_conf_fade e_t120_s30_T60 (NPA06) | NOT reproduced (P0 -22.6k vs file +19.4k: bar row scale) | not valid | n/a | rank 6 / 49% / 9 | 2/3 | 0/0 | 0/2 | 98/98/100 | unreliable here |
| NY PM | urenko_28 tape_div_div_fade e_t120_s120_T0 (NPB05 family) | exact | 20.4 / 22.7 / 21.3 / 16.2 / 30.7 | PASS | 1 / 100% / 11 | 1/2 | none | 0/2 | 100/98/100 | row neighbours fail: island on the bar row |
| NY PM | time_s_15 tape_div_div_fade e_t120_s120_T0 (NPC04, needs L2_ofi5) | exact | 19.9 / 28.4 / 5.1 / 6.4 / 23.3 | FAIL (H2 26%) | 1 / 100% / 12 | 2/2 | none | none | 98/100/100 | knock-out fails; L2 |
| NY PM | time_m_15 tape_vpin_fade_native e_t60_s120_T0 (NPA09 / NPA03) | exact | 24.6 / 10.2 / 45.2 / 8.2 / 23.9 | FAIL (H1 41%) | 1 / 100% / 21 | 3/3 | none | 2/2 | 100/100/100 | knock-out fails |

## The 7 FD_ sets that passed (b) (exact 1-lot series on v93 TG base DD 30.9k / score 124.1; best lots 1-4; CSV session_proc/EX_V93_FADEGATES2_FD.csv)
FD_D10A x1 125.7 / DD 30.7k / luck 11; FD_D10B x1 120.9 / 32.0k / luck 1; FD_M28 x1 125.3 / 31.3k / luck 12; FD_M28N x1 125.3 / 31.3k / luck 14; FD_D10B_L6 / FD_M28N_L6 / FD_M28_L6 (6-lot sets): score 95 / 80 / 74 with DD 41-58k. None lowers v93 DD or passes luck: the FD fades fail (c) and (d).

## Reading
- Fades that hold the full gate (neighbours, plateau, drift >= 97) AND pass the knock-out by half-year: Asia dib_240 vwap_reject (e_t120_s30_T0), NY AM pasl_20 fib60_false_break, NY AM time_m_13 opens_false_break_native. These three are the ones worth exact rows.
- pasl_20 and dib_240 have no exact 1-lot set on file: I built TL3_HF_F2PASL20, TL3_HF_F2DIB240 and TL3_HF_F2KAGI14 (events from the tape trade lists; 126 rows queued class -4; for EX-FIT to read as 1-lot exact series and to place as stack adds on v93: NY AM pasl_20, Asia dib_240, London kagi_14).
- Marginal: kagi_14 trendline_reject (plateau 6, flat P3 / P4). Islands: vsess_200 stack_reject (needs L2, plateau 1), urenko_28 tape_div_div_fade (bar row neighbours fail).
- Knock-out fails (half-year): time_s_10 fib15_break INV, LNA03 profile_va, tm30 prior_day_false_break (misses by 4 points), tm60 atrchan_fade, time_s_15 tape_div_div, time_m_15 tape_vpin. Their gates hold.
- The 7 FD_ sets: fail (c) and (d).
- Caveats: tape estimator; the Asia cells are gated without the 15-minute delay; vol_500 (NPA06) is not reproduced on my chain; London vsess_200 needs the L2 reader and is only partly reproduced. Exact rows decide.
