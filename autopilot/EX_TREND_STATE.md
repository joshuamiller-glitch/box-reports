# EX-LON: in-day trend state, measurement and the 7 Dec case (order 14:20Z 9 Dec, items 1, 2, 4; research only)

## 1. State series (known at the signal, no hindsight)
Per-minute series on EX-FIT's corrected 1-minute NQ bars (rows_fx/time_m_1, 2023-04-03 .. 2026-12-08 00:13 ET; one row per minute from the first bar of each trading day = 18:00 ET open; closes forward-filled): c = last close; three ratios = (c - reference) / usual, usual = median over the PRIOR 20 trading days (needs >= 8) of the absolute move of the same quantity at the same clock minute since the 18:00 open: r_open (reference = the 18:00 open), r_sess (reference = the open of the current session: Asia / London / pre / NY AM / NY PM / close), r_vwap (reference = day VWAP so far, bar-volume weighted, from the 18:00 open). State = down-trend when ratio <= -X, up-trend when >= +X, X in 0.75 / 1.0 / 1.5 / 2.0. An entry at time t uses the last completed minute <= t. File (serverC): /mnt/l2/l2vast/_exlon9/state/inday_state_1m.parquet (1,331,400 rows: ts = minute end epoch s, td, m = minutes since the 18:00 open, c, r_open, r_sess, r_vwap). Builder s40_state.py (same folder).

## 2. Measurement (latest honest v116 x4, fx5, exact trades; 22,298 trades = 27 books; 202511 zeroed; net = gross - 4.84 per lot; R = gross points / stop points; stop share = exits by stop with R < -0.7)
Sets: Asia TL3_EXF_RP_S7_AS_fx5_x4_TG, London TL3_EXL_LONX_A03G03_x4_TG, NY AM TL3_EXF_RP_S9_NY_fx5_x4_TG, NY PM TL3_EXF_RK_NPLIVE_x4_TG. WITH = trade side matches the state, AGAINST = opposite, NEUTRAL = |ratio| < X. Table below: r_open, X = 1.0 (all four X and the two other references are in the CSVs: autopilot/trend_measure_session.csv, trend_measure_fade.csv, trend_measure_book.csv with per-book, per-lot and every window).

### r_open X=1.0, last 6 months, by session (n / win rate / avg R / income x4 $k / stop share)
| group | WITH | AGAINST | NEUTRAL |
|---|---|---|---|
| AS | 505 / 0.52 / +0.166 / +724k / 0.39 | 73 / 0.45 / +0.325 / +172k / 0.47 | 580 / 0.47 / +0.055 / +151k / 0.44 |
| LO | 473 / 0.55 / +0.108 / +226k / 0.40 | 81 / 0.49 / -0.025 / -15k / 0.26 | 502 / 0.53 / +0.084 / +308k / 0.29 |
| NY | 355 / 0.72 / +0.149 / +569k / 0.21 | 227 / 0.68 / +0.016 / +35k / 0.25 | 765 / 0.67 / +0.086 / +864k / 0.27 |
| NP | 134 / 0.63 / +0.090 / -14k / 0.19 | 185 / 0.63 / +0.090 / +147k / 0.25 | 361 / 0.65 / +0.133 / +528k / 0.20 |
| fade books | 361 / 0.58 / +0.102 / +175k / 0.34 | 215 / 0.60 / +0.056 / +100k / 0.27 | 796 / 0.59 / +0.096 / +752k / 0.29 |
| trend books | 1106 / 0.59 / +0.147 / +1330k / 0.33 | 351 / 0.61 / +0.085 / +238k / 0.28 | 1412 / 0.58 / +0.079 / +1100k / 0.32 |

### r_open X=1.0, last 12 months, by session (n / win rate / avg R / income x4 $k / stop share)
| group | WITH | AGAINST | NEUTRAL |
|---|---|---|---|
| AS | 878 / 0.56 / +0.238 / +1655k / 0.35 | 124 / 0.48 / +0.295 / +283k / 0.44 | 926 / 0.47 / +0.058 / +218k / 0.41 |
| LO | 831 / 0.54 / +0.088 / +364k / 0.39 | 171 / 0.52 / +0.066 / +40k / 0.25 | 867 / 0.55 / +0.114 / +535k / 0.26 |
| NY | 653 / 0.71 / +0.157 / +1085k / 0.22 | 411 / 0.70 / +0.056 / +192k / 0.23 | 1391 / 0.67 / +0.075 / +1318k / 0.27 |
| NP | 253 / 0.61 / +0.043 / +59k / 0.20 | 328 / 0.60 / +0.088 / +261k / 0.25 | 642 / 0.62 / +0.125 / +763k / 0.21 |
| fade books | 653 / 0.58 / +0.101 / +491k / 0.33 | 379 / 0.59 / +0.067 / +145k / 0.27 | 1390 / 0.58 / +0.107 / +1305k / 0.28 |
| trend books | 1962 / 0.60 / +0.168 / +2671k / 0.31 | 655 / 0.63 / +0.114 / +631k / 0.26 | 2436 / 0.59 / +0.077 / +1529k / 0.30 |

