# GRID TOP, merged over two hosts (W-OPS, 2026-12-10T03:03:32Z)

box1 rows owned: all rows not in _grid/rows_owned_by_C.txt; serverC rows owned: 284 rows (crc32 % 8 in 3..7). Ranking: cell_pctile desc, L6M_pts desc. Screen only.

## p1 Asia

|   merged_rank | host    | row       | trigger                                  | params                               | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:----------|:-----------------------------------------|:-------------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | dib_400   | trend.trend_ma_hma.cross                 | {"len": 13, "width": 3, "hyst": 0.0} | sym30u      | both   |      7428 |      3631 |             1 |
|             2 | box1    | vsess_450 | levels.levels_channel.break_native       | {"n": 3, "k": 0.25}                  | sym15u      | both   |      7008 |      3095 |             1 |
|             3 | box1    | urenko_14 | book.book_pslope.follow_native           | {"L": 1800, "z": 1.0}                | plain60/60  | both   |      6879 |      4405 |             1 |
|             4 | serverC | vol_350   | levels.levels_profile_nodes.break_native | {"n": 2, "k": 0.25}                  | sym8u       | both   |      6822 |      2719 |             1 |
|             5 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym10u/20u | both   |      6781 |      2426 |             1 |
|             6 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym15u/30u | both   |      6781 |      2426 |             1 |
|             7 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym15u      | both   |      6781 |      2426 |             1 |
|             8 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | asym20u/10u | both   |      6781 |      2426 |             1 |
|             9 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym30u      | both   |      6781 |      2426 |             1 |
|            10 | serverC | mrenko_14 | book.book_imb.delta_follow               | {"lv": 1, "thr": 0.2}                | asym20u/10u | both   |      6755 |      1461 |             1 |
|            11 | serverC | drb_240   | trend.trend_macd.hist_turn               | {"len": 12, "width": 0.01}           | sym15u      | both   |      6751 |       922 |             1 |
|            12 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | sym30u      | both   |      6726 |      1912 |             1 |
|            13 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | asym15u/30u | both   |      6726 |      1912 |             1 |
|            14 | serverC | tib_1200  | trend.trend_adx_di.adx_cross             | {"len": 28, "width": 15}             | asym20u/10u | both   |      6722 |      3365 |             1 |
|            15 | serverC | rng_20    | book.book_pslope.follow_native           | {"L": 1800, "z": 1.5}                | sym15u      | both   |      6709 |      1912 |             1 |
|            16 | serverC | mrenko_14 | book.book_thin.spr_fade                  | {"w": 2, "i": 0.2}                   | asym10u/20u | both   |      6643 |      3503 |             1 |
|            17 | serverC | mom_20    | confluence.confluence_xfam.orbflow       | {"k": 2, "w": 3}                     | sym8u       | both   |      6630 |      2281 |             1 |
|            18 | box1    | tib_240   | barnative.barnative_run.fade             | {"n": 6}                             | sym30u      | both   |      6625 |      1797 |             1 |
|            19 | box1    | dib_700   | structure.structure_level.round_break    | {"grid": 100, "buf": 0.5}            | asym15u/30u | both   |      6615 |      1940 |             1 |
|            20 | box1    | cusum_28  | tape.tape_stack.r5_fade                  | {"k": 4}                             | asym20u/10u | both   |      6597 |      3447 |             1 |

## p1 London

|   merged_rank | host    | row        | trigger                                   | params                               | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:-----------|:------------------------------------------|:-------------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | serverC | urenko_10  | momentum.momentum_stoch.zone_break_native | {"len": 14, "lvl": 70}               | asym15u/30u | both   |      6512 |      2679 |             1 |
|             2 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym15u/30u | both   |      6399 |      2685 |             1 |
|             3 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym20u/10u | both   |      6399 |      2685 |             1 |
|             4 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym15u      | both   |      6399 |      2685 |             1 |
|             5 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym8u       | both   |      6399 |      2685 |             1 |
|             6 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | sym30u      | both   |      6399 |      2685 |             1 |
|             7 | serverC | vnorm_400  | manual.manual_macd.histturn_native        | {"f": 5, "s": 13, "g": 4}            | asym10u/20u | both   |      6399 |      2685 |             1 |
|             8 | box1    | mrenko_20  | levels.levels_vwap.break_native           | {"n": 2, "k": 0.5}                   | asym20u/10u | both   |      6284 |      2991 |             1 |
|             9 | box1    | vsess_600  | trend.trend_ma_hma.cross                  | {"len": 21, "width": 2, "hyst": 0.0} | sym8u       | both   |      6120 |      2666 |             1 |
|            10 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | asym20u/10u | both   |      6084 |      2102 |             1 |
|            11 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | asym15u/30u | both   |      6002 |      1997 |             1 |
|            12 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym30u      | both   |      5987 |      1982 |             1 |
|            13 | serverC | dltor_B130 | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym15u      | both   |      5984 |      1978 |             1 |
|            14 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym15u/30u | both   |      5901 |      2810 |             1 |
|            15 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym10u/20u | both   |      5901 |      2810 |             1 |
|            16 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | sym15u      | both   |      5901 |      2810 |             1 |
|            17 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | sym30u      | both   |      5901 |      2810 |             1 |
|            18 | serverC | trb_400    | levels.levels_vwap.reject_native          | {"tol": 1.0, "conf": "body"}         | sym15u      | both   |      5883 |      2756 |             1 |
|            19 | serverC | dib_6000   | levels.levels_fvg15.reject_native         | {"tol": 1.0, "conf": "body"}         | asym20u/10u | both   |      5879 |      2787 |             1 |
|            20 | serverC | wrenko_14  | levels.levels_vwap.break_native           | {"n": 3, "k": 0.25}                  | sym8u       | both   |      5853 |      2720 |             1 |

