# NY causality audit (EX-NYPM, 13 Dec 2026): every input the NY sets use
Method: for 200 random decision rows (100 NY AM + 100 NY PM, steps 60 / 180 / 300 / 600 / 900 / 1500 / 2400 / 3600 s) each input is RECOMPUTED by independent code from data that exists at the decision second D only (prints hard-truncated at D, bars that completed before D, trades that entered before the entry and outcomes only of trades already exited), and compared with the stored value. D = fill print time + t. Scripts: code/ex_nypm_bundle/audit.py, audit2.py, desk_recipe.py. Max abs difference, 200 rows (199 for desk/range).
| input | what it is | exact window | latest data used vs D | causal? | max diff |
|---|---|---|---|---|---|
| opT opR | open P&L in target / stop units | prints from the fill print to D, closed at D | last print at or before D | yes (truncated recompute) | 0.0 |
| pkT pkR | peak open P&L | fill .. D | <= D | yes | 0.0 |
| gbT, N1_pbR | give-back from the peak | fill .. D | <= D | yes | 0.0 |
| wR | worst open P&L (as a positive) | fill .. D | <= D | yes | 0.0 |
| N2_sec_best | seconds since the peak was first reached | fill .. D | <= D | yes | 0.0 |
| N4_chg30R, N5_chg60R | price change over 30 / 60 s | last print <= D vs last print <= D-30 / D-60 | <= D | yes | 0.0 |
| N6_d30, N7_d60 | buy-minus-sell volume share over 30 / 60 s | (D-w, D] | <= D | yes | 0.0 |
| N8_pace30 | print rate 30 s vs 300 s | (D-30, D] and (D-300, D] | <= D | yes | 0.0 |
| N9_big30 | share of volume in prints >= 10 lots | (D-30, D] | <= D | yes | 0.0 |
| N12_rng60R | price range over 60 s in stops | (D-60, D] | <= D | yes | 0.0 |
| N10_half_done | peak >= 0.5 T and 2+ lots | from pkT | <= D | yes (pkT checked) | 0.0 |
| N11_lots_share | remaining lot share after the half | from N10 and lots at entry | <= D | yes | by construction |
| age_s, T_over_R, side, bookc, et_min, tobell | t since fill; target/stop; side; book code; ET minute + t/60; 960 - et_min | entry facts | at entry / D | yes | by construction |
| N3_dstopR | distance to the stop in stops (EX-GATE label-file field at that second) | field of the decision row at t | stop in force at t | believed yes; NOT recomputed here (EX-GATE labels): EX-GATE to confirm it is the stop in force at t and not the later moved stop | n/a |
| F1_es5 F2_es2 F3_rty5 F4_ym5 F5_j65 F6_esnq5 | 1-minute futures returns (ES 5 / 2 min, RTY, YM, 6J, ES minus NQ) | last 1-minute bar that STARTED at or before D-60 s (so ends at or before the entry second + t + 1) | up to 1 s AFTER D in about 1 row of 60 | NEARLY: 4 of 200 rows differ (max 0.13 percent return) when the bar end is required <= the entry second + t; a <1 s look-ahead at minute boundaries. Live computes from completed bars, so the live value equals the strict one. Rebuild with 'bar end <= D' recommended | 0.13 (4 rows) |
| TX_sv10 / 30 / 60 / 180, TX_volratio30, TX_n30, TX_max30, TX_absorb60, TX_sweep30, TX_sv30_share (tape recipe v2) | tape readings | (D-w, D], open at the start, closed at D | <= D | yes (truncated recompute) | 0.0 |
| change-point inputs (opR pkR wR N1_pbR N3_dstopR N4_chg30R N8_pace30 N12_rng60R) | the 8 path inputs of the NY AM take | as above | <= D | yes except N3 (see above) | 0.0 |
| DS_n_before, DS_stops_before, DS_min_since_stop, DS_pnl_before, DS_open_same, DS_open_opp | what the other books of the session did | trades that ENTERED before this entry on the same ET day; outcomes only for trades that had EXITED by the entry | <= entry | yes (rebuilt in stop multiples) | 0.0 (6.7e-16) |
| RG_pos, RG_range_R, RG_vwap_R, RG_or_R, RG_prior_close_R, RG_prior_hi_R, RG_prior_lo_R | entry vs the RTH range, VWAP, opening range, prior day | 1-minute bars that STARTED before the entry minute, the opening range from those bars only, the previous RTH day's final levels | < the entry minute | yes AFTER the 13 Dec fix (the first version read the whole 09:30-10:00 opening range: LEAK for NY AM entries before 10:00, retracted) | 0.0 |
| dial thresholds, weights | quantiles of training scores; half-life weights | training rows only (rolling: months before the test month; fixed ends: rows up to the end) | training | yes | by construction |
| model targets | exact per-step gain / full-stop label | future by design (targets, not inputs) | n/a | not an input | n/a |
Findings: (1) one real leak, already retracted: the opening range in the first desk/range build; (2) one edge case, F1-F6, a look-ahead of under one second at minute boundaries in about 2 percent of rows (live is strict, so research is very slightly optimistic); (3) N3_dstopR comes from the EX-GATE label field and was not recomputed; everything else matches a truncated recompute exactly. Nothing shipped depends on the desk / range inputs; the shipped sets use the 30 in-trade inputs (including F1-F6 and N3), the tape readings (NYPM cut_half option, not in the first-night path) and the change-point inputs.
