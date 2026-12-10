# GRID TOP, merged over two hosts (W-OPS, 2026-12-10T09:42:02Z)

box1 rows owned: all rows not in _grid/rows_owned_by_C.txt; serverC rows owned: 495 rows (crc32 % 8 in 3..7). Ranking: cell_pctile desc, L6M_pts desc. Screen only.

## p1 Asia

|   merged_rank | host    | row           | trigger                            | params                                  | bracket    | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:--------------|:-----------------------------------|:----------------------------------------|:-----------|:-------|----------:|----------:|--------------:|
|             1 | serverC | time_s_10     | trend.trend_ma_hma.cross           | {"len": 8, "width": 3, "hyst": 0.0}     | sym30u     | both   |      6728 |      2518 |             1 |
|             2 | serverC | trb_400       | bands.bands_atrchan.fade_ext       | {"n": 40, "atr": 14, "k": 4.0}          | sym15u     | both   |      6579 |      1893 |             1 |
|             3 | serverC | mrenko_14     | book.book_imb.fade_native          | {"lv": 1, "thr": 0.35, "sm": 60}        | sym15u     | both   |      6464 |      3197 |             1 |
|             4 | serverC | urenko_14     | book.book_pslope.follow_native     | {"L": 900, "z": 1.0}                    | plain60/60 | both   |      6194 |      2575 |             1 |
|             5 | serverC | pnf_5         | tape.tape_speed.follow_native      | {"f": 3.0, "L": 3600}                   | sym15u     | both   |      5772 |       832 |             1 |
|             6 | serverC | swing_atr_0.1 | levels.levels_sdx5.lim_prox        | {"d": "E", "F": 9, "tgt": "r2"}         | sym15u     | both   |      5638 |      2665 |             1 |
|             7 | serverC | mom_20        | tape.tape_block.b25_fade           | {"L": 50, "z": 1.0}                     | sym15u     | both   |      5608 |      2348 |             1 |
|             8 | serverC | pnf_7         | trend.trend_psar.flip              | {"af0": 0.02, "step": 0.03, "max": 0.2} | sym15u     | both   |      5604 |      3176 |             1 |
|             9 | serverC | pnf_7         | trend.trend_psar.flip              | {"af0": 0.03, "step": 0.02, "max": 0.2} | sym15u     | both   |      5578 |      2533 |             1 |
|            10 | serverC | lbrk_3_20     | tape.tape_stack.r3_fade            | {"k": 5}                                | sym15u     | both   |      5506 |      2161 |             1 |
|            11 | serverC | mrenko_14     | book.book_imb.fade                 | {"lv": 1, "thr": 0.35}                  | sym15u     | both   |      5480 |      3338 |             1 |
|            12 | serverC | mrenko_14     | book.book_pslope.follow_native     | {"L": 900, "z": 1.0}                    | sym15u     | both   |      5474 |      3043 |             1 |
|            13 | serverC | rng_20        | book.book_pslope.follow_native     | {"L": 1800, "z": 1.5}                   | sym15u     | both   |      6709 |      1912 |           nan |
|            14 | serverC | rng_28        | tape.tape_stack.r5_fade            | {"k": 4}                                | sym15u     | both   |      6537 |      3532 |           nan |
|            15 | serverC | rng_56        | tape.tape_run.run_follow           | {"thr": 6}                              | sym15u     | both   |      6078 |      1420 |           nan |
|            16 | serverC | rng_56        | tape.tape_stack.r3_fade            | {"k": 5}                                | sym15u     | both   |      5829 |      3194 |           nan |
|            17 | serverC | vol_750       | tape.tape_block.b25_fade           | {"L": 50, "z": 1.0}                     | sym15u     | both   |      5763 |      2366 |           nan |
|            18 | serverC | vsess_450     | levels.levels_fibr_pd.break_native | {"n": 3, "k": 0.5}                      | sym15u     | both   |      5703 |      2217 |           nan |
|            19 | serverC | rng_20        | book.book_micro.fade_native        | {"L": 1800, "z": 1.5}                   | sym15u     | both   |      5583 |      1732 |           nan |
|            20 | serverC | time_m_1      | tape.tape_stack.r3_fade            | {"k": 5}                                | sym15u     | both   |      5507 |      3424 |           nan |