## p1 NYAM

|   merged_rank | host    | row           | trigger                               | params                        | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:--------------|:--------------------------------------|:------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 100, "z": 2.0}          | asym20u/10u | both   |      9583 |      3157 |             1 |
|             2 | serverC | sessrng_B500  | tape.tape_run.runv_fade               | {"thr": 15}                   | plain60/60  | both   |      8892 |      1908 |             1 |
|             3 | serverC | vib_25000     | tape.tape_delta.fade                  | {"L": 50, "z": 1.0}           | plain60/60  | both   |      8835 |      4421 |             1 |
|             4 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | asym20u/10u | both   |      8787 |      2421 |             1 |
|             5 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym15u      | both   |      8704 |      3814 |             1 |
|             6 | box1    | dib_700       | structure.structure_level.round_break | {"grid": 50, "buf": 0.25}     | asym15u/30u | both   |      8661 |      3987 |             1 |
|             7 | serverC | urenko_10     | levels.levels_round.reject            | {"tol": 1.0, "conf": "close"} | sym15u      | both   |      8603 |      1159 |             1 |
|             8 | box1    | swing_atr_0.1 | levels.levels_fibr_dev.reject         | {"tol": 1.0, "conf": "body"}  | asym20u/10u | both   |      8522 |      2122 |             1 |
|             9 | serverC | lbrk_4_10     | barnative.barnative_speed.burst_fade  | {"len": 100, "r": 0.6}        | plain60/60  | both   |      8520 |      3011 |             1 |
|            10 | serverC | volor_B500    | tape.tape_run.runv_fade               | {"thr": 15}                   | plain60/60  | both   |      8517 |      2708 |             1 |
|            11 | box1    | swing_atr_0.1 | levels.levels_fibr_dev.reject_native  | {"tol": 0.5, "conf": "body"}  | asym20u/10u | both   |      8491 |      2173 |             1 |
|            12 | box1    | rngor_B500    | book.book_sweep.cnt_fade              | {"thr": 2}                    | plain60/60  | both   |      8485 |      4234 |             1 |
|            13 | box1    | urenko_14     | book.book_micro.follow                | {"L": 50, "z": 2.0}           | sym15u      | both   |      8473 |      1752 |             1 |
|            14 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | asym15u/30u | both   |      8456 |      3566 |             1 |
|            15 | box1    | dib_700       | bands.bands_bollinger.break           | {"n": 14, "k": 1.5}           | asym20u/10u | both   |      8440 |      3980 |             1 |
|            16 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym30u      | both   |      8430 |      3540 |             1 |
|            17 | serverC | time_s_20     | xmarket.xmarket_fast.follow_RTY       | {"w": 5, "thr": 1.0}          | sym15u      | both   |      8370 |      2950 |             1 |
|            18 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | sym15u      | both   |      8334 |      2137 |             1 |
|            19 | box1    | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | asym15u/30u | both   |      8330 |      2851 |             1 |
|            20 | serverC | frenko_28     | tape.tape_delta.cvd_fade              | {"N": 10, "L": 100, "z": 1.0} | asym10u/20u | both   |      9365 |      2858 |           nan |

## p1 NYPM

