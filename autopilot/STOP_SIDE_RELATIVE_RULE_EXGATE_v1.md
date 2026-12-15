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
