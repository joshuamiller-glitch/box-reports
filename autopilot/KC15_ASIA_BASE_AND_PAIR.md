KC15 ASIA BASE AND PAIR (EX-GATE, exact engine, K15 lots = 15,000 dollar cap, clip on KO-FIB and AS-RSI, ER half, AS-FADE bare)
DATA NOTE: the month 2025-11 has one corrupt print in the tape (Asia KO-FIB trade entered 2025-11-27 23:51Z, exit price -0.25, a -9M dollar trade). It is excluded from every figure below (windows without 2025-11; per-night files drop that one trade). K10 rows already excluded 2025-11.
Windows: history = 2024-07..2026-12 without 2025-11 (29 months); 32w / 13w / 8w / 6w = last weeks to 2026-12-07. Dollars.
                      income    worst day   max DD     largest loss  days below half  15 worst days
KC15 base (history)   2,350k    -61.5k      207.1k     -14.8k        151              -
KC15 + PAIR alone     +73.3k vs base ; worst day -61.5k -> -54.1k ; max DD 207.1k -> 204.9k ; largest loss -14.8k ; days below half 154 ; 15 worst days +236.7k better
PAIR alone, windows (change vs base, worst day base -> pair): 32w +58.8k (-52.2k -> -46.7k) ; 13w +39.8k (-52.2k -> -46.7k) ; 8w +46.6k (-52.2k -> -28.6k) ; 6w +51.1k (-52.2k -> -28.6k); max DD 8w 162.2k -> 109.8k
2026 only (flags window): PAIR alone +183.4k (income 1,482k), worst day -61.5k -> -46.7k, max DD 162.9k -> 153.2k, days below half 84 -> 83, 15 worst days +250.2k.
M-SIZE (sidecar trio, flags on entry rank) on top of PAIR, K15, 2026: change vs base, then vs pair alone
 10% + pair: +67.1k (-116.3k vs pair)  32w +31.1k (-27.7k)  13w +32.0k (-7.8k)  8w +37.2k (-9.4k)  6w +52.1k (+1.0k) | worst day 2026 -46.7k (same) , 8w -26.2k vs -28.6k | max DD 8w 107.5k vs 109.8k | 15 worst days +274.1k vs +250.2k (+23.9k)
  5% + pair: +102.7k (-80.7k vs pair)  32w +53.2k (-5.6k)  13w +40.7k (+0.9k)  8w +46.7k (+0.2k)  6w +50.5k (-0.6k) | worst day -46.7k (same), 8w -27.4k vs -28.6k | max DD 8w 106.7k vs 109.8k | 15 worst days +266.0k vs +250.2k (+15.8k)
READ: same shape as at K10: M-SIZE (trio) does not add income on top of the pair in 2026 or the last 32 weeks, it is about flat in the last 13/8/6 weeks (5% dial: +0.9k / +0.2k / -0.6k), and it improves the 15 worst days by 16k to 24k, the last-8-week worst day by 1.2k to 2.4k and max DD by 2-3k. 5% costs less income than 10%.
Last 25 nights (net, per-night files, 2025-11 trade removed): KC15 base -24.0k ; pair alone +27.1k ; pair + M-SIZE 5% +26.5k ; pair + M-SIZE 10% +28.1k (these two cover 2026 nights only; their last 25 nights are the same nights).
15 worst nights (history): base -738.9k ; pair -608.8k.
Per-night files (night = exit time in ET + 6 h): autopilot/EXGATE_KC15_BASE_pernight_v1.csv, EXGATE_KC15_PAIR_pernight_v1.csv, EXGATE_KC15_PAIR_MSIZE5trio_pernight_v1.csv, EXGATE_KC15_PAIR_MSIZE10trio_pernight_v1.csv. Rows: autopilot/EXGATE_K15_rows_K15P_AS_v1.csv (pair, history), _K15P26_ (pair, 2026), _K15T_ (M-SIZE + pair, 2026).
Pair flags come from the KC15 base closes (806 strict stops).
NY AM WL05 on NODE+OFI at K15 (cells TL3_V157WL15_NY_NODEOFI): +112.4k history (NODE +62.2k, OFI +50.3k), 32w +71.9k, 13w +44.4k, 8w +17.0k, 6w +14.5k ; worst day -41.7k unchanged ; max DD 163.9k -> 141.6k ; days below half 323 -> 332 ; 15 worst days +3.6k. Rows: autopilot/EXGATE_K15_rows_K15WL_NY_v1.csv.

ADDENDUM (EX-GATE, K15, Asia, increment of M-SIZE on top of the pair; ALL rows below from the SAME 2026-only runs; correction: the 32w figure of pair alone in the first part (+58.8k) came from the full-history run, whose 32-week list includes 2025 weeks, so it is not comparable with the 2026-only M-SIZE rows; the 32w pair-alone comparable figure is +87.9k)
change vs KC15 base, 2026 / 32w / 13w / 8w / 6w ; increment over pair alone ; worst day 8w ; max DD 8w ; 15 worst days
pair alone                   +183.4 / +87.9 / +39.8 / +46.6 / +51.1 | - | -28.6 | 109.8 | +250.2
RESEARCH (v4 flags) 5% + pair +194.0 / +94.2 / +49.5 / +54.4 / +55.7 | +10.6 / +6.3 / +9.7 / +7.8 / +4.6 | -28.6 | 106.8 | +252.3 (+2.1)
RESEARCH (v4 flags) 10% + pair +124.7 / +60.8 / +42.2 / +50.4 / +55.1 | -58.7 / -27.1 / +2.4 / +3.8 / +4.0 | -27.4 | 108.6 | +257.7 (+7.4)
TRIO 5% + pair               +102.7 / +53.2 / +40.7 / +46.7 / +50.5 | -80.7 / -34.7 / +0.9 / +0.2 / -0.6 | -27.4 | 106.7 | +266.0 (+15.8)
TRIO 10% + pair              +67.1 / +31.1 / +32.0 / +37.2 / +52.1 | -116.3 / -56.8 / -7.8 / -9.4 / +1.0 | -26.2 | 107.5 | +274.1 (+23.9)
Worst day 2026 -46.7k and largest loss -14.6k to -14.8k in all rows. Days below half 2026: pair 83, research 5% 83, research 10% 80, trio 5% 83, trio 10% 81.
READ: same as K10. The research-team flags at 5% are the only row that is positive over the pair in every window (+4.6k to +10.6k); at 10% they cost 59k in 2026 and are +2k to +4k recently. The trio costs income in 2026 and 32w and is flat in the last 13/8/6 weeks, with bigger worst-day help. If the bundle is the v4 research-team flags: start at 5%. Rows: autopilot/EXGATE_K15_rows_K15R_AS_v1.csv (research), _K15T_ (trio).