|   merged_rank | host    | row       | trigger                              | params                   | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:----------|:-------------------------------------|:-------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | time_m_1  | book.book_cancel.canc_follow         | {"L": 50, "z": 1.0}      | sym8u       | both   |      7366 |      2160 |             1 |
|             2 | box1    | tsf_5_200 | book.book_ofi.norm_follow            | {"L": 50, "z": 1.0}      | sym15u      | both   |      7160 |       603 |             1 |
|             3 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym15u/30u | both   |      7013 |      4035 |             1 |
|             4 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym30u      | both   |      7013 |      4035 |             1 |
|             5 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym15u      | both   |      7013 |      4035 |             1 |
|             6 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym10u/20u | both   |      7013 |      4035 |             1 |
|             7 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym20u/10u | both   |      7013 |      4035 |             1 |
|             8 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym20u/10u | both   |      7007 |      4043 |             1 |
|             9 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym10u/20u | both   |      7007 |      4043 |             1 |
|            10 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym15u/30u | both   |      7007 |      4043 |             1 |
|            11 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym15u      | both   |      7007 |      4043 |             1 |
|            12 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym30u      | both   |      7007 |      4043 |             1 |
|            13 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym8u       | both   |      6997 |      4019 |             1 |
|            14 | box1    | dib_2000  | barnative.barnative_speed.burst_fade | {"len": 100, "r": 0.6}   | plain60/60  | both   |      6993 |      1620 |             1 |
|            15 | box1    | dol_2600  | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym8u       | both   |      6991 |      4027 |             1 |
|            16 | serverC | tick_300  | tape.tape_stack.r3_follow            | {"k": 3}                 | sym15u      | both   |      6975 |      1405 |             1 |
|            17 | serverC | dib_240   | trend.trend_heikin.run_native        | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            18 | serverC | dib_240   | trend.trend_heikin.run               | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            19 | serverC | tick_300  | tape.tape_stack.r3_follow            | {"k": 3}                 | asym15u/30u | both   |      6807 |      1237 |             1 |
|            20 | serverC | tib_1200  | tape.tape_libvol.vwmacd              | {"f": 19, "s": 39}       | asym10u/20u | both   |      6770 |      2602 |             1 |

## p2 Asia

|   merged_rank | host    | row       | trigger                                  | params                               | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:----------|:-----------------------------------------|:-------------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | dib_400   | trend.trend_ma_hma.cross                 | {"len": 13, "width": 3, "hyst": 0.0} | sym30u      | both   |      7428 |      3631 |             1 |
|             2 | box1    | vsess_450 | levels.levels_channel.break_native       | {"n": 3, "k": 0.25}                  | sym15u      | both   |      7008 |      3095 |             1 |
|             3 | box1    | urenko_14 | book.book_pslope.follow_native           | {"L": 1800, "z": 1.0}                | plain60/60  | both   |      6879 |      4405 |             1 |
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
|            18 | box1    | tib_240   | barnative.barnative_run.fade             | {"n": 6}                             | sym30u      | both   |      6625 |      1797 |             1 |
|            19 | box1    | dib_700   | structure.structure_level.round_break    | {"grid": 100, "buf": 0.5}            | asym15u/30u | both   |      6615 |      1940 |             1 |
|            20 | box1    | cusum_28  | tape.tape_stack.r5_fade                  | {"k": 4}                             | sym15u      | both   |      6597 |      3447 |             1 |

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
|             8 | box1    | mrenko_20  | levels.levels_vwap.break_native           | {"n": 2, "k": 0.5}                   | asym20u/10u | both   |      6284 |      2991 |             1 |
|             9 | box1    | vsess_600  | trend.trend_ma_hma.cross                  | {"len": 21, "width": 2, "hyst": 0.0} | sym8u       | both   |      6120 |      2666 |             1 |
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
|            20 | box1    | cdr_100    | levels.levels_vwap.reject_native          | {"tol": 0.5, "conf": "body"}         | sym8u       | both   |      5846 |      2536 |             1 |

## p2 NYAM