### r_open X=1.0, all history 2023-09..2026-10, by session (n / win rate / avg R / income x4 $k / stop share)
| group | WITH | AGAINST | NEUTRAL |
|---|---|---|---|
| AS | 2474 / 0.54 / +0.176 / +3294k / 0.29 | 305 / 0.46 / +0.157 / +473k / 0.39 | 2458 / 0.51 / +0.101 / +1442k / 0.29 |
| LO | 2258 / 0.53 / +0.079 / +875k / 0.31 | 588 / 0.54 / +0.064 / +399k / 0.20 | 2610 / 0.53 / +0.062 / +907k / 0.22 |
| NY | 2094 / 0.66 / +0.128 / +3076k / 0.23 | 1228 / 0.66 / +0.024 / +293k / 0.21 | 4001 / 0.65 / +0.077 / +3226k / 0.22 |
| NP | 878 / 0.63 / +0.091 / +750k / 0.18 | 1144 / 0.57 / +0.065 / +1074k / 0.23 | 2260 / 0.58 / +0.077 / +1650k / 0.21 |
| fade books | 1906 / 0.56 / +0.102 / +1467k / 0.28 | 1254 / 0.55 / +0.029 / +328k / 0.25 | 4088 / 0.56 / +0.078 / +2549k / 0.24 |
| trend books | 5798 / 0.59 / +0.132 / +6527k / 0.26 | 2011 / 0.61 / +0.076 / +1912k / 0.22 | 7241 / 0.59 / +0.080 / +4676k / 0.23 |

Other X / references (r_open, all history, all sessions, entries / avg R / income x4): X = 0.75: AGAINST 4,099 / +0.065 / +2,794k, WITH 9,135 / +0.116 / +8,892k; X = 1.5: AGAINST 2,174 / +0.047 / +1,382k, WITH 5,352 / +0.150 / +6,577k; X = 2.0: AGAINST 1,476 / +0.036 / +777k, WITH 3,740 / +0.158 / +4,678k. r_sess X = 1.0: AGAINST 2,838 / +0.036 / +1,776k; r_vwap X = 1.0: AGAINST 2,620 / +0.062 / +2,043k. Last 12 months r_open X = 1.0: AGAINST 1,034 / +0.097 / +775k; WITH 2,615 / +0.152 / +3,162k.

READING (item 2): entries AGAINST the in-day state are NOT losers on average. They earn less per trade than WITH entries (average R 0.04-0.10 against 0.12-0.19; at X = 1.0 all history 0.058 against 0.125) but every group is positive in income: AGAINST 2,240k of 17.5M over all history (13%), 775k in the last 12 months; win rate is lower AGAINST only in Asia (0.45-0.48 against 0.52-0.56). Only two cells are negative: London AGAINST in the last 6 months (-15k, 81 trades) and NP WITH in the last 6 months (-14k). Fade books AGAINST: avg R +0.029 (all history), +0.067 (12m), +0.056 (6m), income +328k / +145k / +100k, i.e. the weakest group but still positive; trend books AGAINST +0.076 / +0.114 / +0.085. So rule (a) skip would remove +2.2M x4 of income (all history) at X = 1.0 and rule (b) half size about +1.1M; whether the drawdown falls enough to pay for that is the exact-row question (item 3, EX-GATE), but nothing in the measurement says the against trades are where the money is lost: the stop share of AGAINST (0.21-0.26 NY / NP, 0.39 Asia) is not higher than WITH except in Asia.

## 4. 7 Dec as a case (live table 16:55Z 8 Dec, 27 closed trades, live day -54,150 at the 14:16 ET cut)
State at each live signal (minute before the signal; file trend_case_7dec.csv). Down-trend by r_open from 14:34Z-signal on (ratio -1.0 to -1.6; the NQ move from 18:00 ET was 600 points). Candidates:
- LNA03 long 09:38:53Z (-19,430): r_open -0.01 (no trend), r_sess +2.27 (an up-state: the long is WITH it), r_vwap +0.59: NO variant flags it; the in-day state cannot skip it. It is the single largest loss and a fade at the value-area edge inside a flat state.
- NFA long 14:35:30Z (-9,660): r_open -1.57, r_vwap -2.36: AGAINST at X = 0.75 / 1.0 / 1.5 (r_open), at every X for r_vwap; the second NFA long 14:58:59Z (+2,505, ratchet) is AGAINST at X <= 1.0 (r_open) / 1.5 (r_vwap).
- NPA02 longs 18:20 / 18:40 / 19:10Z (+305, -4,115, -4,075): r_open -1.02 / -1.04 / -1.13: AGAINST at X = 0.75 and 1.0 only; NPA04 long 18:09Z (+1,995) the same.
- Also AGAINST: MX16 short 23:25Z (-7,660; the up-state at the open, r_open +1.05, X <= 1.0) and the NY-FIB long 14:34Z (+9,610, r_open -1.54).
Day result live -54,150 (27 trades). With the rule (r_open) skipping every AGAINST entry: X = 0.75 and 1.0: 8 trades skipped (-11,095), day -43,055 (+11.1k); halving instead: -48,602; X = 1.5: skips NY-FIB long (+9,610) and NFA long (-9,660): -54,100 (no change); X = 2.0: nothing. r_vwap X = 1.0: 5 trades (-9,280), day -44,870; r_sess X = 1.0: skips MX16 short, LNB07 short, NY-FIB long: day -52,415. So the best rule would have recovered about 11k of the 54k on 7 Dec (20%), and the big losses (LNA03 -19.4k, NMA06 shorts -36.7k, which are WITH the down-state) are not touched; the rule also skips a +9.6k winner (NY-FIB long).

VERDICT (items 1, 2, 4): state file delivered; the measurement does not show the against-state entries to be a loss pocket (positive income in every window except two small cells), and on 7 Dec the best state rule recovers 20% of the day without touching the two largest losers. Rules (a)/(b)/(c) go to EX-GATE's exact whole-book rows (item 3) with that prior: expect an income cost of the order of the AGAINST income.