## p1 London

|   merged_rank | host    | row            | trigger                                  | params                              | bracket    | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:---------------|:-----------------------------------------|:------------------------------------|:-----------|:-------|----------:|----------:|--------------:|
|             1 | serverC | trb_400        | levels.levels_vwap.reject_native         | {"tol": 1.0, "conf": "body"}        | sym15u     | both   |      5883 |      2756 |             1 |
|             2 | serverC | rv_12_8        | trend.trend_ma_hma.cross                 | {"len": 8, "width": 2, "hyst": 0.0} | sym15u     | both   |      5736 |      1464 |             1 |
|             3 | serverC | qmid_B500      | structure.structure_libpattern.rangeexp  | {"k": 1.5}                          | sym15u     | both   |      5634 |      2920 |             1 |
|             4 | serverC | dol_350        | tape.tape_stack.r3_fade                  | {"k": 4}                            | plain60/60 | both   |      5522 |      2823 |             1 |
|             5 | serverC | urenko_20      | levels.levels_vwap.break                 | {"n": 3, "k": 0.5}                  | sym15u     | both   |      5432 |      2406 |             1 |
|             6 | serverC | mrenko_10      | manual.manual_macd.sigcross              | {"f": 5, "s": 13, "g": 5}           | sym15u     | both   |      5400 |      1206 |             1 |
|             7 | serverC | trb_400        | levels.levels_vwap.reject_native         | {"tol": 0.5, "conf": "body"}        | sym15u     | both   |      5388 |      2925 |             1 |
|             8 | serverC | typ_micro_B200 | structure.structure_breakout.fail_native | {"minutes": 5, "buf": 0.0}          | plain60/60 | both   |      5360 |      1752 |             1 |
|             9 | serverC | volor_B320     | structure.structure_level.round_break    | {"grid": 50, "buf": 0.0}            | sym15u     | both   |      5329 |      3239 |             1 |
|            10 | serverC | time_s_5       | tape.tape_libvol.adline                  | {"len": 20}                         | plain60/60 | both   |      5303 |      2868 |             1 |
|            11 | serverC | tm15           | structure.structure_inside.outside       | {"cf": 0.6, "filt": 0}              | sym15u     | both   |      5261 |      1540 |             1 |
|            12 | serverC | mrenko_10      | trend.trend_ma_hma.cross                 | {"len": 8, "width": 2, "hyst": 0.0} | sym15u     | both   |      5259 |      1830 |             1 |
|            13 | serverC | kagi_10        | levels.levels_vwap.break_native          | {"n": 3, "k": 0.5}                  | sym15u     | both   |      5240 |      1637 |             1 |
|            14 | serverC | time_m_13      | tape.tape_stack.r5_follow                | {"k": 2}                            | sym15u     | both   |      5803 |      3194 |           nan |
|            15 | serverC | renko_14       | levels.levels_vwap.break_native          | {"n": 3, "k": 0.5}                  | sym15u     | both   |      5738 |      2473 |           nan |
|            16 | serverC | tm20           | barnative.barnative_run.rev              | {"n": 2}                            | sym15u     | both   |      5614 |      2080 |           nan |
|            17 | serverC | time_m_7       | xmarket.xmarket_commod.against_CL        | {"w": 1, "thr": 1.0}                | sym15u     | both   |      5590 |      3492 |           nan |
|            18 | serverC | renko_14       | levels.levels_vwap.break                 | {"n": 3, "k": 0.5}                  | sym15u     | both   |      5484 |      2321 |           nan |
|            19 | serverC | tm780          | levels.levels_vwap.reject_native         | {"tol": 1.0, "conf": "body"}        | sym15u     | both   |      5463 |      2464 |           nan |
|            20 | serverC | rng_40         | book.book_pslope.fade_native             | {"L": 900, "z": 1.0}                | plain60/60 | both   |      5230 |      1145 |           nan |

## p1 NYAM