|   merged_rank | host    | row           | trigger                               | params                        | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:--------------|:--------------------------------------|:------------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 100, "z": 2.0}          | asym20u/10u | both   |      9583 |      3157 |             1 |
|             2 | serverC | vib_25000     | tape.tape_delta.fade                  | {"L": 50, "z": 1.0}           | plain60/60  | both   |      8835 |      4421 |             1 |
|             3 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | asym20u/10u | both   |      8787 |      2421 |             1 |
|             4 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym15u      | both   |      8704 |      3814 |             1 |
|             5 | box1    | dib_700       | structure.structure_level.round_break | {"grid": 50, "buf": 0.25}     | asym15u/30u | both   |      8661 |      3987 |             1 |
|             6 | serverC | urenko_10     | levels.levels_round.reject            | {"tol": 1.0, "conf": "close"} | sym15u      | both   |      8603 |      1159 |             1 |
|             7 | box1    | swing_atr_0.1 | levels.levels_fibr_dev.reject         | {"tol": 1.0, "conf": "body"}  | asym20u/10u | both   |      8522 |      2122 |             1 |
|             8 | serverC | lbrk_4_10     | barnative.barnative_speed.burst_fade  | {"len": 100, "r": 0.6}        | plain60/60  | both   |      8520 |      3011 |             1 |
|             9 | box1    | swing_atr_0.1 | levels.levels_fibr_dev.reject_native  | {"tol": 0.5, "conf": "body"}  | asym20u/10u | both   |      8491 |      2173 |             1 |
|            10 | box1    | urenko_14     | book.book_micro.follow                | {"L": 50, "z": 2.0}           | sym15u      | both   |      8473 |      1752 |             1 |
|            11 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | asym15u/30u | both   |      8456 |      3566 |             1 |
|            12 | box1    | dib_700       | bands.bands_bollinger.break           | {"n": 14, "k": 1.5}           | asym20u/10u | both   |      8440 |      3980 |             1 |
|            13 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 50, "z": 1.0}           | sym30u      | both   |      8430 |      3540 |             1 |
|            14 | serverC | time_s_20     | xmarket.xmarket_fast.follow_RTY       | {"w": 5, "thr": 1.0}          | sym15u      | both   |      8370 |      2950 |             1 |
|            15 | box1    | pnf_5         | book.book_cancel.ratio_follow         | {"L": 200, "z": 2.0}          | sym15u      | both   |      8334 |      2137 |             1 |
|            16 | box1    | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | sym15u      | both   |      8330 |      2851 |             1 |
|            17 | box1    | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | asym10u/20u | both   |      8330 |      2851 |             1 |
|            18 | box1    | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | sym30u      | both   |      8330 |      2851 |             1 |
|            19 | box1    | tick_3200     | xmarket.xmarket_es.revert             | {"w": 1, "thr": 1.0}          | asym20u/10u | both   |      8330 |      2851 |             1 |
|            20 | serverC | frenko_28     | tape.tape_delta.cvd_fade              | {"N": 10, "L": 100, "z": 1.0} | asym10u/20u | both   |      9365 |      2858 |           nan |

## p2 NYPM

|   merged_rank | host    | row      | trigger                              | params                   | bracket     | mode   |   L6M_pts |   L3M_pts |   cell_pctile |
|--------------:|:--------|:---------|:-------------------------------------|:-------------------------|:------------|:-------|----------:|----------:|--------------:|
|             1 | box1    | time_m_1 | book.book_cancel.canc_follow         | {"L": 50, "z": 1.0}      | sym8u       | both   |      7366 |      2160 |             1 |
|             2 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym15u      | both   |      7013 |      4035 |             1 |
|             3 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym30u      | both   |      7013 |      4035 |             1 |
|             4 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym10u/20u | both   |      7013 |      4035 |             1 |
|             5 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym20u/10u | both   |      7013 |      4035 |             1 |
|             6 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | asym15u/30u | both   |      7013 |      4035 |             1 |
|             7 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym20u/10u | both   |      7007 |      4043 |             1 |
|             8 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym10u/20u | both   |      7007 |      4043 |             1 |
|             9 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym30u      | both   |      7007 |      4043 |             1 |
|            10 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym15u      | both   |      7007 |      4043 |             1 |
|            11 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | asym15u/30u | both   |      7007 |      4043 |             1 |
|            12 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 200, "z": 1.0}     | sym8u       | both   |      6997 |      4019 |             1 |
|            13 | box1    | dib_2000 | barnative.barnative_speed.burst_fade | {"len": 100, "r": 0.6}   | plain60/60  | both   |      6993 |      1620 |             1 |
|            14 | box1    | dol_2600 | book.book_ofi.follow                 | {"L": 50, "z": 1.0}      | sym8u       | both   |      6991 |      4027 |             1 |
|            15 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | sym15u      | both   |      6975 |      1405 |             1 |
|            16 | serverC | dib_240  | trend.trend_heikin.run_native        | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            17 | serverC | dib_240  | trend.trend_heikin.run               | {"len": 4, "width": 0.0} | sym15u      | both   |      6891 |      2495 |             1 |
|            18 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | asym15u/30u | both   |      6807 |      1237 |             1 |
|            19 | serverC | tib_1200 | tape.tape_libvol.vwmacd              | {"f": 19, "s": 39}       | asym10u/20u | both   |      6770 |      2602 |             1 |
|            20 | serverC | tick_300 | tape.tape_stack.r3_follow            | {"k": 3}                 | sym30u      | both   |      6737 |      1167 |             1 |
