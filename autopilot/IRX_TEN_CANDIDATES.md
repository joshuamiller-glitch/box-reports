# IRX_TEN_CANDIDATES (IRX_, 29 Nov 2026; research only): exact-row candidate sets for the 10-25 pt order (1708Z); labels: quick-sim = 1-s run-merged re-score on CONTINUOUS D8 rows (in-sample through each cut, forward after); exact rows queued 17:11Z (AS / NY AM / NY PM at class -3, London at class -2)

NOT accepted yet: none of these is "accept" until its exact rows are read. IRJ: use set names below.

| set | session | row | trigger | way | T / S | quick-sim train ratio c06 / c09 | quick-sim trades c09 | quick-sim DD $ c09 (2 lots) | full stops per 100 (c09) |
|---|---|---|---|---|---|---|---|---|---|
| TL3_DX_NY_IRX_F001_A | NY | vsess_30 | vsess_30 / trig_momentum_mvote / v3of5 / {"scale": 0.25, "thr": 0.25} | with | 25/90 | 12.5 / 14.0 | 1521 | 18700 | 11.9 |
| TL3_DX_AS_IRX_F002_A | AS | vol_750 | vol_750 / trig_bands_keltner / walk_native / {"N": 2, "clk": 10, "k": 1.0} | with | 25/150 | 11.8 / 13.1 | 317 | 7438 | 0.0 |
| TL3_DX_AS_IRX_F003_A | AS | wrenko_10 | wrenko_10 / trig_levels_prior_day / break / {"k": 0.25, "n": 2} | with | 25/90 | 9.6 / 10.2 | 907 | 17362 | 6.0 |
| TL3_DX_AS_IRX_F004_A | AS | vol_750 | vol_750 / trig_momentum_mvote / v3of5 / {"scale": 0.5, "thr": 0.25} | with | 20/60 | 9.4 / 9.7 | 1241 | 16189 | 9.0 |
| TL3_DX_AS_IRX_F005_A | AS | vol_1100 | vol_1100 / trig_trend_supertrend / plain / {"len": 10, "width": 4.0} | with | 12/150 | 8.8 / 9.1 | 436 | 6489 | 0.0 |
| TL3_DX_AS_IRX_F006_A | AS | lbrk_3_40 | lbrk_3_40 / trig_levels_profile_nodes / retest / {"M": 3, "tol": 0.5} | with | 25/120 | 8.6 / 9.2 | 297 | 7219 | 1.3 |
| TL3_DX_LO_IRX_F007_A | LO | swing_atr_0.25 | swing_atr_0.25 / trig_levels_vwap / reject_native / {"conf": "body", "tol":  | with | 25/150 | 8.0 / 9.4 | 1498 | 23189 | 2.0 |
| TL3_DX_LO_IRX_F008_A | LO | lbrk_3_40 | lbrk_3_40 / trig_levels_profile_nodes / retest / {"M": 3, "tol": 0.5} | fade | 15/150 | 7.8 / 7.2 | 479 | 7136 | 0.2 |
| TL3_DX_AS_IRX_F009_A | AS | trend_20 | trend_20 / trig_trend_ma_ema / cross_native / {"len": 10, "ratio": 3, "width | with | 25/150 | 6.4 / 6.5 | 311 | 9848 | 1.6 |
| TL3_DX_LO_IRX_F010_A | LO | cusum_20 | cusum_20 / trig_levels_trendline / break / {"k": 0.25, "n": 2} | with | 25/150 | 6.2 / 7.6 | 1465 | 19122 | 1.9 |
| TL3_DX_LO_IRX_F011_A | LO | vsess_80 | vsess_80 / trig_pullback_st / st / {"arm": 10, "ema": 30, "st_mult": 3.0} | with | 25/150 | 5.9 / 6.5 | 1176 | 20277 | 1.4 |
| TL3_DX_NP_IRX_F012_A | NP | vsess_80 | vsess_80 / trig_trend_ma_ema / cross_native / {"len": 10, "ratio": 3, "width | with | 12/150 | 5.8 / 6.0 | 1467 | 24812 | 1.1 |
| TL3_DX_LO_IRX_F013_A | LO | swing_atr_0.25 | swing_atr_0.25 / trig_trend_ma_ema / cross_native / {"len": 30, "ratio": 3,  | with | 15/120 | 5.8 / 7.1 | 247 | 5549 | 1.6 |
| TL3_DX_AS_IRX_F014_A | AS | trend_20 | trend_20 / trig_trend_ma_ema / cross / {"hyst": 0.0, "len": 20, "width": 4} | with | 25/120 | 5.6 / 6.5 | 281 | 9437 | 2.5 |
| TL3_DX_AS_IRX_F015_A | AS | dlt_70 | dlt_70 / trig_momentum_mvote / v3of5_native / {"scale": 0.25, "thr": 0.25} | with | 15/60 | 5.4 / 5.7 | 1418 | 15528 | 9.2 |
| TL3_DX_NP_IRX_F016_A | NP | swing_atr_0.25 | swing_atr_0.25 / trig_trend_ma_ema / cross_native / {"len": 30, "ratio": 3,  | with | 10/150 | 4.8 / 5.8 | 603 | 13532 | 1.0 |
| TL3_DX_LO_IRX_F017_A | LO | vol_750 | vol_750 / trig_trend_hma_turn / turn / {"len": 60, "width": 0.03} | fade | 12/90 | 4.7 / 4.7 | 1437 | 17661 | 3.6 |
| TL3_DX_AS_IRX_F018_A | AS | cdr_160 | cdr_160 / trig_momentum_roc / break_native / {"len": 60, "wd": 1.5} | with | 25/60 | 4.6 / 4.8 | 260 | 7828 | 9.6 |
| TL3_DX_NY_IRX_F019_A | NY | dlt_70 | dlt_70 / trig_momentum_mvote / v3of5_native / {"scale": 0.25, "thr": 0.25} | with | 20/60 | 4.1 / 4.1 | 4987 | 30555 | 20.0 |
| TL3_DX_AS_IRX_F020_A | AS | vsess_30 | vsess_30 / trig_momentum_roc / zero / {"len": 40, "wd": 5} | with | 20/120 | 4.0 / 5.2 | 513 | 13789 | 1.0 |
| TL3_DX_AS_IRX_F021_A | AS | tick_8000 | tick_8000 / trig_levels_round / break_native / {"k": 0.25, "n": 2} | with | 25/120 | 3.9 / 4.4 | 180 | 5176 | 2.2 |
| TL3_DX_AS_IRX_F022_A | AS | tick_8000 | tick_8000 / trig_levels_fvg5 / break_native / {"k": 0.25, "n": 1} | with | 10/60 | 3.8 / 4.0 | 307 | 6151 | 3.9 |
| TL3_DX_LO_IRX_F023_A | LO | tick_500 | tick_500 / trig_trend_ma_ema / cross / {"hyst": 0.0, "len": 20, "width": 3} | fade | 20/150 | 3.7 / 4.2 | 532 | 14212 | 0.9 |
| TL3_DX_NY_IRX_F024_A | NY | vsess_80 | vsess_80 / trig_momentum_er / trend_z / {"len": 20, "thr": 0.5} | with | 25/90 | 3.6 / 5.1 | 941 | 23848 | 11.5 |
| TL3_DX_LO_IRX_F025_A | LO | mom_112 | mom_112 / trig_levels_zones / retest_native / {"M": 6, "tol": 0.0} | fade | 12/120 | 3.6 / 3.7 | 272 | 8736 | 0.7 |
| TL3_DX_LO_IRX_F026_A | LO | cdr_160 | cdr_160 / trig_momentum_roc / break_native / {"len": 60, "wd": 1.5} | with | 12/150 | 3.5 / 4.3 | 391 | 6848 | 0.8 |
| TL3_DX_NY_IRX_F027_A | NY | vol_750 | vol_750 / trig_momentum_mvote / v3of5 / {"scale": 0.5, "thr": 0.25} | with | 25/90 | 3.4 / 3.8 | 3410 | 44330 | 14.5 |
| TL3_DX_NY_IRX_F028_A | NY | dib_70000 | dib_70000 / trig_levels_fib60 / false_break_native / {"M": 1, "k": 0.5} | with | 25/90 | 3.4 / 3.5 | 987 | 23131 | 12.8 |
| TL3_DX_LO_IRX_F029_A | LO | dlt_70 | dlt_70 / trig_momentum_mvote / v3of5_native / {"scale": 0.25, "thr": 0.25} | with | 20/120 | 3.4 / 3.8 | 1414 | 25556 | 3.1 |
| TL3_DX_AS_IRX_F030_A | AS | vsess_30 | vsess_30 / trig_momentum_mvote / v3of5 / {"scale": 0.25, "thr": 0.25} | with | 12/60 | 3.3 / 3.3 | 1571 | 19792 | 7.8 |
| TL3_DX_AS_IRX_F031_A | AS | vsess_30 | vsess_30 / trig_trend_ma_ema / cross / {"hyst": 0.0, "len": 20, "width": 4} | with | 25/150 | 3.2 / 3.5 | 234 | 11224 | 0.9 |
| TL3_DX_LO_IRX_F032_A | LO | mom_112 | mom_112 / trig_levels_zones / retest / {"M": 6, "tol": 0.5} | fade | 12/120 | 3.1 / 3.3 | 296 | 9925 | 0.7 |
| TL3_DX_AS_IRX_F033_A | AS | vsess_80 | vsess_80 / trig_momentum_er / trend_z / {"len": 20, "thr": 0.5} | with | 25/120 | 2.7 / 3.1 | 696 | 25361 | 3.0 |