|   merged_rank | host    | row              | trigger                                | params                       | bracket    | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:-----------------|:---------------------------------------|:-----------------------------|:-----------|:-------|----------:|----------:|--------------:|
|             1 | serverC | sessrng_B500     | tape.tape_run.runv_fade                | {"thr": 15}                  | plain60/60 | both   |      8892 |      1908 |             1 |
|             2 | serverC | pnf_5            | book.book_cancel.ratio_follow          | {"L": 50, "z": 1.0}          | sym15u     | both   |      8704 |      3814 |             1 |
|             3 | serverC | volor_B500       | tape.tape_run.runv_fade                | {"thr": 15}                  | plain60/60 | both   |      8517 |      2708 |             1 |
|             4 | serverC | rngor_B500       | book.book_sweep.cnt_fade               | {"thr": 2}                   | plain60/60 | both   |      8485 |      4234 |             1 |
|             5 | serverC | kagi_28          | levels.levels_swsr5.false_break_native | {"M": 2, "k": 0.5}           | sym15u     | both   |      8188 |      3060 |             1 |
|             6 | serverC | swing_atr_0.1    | tape.tape_speed.follow_native          | {"f": 3.0, "L": 3600}        | sym15u     | both   |      8142 |      2340 |             1 |
|             7 | serverC | mrenko_14        | book.book_sweep.cnt_fade               | {"thr": 1}                   | plain60/60 | both   |      8102 |      4824 |             1 |
|             8 | serverC | t3_sessrng_B200  | tape.tape_sizemix.diff_follow          | {"L": 200, "thr": 1.0}       | plain60/60 | both   |      7939 |      3293 |             1 |
|             9 | serverC | typ_sessrng_B200 | tape.tape_sizemix.diff_follow          | {"L": 200, "thr": 1.0}       | plain60/60 | both   |      7939 |      3293 |             1 |
|            10 | serverC | med_sessrng_B200 | tape.tape_sizemix.diff_follow          | {"L": 200, "thr": 1.0}       | plain60/60 | both   |      7939 |      3293 |             1 |
|            11 | serverC | sessrng_B200     | tape.tape_sizemix.diff_follow          | {"L": 200, "thr": 1.0}       | plain60/60 | both   |      7939 |      3293 |             1 |
|            12 | serverC | tib_6000         | book.book_pslope.fade_sm               | {"L": 50, "z": 1.0, "sm": 3} | plain60/60 | both   |      7855 |      5912 |             1 |
|            13 | serverC | tsf_2_400        | book.book_thin.spr_follow              | {"w": 1, "i": 0.2}           | sym15u     | both   |      7759 |      4159 |             1 |
|            14 | serverC | swing_atr_0.25   | levels.levels_channel.retest_native    | {"M": 10, "tol": 0.5}        | sym15u     | both   |      7756 |      3970 |             1 |
|            15 | serverC | t3_micro_B200    | book.book_cancel.canc_follow           | {"L": 200, "z": 2.0}         | sym15u     | both   |      7694 |      2047 |             1 |
|            16 | serverC | typ_micro_B200   | book.book_cancel.canc_follow           | {"L": 200, "z": 2.0}         | sym15u     | both   |      7694 |      2047 |             1 |
|            17 | serverC | t3_qmid_B200     | book.book_cancel.canc_follow           | {"L": 200, "z": 2.0}         | sym15u     | both   |      7694 |      2047 |             1 |
|            18 | serverC | typ_qmid_B200    | book.book_cancel.canc_follow           | {"L": 200, "z": 2.0}         | sym15u     | both   |      7694 |      2047 |             1 |
|            19 | serverC | time_s_20        | xmarket.xmarket_fast.follow_RTY        | {"w": 5, "thr": 1.0}         | sym15u     | both   |      8370 |      2950 |           nan |
|            20 | serverC | tick_3200        | xmarket.xmarket_es.revert              | {"w": 1, "thr": 1.0}         | sym15u     | both   |      8330 |      2851 |           nan |

## p1 NYPM

