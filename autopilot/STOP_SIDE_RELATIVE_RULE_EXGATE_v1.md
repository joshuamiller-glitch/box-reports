# STOP_SIDE_RELATIVE_RULE_EXGATE_v1 (EX-GATE; open design question (e); pre-registered, no tuning on the held-out folds; research only, no spend, no keys, no live)
ANSWER: NO. No base-rate-relative rule reaches the sanity line, let alone 0.80. Every one of the 6 rules x 4 sessions acts on 70-96 trades per 100 (the sanity line fails at > 60), the 'right' share is 0.26-0.43 (the tightened stop hit AND no new best afterwards, exit counted as a final row), and the fit-fold selection rule (right share highest among rules with at least 30 fired fit trades and fires per 100 <= 60) selects NOTHING in any of the 5 folds of any session, so there is no held-out number to report: the held-out read-out is 'no rule eligible'.
## What was tested (fixed in advance)
- Odds: the STATE-ONLY calibrated odds (open result x progress to target x time in trade, out of fold, as in LADDER_STATE_ONLY_BASELINE_EXGATE_v1) of 'stop at -0.25 R is hit and then the trade makes a new best' (the menu level Rm025 of the TIGHTEN labels), asked while the price is above the level. Folds: EX-LON's night folds for Asia / London, EX-NYPM's ET-month folds for NY.
- Rule families (3 fractions each, fixed): A = act when the odds fall to 0.5 / 0.6 / 0.7 of THEIR OWN value at the fill (the first decision row); B = act when the odds fall to 0.5 / 0.6 / 0.7 of the trade's own running maximum of the odds. Persistence 60 consecutive wall seconds (as the PAY packs), first fire only, no veto. Action = the stop moves to -0.25 R at the fill of the carried decision row (cost 0, filled at the level).
- Right: the tightened stop is hit before the bare exit AND no new best (a higher price than any before the hit) follows, with the bare exit price counted as the final row. Not hit before the exit = not right. Fires per 100 are per bare trade (roll days out; Asia 7,071, NY PM 2,669, London 2,847, NY AM 4,387). Insurance price in R from the ladder_insurance arithmetic (stop-fills-at-level, remaining lots vs the bare exit; premium = R given up, payout = R saved).
- Selection / read-out: for each held-out fold the rule is chosen on the other four folds only; the held-out fold is then read. (Per fold right shares of every rule are in STOP_RELATIVE_RULES_<SESSION>_v1.csv.)
## Results, all rules (pooled over folds; the odds are out of fold)
| session | rule | fires per 100 trades | tightened stop hit | right share (pooled) | Target trades touched per 100 | net R per trade | premium / payout R per trade | sanity (> 60 = fail) |
|---|---|---|---|---|---|---|---|---|
| Asia | A_fill@0.5 | 70.2 | 0.54 | 0.358 | 14.6 | -0.014 | 0.144 / 0.129 | FAIL |
| Asia | A_fill@0.6 | 79.9 | 0.63 | 0.376 | 14.7 | -0.020 | 0.194 / 0.174 | FAIL |
| Asia | A_fill@0.7 | 81.7 | 0.64 | 0.380 | 14.7 | -0.021 | 0.201 / 0.180 | FAIL |
| Asia | B_runmax@0.5 | 74.0 | 0.57 | 0.375 | 14.8 | -0.016 | 0.160 / 0.144 | FAIL |
| Asia | B_runmax@0.6 | 88.8 | 0.69 | 0.396 | 14.8 | -0.028 | 0.238 / 0.210 | FAIL |
| Asia | B_runmax@0.7 | 90.2 | 0.70 | 0.399 | 14.8 | -0.028 | 0.242 / 0.214 | FAIL |
| NY PM | A_fill@0.5 | 75.6 | 0.53 | 0.344 | 25.6 | -0.012 | 0.139 / 0.127 | FAIL |
| NY PM | A_fill@0.6 | 82.6 | 0.61 | 0.361 | 25.6 | -0.013 | 0.172 / 0.160 | FAIL |
| NY PM | A_fill@0.7 | 85.0 | 0.63 | 0.365 | 25.7 | -0.020 | 0.191 / 0.171 | FAIL |
| NY PM | B_runmax@0.5 | 77.9 | 0.56 | 0.353 | 25.8 | -0.014 | 0.148 / 0.134 | FAIL |
| NY PM | B_runmax@0.6 | 88.3 | 0.66 | 0.371 | 26.0 | -0.020 | 0.204 / 0.184 | FAIL |
| NY PM | B_runmax@0.7 | 92.1 | 0.69 | 0.374 | 26.0 | -0.023 | 0.226 / 0.202 | FAIL |
| London | A_fill@0.5 | 80.0 | 0.41 | 0.264 | 19.8 | -0.012 | 0.075 / 0.063 | FAIL |
| London | A_fill@0.6 | 86.5 | 0.45 | 0.288 | 19.9 | -0.013 | 0.089 / 0.076 | FAIL |
| London | A_fill@0.7 | 87.7 | 0.46 | 0.293 | 20.0 | -0.013 | 0.090 / 0.077 | FAIL |
| London | B_runmax@0.5 | 89.0 | 0.46 | 0.294 | 20.2 | -0.014 | 0.095 / 0.081 | FAIL |
| London | B_runmax@0.6 | 95.6 | 0.50 | 0.315 | 20.3 | -0.013 | 0.106 / 0.093 | FAIL |
| London | B_runmax@0.7 | 96.2 | 0.51 | 0.319 | 20.3 | -0.014 | 0.107 / 0.093 | FAIL |
| NY AM | A_fill@0.5 | 82.9 | 0.51 | 0.280 | 40.5 | -0.021 | 0.155 / 0.134 | FAIL |
| NY AM | A_fill@0.6 | 85.5 | 0.54 | 0.286 | 40.5 | -0.029 | 0.179 / 0.150 | FAIL |
| NY AM | A_fill@0.7 | 87.1 | 0.55 | 0.289 | 40.5 | -0.030 | 0.190 / 0.160 | FAIL |
| NY AM | B_runmax@0.5 | 88.8 | 0.57 | 0.299 | 40.8 | -0.031 | 0.193 / 0.162 | FAIL |
| NY AM | B_runmax@0.6 | 91.5 | 0.59 | 0.303 | 40.8 | -0.034 | 0.213 / 0.179 | FAIL |
| NY AM | B_runmax@0.7 | 92.9 | 0.61 | 0.304 | 40.8 | -0.040 | 0.228 / 0.187 | FAIL |
Per fold the right share of every rule stays in a narrow band (Asia 0.34-0.41, NY PM 0.32-0.43, London 0.23-0.33, NY AM 0.26-0.34): nothing is hiding in one fold. Held-out pooled (fit-fold choice): 0 fires, because no rule passes the fit-fold eligibility (fires per 100 <= 60) in any fold.
## Why it fails (reading, not a test)
A rule 'act when the odds fall below a fraction of their own value' fires on 70-96% of trades because the state odds of hit-then-new-best at -0.25 R are high at the fill (the price is next to the level) and fall as soon as the trade moves away from the level in either direction: the fall is the price moving, which almost every trade does, not the evidence the rule was meant to catch. The 'running maximum' family fires more often than the 'fill value' family for the same reason. So the base-rate-relative rule on state-only odds replaces one always-on rule by another; it needs odds that carry more than the state (a member's path-based odds) before a relative rule can mean anything.
## Limits
Only state-only odds were used: the path / linear members' calibrated odds are in EX-LON's and EX-NYPM's saved arrays and were not on my side. The script (/mnt/l2/l2vast/_fwd1207/stbase3.py, run per session, ~3 minutes) reads P['hnb_t2'] and can be pointed at member odds by replacing that array; I have not done it. One level only (-0.25 R), no veto, 60 s persistence, 6 rules: a small pre-registered family, as asked. The right definition differs from the interval tables' 'right' only in that the exit price is counted here as a final row (as in the pay_right helper); their ~50% for the absolute rule is not the same cell.
Files: STOP_RELATIVE_RULES_<S>_v1.csv, STOP_RELATIVE_SELECTION_<S>_v1.csv (all-None), STOP_RELATIVE_FIRES_<S>_v1.parquet on serverC in /mnt/l2/l2vast/_exgate_v157/.

# PATH MEMBERS (added; the lead's order: the real tighten members instead of the state baseline)
ANSWER: NO again. With the path members' calibrated odds none of the pre-registered relative rules gets under the sanity line in any of the four sessions (fires per 100 trades: 66-99; > 60 fails), the 'right' share is 0.24-0.41, the fit-fold selection (fires per 100 <= 60) again finds no eligible rule in any of the 5 folds of any session and member, so there is no held-out number to read; no cell reaches 0.80. This closes question (e) for the stop side on the evidence of this test.
## Odds used (all out of fold, the level -0.25 R 'hit then new best')
- Asia and London: EX-LON's raw out-of-fold odds oof_{AW,LW}_v2o_odds_v1.parquet, columns trees_t2_hitnb (the PATH member, LightGBM) and anchor_t2_hitnb (the LINEAR member), joined to the V2 label rows on (book, entry_ns, t_wall) through secin_meta; made calibrated by me with a nested isotonic map: for each of his five folds fit on the other four (every 5th row, weights w, available rows with the label), predict the held-out fold (CAL_trees_/CAL_anchor_<SESSION>.npy; AUC on available rows: Asia path 0.809, linear 0.814; London path 0.781, linear 0.770). He did not save calibrated arrays; calibration is monotone, so ranks are unchanged and only the fractions of own value are affected.
- NY PM and NY AM: EX-NYPM's calibrated OOF odds /tmp/rb/wb/OOF_TIGHTEN_ODDS_{NP,NY}_exnypm_v1.parquet, path_t2_cal (NQ-only LightGBM) and linear_t2_cal (logistic); his file has about half of my decision rows (5.08M of 9.58M for NY PM, 6.59M of 11.2M for NY AM), so the odds were carried forward within each trade over the missing decision rows (98% / 97% of rows end with a value; roll-day trades have none). Folds: his month-index-mod-5.
- The state member is the earlier section (state-only). The stack is not saved.
## Rules (same 6 as above, fixed in advance) plus the absolute reference
A = fraction 0.5 / 0.6 / 0.7 of the odds' own value at the fill; B = fraction 0.5 / 0.6 / 0.7 of the trade's own running maximum of the odds; persistence 60 wall seconds, first fire, action = stop to -0.25 R, cost 0, right = tightened stop hit AND no new best afterwards (exit price counted as a final row). Reference row ABS_q@0.2 (really 0.25) = act when the odds are <= 0.25 (the absolute q of the pages, same 60 s persistence; not EX-NYPM's S = 3 committee with K = 5, which his pages report as 100 of 100 trades at second 5). Selection: fit folds only, highest right share among rules with at least 30 fired fit trades and fires per 100 <= 60.
| session | member odds | rule | fires per 100 trades | tightened stop hit | right share (pooled) | Target trades touched per 100 | net R per trade | premium / payout R per trade | sanity (> 60 = fail) | fit-fold selection: folds with an eligible rule |
|---|---|---|---|---|---|---|---|---|---|---|
| Asia | path (LightGBM) | ABS_q@0.2 | 97.4 | 0.74 | 0.393 | 14.8 | -0.033 | 0.283 / 0.249 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | A_fill@0.5 | 73.6 | 0.52 | 0.363 | 14.6 | -0.008 | 0.128 / 0.120 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | A_fill@0.6 | 78.5 | 0.57 | 0.382 | 14.6 | -0.009 | 0.152 / 0.143 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | A_fill@0.7 | 82.8 | 0.62 | 0.392 | 14.7 | -0.016 | 0.182 / 0.166 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | B_runmax@0.5 | 82.3 | 0.61 | 0.394 | 14.8 | -0.018 | 0.175 / 0.157 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | B_runmax@0.6 | 88.2 | 0.66 | 0.405 | 14.8 | -0.017 | 0.208 / 0.191 | FAIL | 0 of 5 |
| Asia | path (LightGBM) | B_runmax@0.7 | 92.0 | 0.70 | 0.403 | 14.8 | -0.022 | 0.236 / 0.214 | FAIL | 0 of 5 |
| Asia | linear (logistic) | ABS_q@0.2 | 97.4 | 0.74 | 0.394 | 14.8 | -0.033 | 0.283 / 0.250 | FAIL | 0 of 5 |
| Asia | linear (logistic) | A_fill@0.5 | 68.6 | 0.50 | 0.345 | 14.6 | -0.010 | 0.123 / 0.113 | FAIL | 0 of 5 |
| Asia | linear (logistic) | A_fill@0.6 | 73.5 | 0.54 | 0.366 | 14.7 | -0.010 | 0.141 / 0.131 | FAIL | 0 of 5 |
| Asia | linear (logistic) | A_fill@0.7 | 78.2 | 0.59 | 0.383 | 14.7 | -0.010 | 0.163 / 0.152 | FAIL | 0 of 5 |
| Asia | linear (logistic) | B_runmax@0.5 | 80.3 | 0.61 | 0.391 | 14.8 | -0.019 | 0.175 / 0.156 | FAIL | 0 of 5 |
| Asia | linear (logistic) | B_runmax@0.6 | 84.6 | 0.65 | 0.400 | 14.8 | -0.019 | 0.196 / 0.177 | FAIL | 0 of 5 |
| Asia | linear (logistic) | B_runmax@0.7 | 88.9 | 0.68 | 0.407 | 14.8 | -0.019 | 0.218 / 0.200 | FAIL | 0 of 5 |
| London | path (LightGBM) | ABS_q@0.2 | 99.3 | 0.53 | 0.326 | 20.3 | -0.013 | 0.117 / 0.104 | FAIL | 0 of 5 |
| London | path (LightGBM) | A_fill@0.5 | 86.6 | 0.39 | 0.281 | 19.6 | -0.007 | 0.065 / 0.058 | FAIL | 0 of 5 |
| London | path (LightGBM) | A_fill@0.6 | 89.8 | 0.43 | 0.299 | 19.7 | -0.008 | 0.075 / 0.067 | FAIL | 0 of 5 |
| London | path (LightGBM) | A_fill@0.7 | 92.3 | 0.45 | 0.306 | 20.0 | -0.011 | 0.086 / 0.075 | FAIL | 0 of 5 |
| London | path (LightGBM) | B_runmax@0.5 | 96.1 | 0.49 | 0.324 | 20.1 | -0.005 | 0.094 / 0.090 | FAIL | 0 of 5 |
| London | path (LightGBM) | B_runmax@0.6 | 97.8 | 0.51 | 0.330 | 20.1 | -0.006 | 0.104 / 0.099 | FAIL | 0 of 5 |
| London | path (LightGBM) | B_runmax@0.7 | 98.9 | 0.53 | 0.330 | 20.3 | -0.011 | 0.113 / 0.103 | FAIL | 0 of 5 |
| London | linear (logistic) | ABS_q@0.2 | 99.3 | 0.53 | 0.327 | 20.3 | -0.013 | 0.118 / 0.105 | FAIL | 0 of 5 |
| London | linear (logistic) | A_fill@0.5 | 80.0 | 0.35 | 0.237 | 19.6 | -0.009 | 0.060 / 0.050 | FAIL | 0 of 5 |
| London | linear (logistic) | A_fill@0.6 | 83.9 | 0.38 | 0.262 | 19.9 | -0.011 | 0.069 / 0.058 | FAIL | 0 of 5 |
| London | linear (logistic) | A_fill@0.7 | 87.1 | 0.41 | 0.274 | 20.1 | -0.009 | 0.075 / 0.066 | FAIL | 0 of 5 |
| London | linear (logistic) | B_runmax@0.5 | 93.7 | 0.47 | 0.316 | 20.3 | -0.006 | 0.089 / 0.082 | FAIL | 0 of 5 |
| London | linear (logistic) | B_runmax@0.6 | 96.0 | 0.50 | 0.326 | 20.3 | -0.008 | 0.099 / 0.092 | FAIL | 0 of 5 |
| London | linear (logistic) | B_runmax@0.7 | 97.4 | 0.52 | 0.327 | 20.3 | -0.012 | 0.109 / 0.098 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | ABS_q@0.2 | 85.9 | 0.66 | 0.366 | 25.2 | -0.027 | 0.204 / 0.177 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | A_fill@0.5 | 65.6 | 0.48 | 0.330 | 23.6 | -0.002 | 0.102 / 0.100 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | A_fill@0.6 | 71.9 | 0.53 | 0.348 | 24.3 | -0.012 | 0.132 / 0.121 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | A_fill@0.7 | 76.9 | 0.58 | 0.355 | 24.6 | -0.016 | 0.156 / 0.140 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | B_runmax@0.5 | 69.3 | 0.51 | 0.335 | 23.9 | -0.012 | 0.122 / 0.109 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | B_runmax@0.6 | 76.9 | 0.58 | 0.355 | 24.8 | -0.020 | 0.155 / 0.135 | FAIL | 0 of 5 |
| NY PM | path (NQ-only LightGBM) | B_runmax@0.7 | 81.3 | 0.62 | 0.364 | 25.0 | -0.023 | 0.177 / 0.154 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | ABS_q@0.2 | 90.2 | 0.70 | 0.372 | 25.2 | -0.030 | 0.232 / 0.201 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | A_fill@0.5 | 66.8 | 0.49 | 0.334 | 23.6 | -0.002 | 0.106 / 0.104 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | A_fill@0.6 | 71.2 | 0.53 | 0.346 | 24.0 | -0.015 | 0.132 / 0.117 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | A_fill@0.7 | 75.2 | 0.57 | 0.358 | 24.4 | -0.022 | 0.155 / 0.133 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | B_runmax@0.5 | 75.1 | 0.55 | 0.352 | 24.8 | -0.015 | 0.146 / 0.131 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | B_runmax@0.6 | 80.8 | 0.62 | 0.359 | 25.0 | -0.028 | 0.181 / 0.153 | FAIL | 0 of 5 |
| NY PM | linear (logistic) | B_runmax@0.7 | 85.2 | 0.66 | 0.370 | 25.1 | -0.029 | 0.204 / 0.176 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | ABS_q@0.2 | 92.0 | 0.64 | 0.303 | 39.5 | -0.050 | 0.241 / 0.191 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | A_fill@0.5 | 68.2 | 0.40 | 0.242 | 36.1 | -0.015 | 0.103 / 0.088 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | A_fill@0.6 | 72.8 | 0.44 | 0.258 | 37.3 | -0.018 | 0.124 / 0.106 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | A_fill@0.7 | 76.9 | 0.48 | 0.272 | 38.0 | -0.021 | 0.143 / 0.122 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | B_runmax@0.5 | 80.2 | 0.50 | 0.280 | 39.0 | -0.021 | 0.148 / 0.127 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | B_runmax@0.6 | 84.2 | 0.54 | 0.290 | 39.2 | -0.029 | 0.177 / 0.148 | FAIL | 0 of 5 |
| NY AM | path (NQ-only LightGBM) | B_runmax@0.7 | 88.8 | 0.59 | 0.302 | 39.3 | -0.032 | 0.207 / 0.175 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | ABS_q@0.2 | 92.1 | 0.64 | 0.303 | 39.4 | -0.050 | 0.243 / 0.193 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | A_fill@0.5 | 71.9 | 0.46 | 0.260 | 36.3 | -0.024 | 0.133 / 0.109 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | A_fill@0.6 | 76.8 | 0.50 | 0.270 | 37.7 | -0.028 | 0.154 / 0.126 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | A_fill@0.7 | 80.9 | 0.53 | 0.280 | 38.4 | -0.029 | 0.173 / 0.144 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | B_runmax@0.5 | 84.9 | 0.56 | 0.293 | 38.9 | -0.032 | 0.187 / 0.155 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | B_runmax@0.6 | 87.7 | 0.59 | 0.299 | 39.2 | -0.037 | 0.206 / 0.170 | FAIL | 0 of 5 |
| NY AM | linear (logistic) | B_runmax@0.7 | 90.3 | 0.61 | 0.301 | 39.3 | -0.040 | 0.223 / 0.183 | FAIL | 0 of 5 |
Reading: the absolute line acts on 97-99% of trades again (the base rate of 'hit then new best' at this level is about 0.1, so odds <= 0.25 are almost always true). The relative rules cut that to 66-92% but not below the line; with the path member the right share is a few points higher than with the state alone (Asia 0.36-0.41 against 0.36-0.40; no better), so the path member's extra information does not change the picture. The linear member behaves like the path member. Net R per trade is between -0.002 and -0.05 for every rule; Target trades touched 14-40 per 100.
Files: STOP_RELATIVE_PATH_{RULES,SELECTION,FIRES}_<SESSION>_<member>_v1 on serverC in /mnt/l2/l2vast/_exgate_v157/; script /mnt/l2/l2vast/_fwd1207/stbase4b.py (arguments: session, odds .npy, tag), calibration script /tmp/calib.py (serverC).