|   merged_rank | host    | row              | trigger                            | params                               | bracket    | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:-----------------|:-----------------------------------|:-------------------------------------|:-----------|:-------|----------:|----------:|--------------:|
|             1 | serverC | tsf_5_200        | book.book_ofi.norm_follow          | {"L": 50, "z": 1.0}                  | sym15u     | both   |      7160 |       603 |             1 |
|             2 | serverC | tib_15000        | book.book_dwm.drift_follow         | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6606 |      2056 |             1 |
|             3 | serverC | rngor_B320       | structure.structure_libpattern.nr  | {"n": 10}                            | sym15u     | both   |      6400 |      1779 |             1 |
|             4 | serverC | typ_entropy_B080 | book.book_cancel.canc_follow       | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6388 |      2398 |             1 |
|             5 | serverC | t3_entropy_B080  | book.book_cancel.canc_follow       | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6388 |      2398 |             1 |
|             6 | serverC | pnf_20           | levels.levels_sdx_vol1100.lim_mid  | {"d": "E", "F": 9, "tgt": "r2"}      | sym15u     | both   |      6337 |      2070 |             1 |
|             7 | serverC | pnf_5            | book.book_ofi.follow               | {"L": 100, "z": 1.5}                 | sym15u     | both   |      6242 |      3060 |             1 |
|             8 | serverC | tib_6000         | book.book_ofi.follow               | {"L": 100, "z": 1.5}                 | sym15u     | both   |      6230 |       130 |             1 |
|             9 | serverC | trb_1200         | book.book_dwm.drift_follow_native  | {"L": 1800, "z": 1.5}                | sym15u     | both   |      6180 |      1014 |             1 |
|            10 | serverC | mom_14           | levels.levels_sdx_vol1100.break    | {"d": "E", "F": 9, "n": 1}           | sym15u     | both   |      6170 |      2321 |             1 |
|            11 | serverC | time_s_10        | trend.trend_ma_hma.cross           | {"len": 21, "width": 4, "hyst": 0.0} | plain60/60 | both   |      6071 |      1396 |             1 |
|            12 | serverC | t3_bmsgq_B080    | book.book_cancel.canc_follow       | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6050 |      1955 |             1 |
|            13 | serverC | typ_bmsgq_B080   | book.book_cancel.canc_follow       | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6050 |      1955 |             1 |
|            14 | serverC | tsf_2_700        | tape.tape_stack.r3_follow          | {"k": 4}                             | sym15u     | both   |      5961 |      1764 |             1 |
|            15 | serverC | tick_300         | tape.tape_stack.r3_follow          | {"k": 3}                             | sym15u     | both   |      6975 |      1405 |           nan |
|            16 | serverC | vol_2600         | structure.structure_libpattern.nr  | {"n": 10}                            | sym15u     | both   |      6729 |      2188 |           nan |
|            17 | serverC | rng_28           | book.book_cancel.net_follow_native | {"L": 900, "z": 1.0}                 | sym15u     | both   |      6594 |      2109 |           nan |
|            18 | serverC | time_m_1         | book.book_cancel.canc_follow       | {"L": 50, "z": 1.0}                  | sym15u     | both   |      6170 |      1483 |           nan |
|            19 | serverC | time_m_2         | book.book_imb.delta_follow         | {"lv": 1, "thr": 0.2}                | sym15u     | both   |      6099 |      1143 |           nan |
|            20 | serverC | vsess_200        | levels.levels_fib5.reject          | {"tol": 0.5, "conf": "body"}         | sym15u     | both   |      6051 |      2828 |           nan |

## p2 Asia

|   merged_rank | host    | row       | trigger                                  | params                               | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:----------|:-----------------------------------------|:-------------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | serverC | dib_400   | trend.trend_ma_hma.cross                 | {"len": 13, "width": 3, "hyst": 0.0} | sym30u      | both   |      7428 |      3631 |             1 |
|             2 | serverC | vsess_450 | levels.levels_channel.break_native       | {"n": 3, "k": 0.25}                  | sym15u      | both   |      7008 |      3095 |             1 |
|             3 | serverC | urenko_14 | book.book_pslope.follow_native           | {"L": 1800, "z": 1.0}                | plain60/60  | both   |      6879 |      4405 |             1 |
|             4 | serverC | vol_350   | levels.levels_profile_nodes.break_native | {"n": 2, "k": 0.25}                  | sym8u       | both   |      6822 |      2719 |             1 |
|             5 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym10u/20u | both   |      6781 |      2426 |             1 |
|             6 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym30u      | both   |      6781 |      2426 |             1 |
|             7 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym15u/30u | both   |      6781 |      2426 |             1 |
|             8 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym20u/10u | both   |      6781 |      2426 |             1 |
|             9 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym15u      | both   |      6781 |      2426 |             1 |
|            10 | serverC | mrenko_14 | book.book_imb.delta_follow               | {"lv": 1, "thr": 0.2}                | asym20u/10u | both   |      6755 |      1461 |             1 |
|            11 | serverC | drb_240   | trend.trend_macd.hist_turn               | {"len": 12, "width": 0.01}           | sym15u      | both   |      6751 |       922 |             1 |
|            12 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | asym15u/30u | both   |      6726 |      1912 |             1 |
|            13 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | sym30u      | both   |      6726 |      1912 |             1 |
|            14 | serverC | tib_1200  | trend.trend_adx_di.adx_cross             | {"len": 28, "width": 15}             | asym20u/10u | both   |      6722 |      3365 |             1 |
|            15 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | sym15u      | both   |      6709 |      1912 |             1 |
|            16 | serverC | mrenko_14 | book.book_thin.spr_fade                  | {"w": 2, "i": 0.2}                   | asym10u/20u | both   |      6643 |      3503 |             1 |
|            17 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym8u       | both   |      6630 |      2281 |             1 |
|            18 | serverC | tib_240   | barnative.barnative_run.fade             | {"n": 6}                             | sym30u      | both   |      6625 |      1797 |             1 |
|            19 | serverC | dib_700   | structure.structure_level.round_break    | {"grid": 100, "buf": 0.5}            | asym15u/30u | both   |      6615 |      1940 |             1 |
|            20 | serverC | cusum_28  | tape.tape_stack.r5_fade                  | {"k": 4}                             | sym15u      | both   |      6597 |      3447 |             1 |

## p2 London

|   merged_rank | host    | row        | trigger                                   | params                               | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:-----------|:------------------------------------------|:-------------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | serverC | urenko_10  | momentum.momentum_stoch.zone_break_native | {"len": 14, "lvl": 70}               | asym15u/30u | both   |      6512 |      2679 |             1 |
|             2 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym10u/20u | both   |      6399 |      2685 |             1 |
|             3 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym15u/30u | both   |      6399 |      2685 |             1 |
|             4 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym20u/10u | both   |      6399 |      2685 |             1 |
|             5 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym30u      | both   |      6399 |      2685 |             1 |
|             6 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym8u       | both   |      6399 |      2685 |             1 |
|             7 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym15u      | both   |      6399 |      2685 |             1 |
|             8 | serverC | mrenko_20  | levels.levels_vwap.break_native           | {"n": 2, "k": 0.5}                   | asym20u/10u | both   |      6284 |      2991 |             1 |
|             9 | serverC | vsess_600  | trend.trend_ma_hma.cross                  | {"len": 21, "width": 2, "hyst": 0.0} | sym8u       | both   |      6120 |      2666 |             1 |
|            10 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | asym20u/10u | both   |      6084 |      2102 |             1 |
|            11 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | asym15u/30u | both   |      6002 |      1997 |             1 |
|            12 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym30u      | both   |      5987 |      1982 |             1 |
|            13 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym15u      | both   |      5984 |      1978 |             1 |
|            14 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | sym15u      | both   |      5901 |      2810 |             1 |
|            15 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym15u/30u | both   |      5901 |      2810 |             1 |
|            16 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | sym30u      | both   |      5901 |      2810 |             1 |
|            17 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym10u/20u | both   |      5901 |      2810 |             1 |
|            18 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym20u/10u | both   |      5879 |      2787 |             1 |
|            19 | serverC | wrenko_14  | levels.levels_vwap.break_native           | {"n": 3, "k": 0.25}                  | sym8u       | both   |      5853 |      2720 |             1 |
|            20 | serverC | cdr_100    | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym8u       | both   |      5846 |      2536 |             1 |

## p2 NYAM

|   merged_rank | host    | row           | trigger                               | params                        | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:--------------|:--------------------------------------|:------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 100, "z": 2.0}          | asym20u/10u | both   |      9583 |      3157 |             1 |
|             2 | serverC | vib_25000     | tape.tape_delta.fade                  | {"L": 50, "z": 1.0}           | plain60/60  | both   |      8835 |      4421 |             1 |
|             3 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | asym20u/10u | both   |      8787 |      2421 |             1 |
|             4 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym15u      | both   |      8704 |      3814 |             1 |
|             5 | serverC | dib_700       | structure.structure_level.round_break | {"grid": 50, "buf": 0.25}     | asym15u/30u | both   |      8661 |      3987 |             1 |
|             6 | serverC | urenko_10     | levels.levels_round.reject            | {"tol": 1.0, "conf": "close"} | sym15u      | both   |      8603 |      1159 |             1 |
|             7 | serverC | swing_atr_0.1 | levels.levels_fibr_dev.reject         | {"tol": 1.0, "conf": "body"}  | asym20u/10u | both   |      8522 |      2122 |             1 |
|             8 | serverC | lbrk_4_10     | barnative.barnative_speed.burst_fade  | {"len": 100, "r": 0.6}        | plain60/60  | both   |      8520 |      3011 |             1 |
|             9 | serverC | swing_atr_0.1 | levels.levels_fibr_dev.reject_native  | {"tol": 0.5, "conf": "body"}  | asym20u/10u | both   |      8491 |      2173 |             1 |
|            10 | serverC | urenko_14     | book.book_micro.follow                | {"L": 50, "z": 2.0}           | sym15u      | both   |      8473 |      1752 |             1 |
|            11 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | asym15u/30u | both   |      8456 |      3566 |             1 |
|            12 | serverC | dib_700       | bands.bands_bollinger.break           | {"n": 14, "k": 1.5}           | asym20u/10u | both   |      8440 |      3980 |             1 |
|            13 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym30u      | both   |      8430 |      3540 |             1 |
|            14 | serverC | time_s_20     | xmarket.xmarket_fast.follow_RTY       | {"w": 5, "thr": 1.0}          | sym15u      | both   |      8370 |      2950 |             1 |
|            15 | serverC | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | sym15u      | both   |      8334 |      2137 |             1 |
|            16 | serverC | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | sym15u      | both   |      8330 |      2851 |             1 |
|            17 | serverC | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | asym10u/20u | both   |      8330 |      2851 |             1 |
|            18 | serverC | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | sym30u      | both   |      8330 |      2851 |             1 |
|            19 | serverC | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | asym20u/10u | both   |      8330 |      2851 |             1 |
|            20 | serverC | frenko_28     | tape.tape_delta.cvd_fade              | {"N": 10, "L": 100, "z": 1.0} | asym10u/20u | both   |      9365 |      2858 |           nan |

## p2 NYPM

|   merged_rank | host    | row      | trigger                              | params                   | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:---------|:-------------------------------------|:-------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | serverC | time_m_1 | book.book_cancel.canc_follow         | {"L": 50, "z": 1.0}      | sym8u       | both   |      7366 |      2160 |             1 |
|             2 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym15u      | both   |      7013 |      4035 |             1 |
|             3 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym30u      | both   |      7013 |      4035 |             1 |
|             4 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym10u/20u | both   |      7013 |      4035 |             1 |
|             5 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym20u/10u | both   |      7013 |      4035 |             1 |
|             6 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym15u/30u | both   |      7013 |      4035 |             1 |
|             7 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym20u/10u | both   |      7007 |      4043 |             1 |
|             8 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym10u/20u | both   |      7007 |      4043 |             1 |
|             9 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym30u      | both   |      7007 |      4043 |             1 |
|            10 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym15u      | both   |      7007 |      4043 |             1 |
|            11 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym15u/30u | both   |      7007 |      4043 |             1 |
|            12 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym8u       | both   |      6997 |      4019 |             1 |
|            13 | serverC | dib_2000 | barnative.barnative_speed.burst_fade | {"len": 100, "r": 0.6}   | plain60/60  | both   |      6993 |      1620 |             1 |
|            14 | serverC | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym8u       | both   |      6991 |      4027 |             1 |
|            15 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | sym15u      | both   |      6975 |      1405 |             1 |
|            16 | serverC | dib_240  | trend.trend_heikin.run_native        | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            17 | serverC | dib_240  | trend.trend_heikin.run               | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            18 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | asym15u/30u | both   |      6807 |      1237 |             1 |
|            19 | serverC | tib_1200 | tape.tape_libvol.vwmacd              | {"f": 19, "s": 39}       | asym10u/20u | both   |      6770 |      2602 |             1 |
|            20 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | sym30u      | both   |      6737 |      1167 |             1 |
