# EX-LON: KO_NMA06 / KO_NMD03 / KO_N0083, first-bar entries and the live-vs-engine entry (order 18:45Z item 3 (a)(b)(c); research only; partial 19:00Z)

## (a) NMA06 first-bar entries in the history (honest v116 x4 exact trades, 572 trades 2023-09..2026-10)
184 of 572 (32.2%) enter on the FIRST 13-minute bar of NY AM (09:43 ET close). Income x4 / per lot / wins / average R / full-stop share:
| window | first bar (09:43) n | win | avg R | income x4 | per lot | stops | rest n | win | avg R | income x4 | per lot | stops |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| all | 184 | 0.685 | +0.146 | +516k | +187 | 0.28 | 388 | 0.593 | +0.099 | +709k | +150 | 0.17 |
| 2023 | 18 | 0.667 | +0.091 | +15k | +48 | 0.17 | 33 | 0.545 | +0.053 | +60k | +130 | 0.18 |
| 2024 | 56 | 0.643 | +0.093 | +129k | +153 | 0.30 | 120 | 0.558 | +0.076 | +184k | +131 | 0.13 |
| 2025 | 59 | 0.661 | +0.111 | +145k | +169 | 0.32 | 137 | 0.591 | +0.085 | +198k | +121 | 0.18 |
| 2026 | 51 | 0.765 | +0.265 | +228k | +302 | 0.24 | 98 | 0.653 | +0.160 | +268k | +219 | 0.20 |
| last 12 m | 56 | 0.750 | +0.242 | +244k | +295 | 0.25 | 114 | 0.632 | +0.127 | +244k | +176 | 0.22 |
| last 6 m | 35 | 0.800 | +0.317 | +207k | +390 | 0.20 | 62 | 0.613 | +0.123 | +151k | +198 | 0.21 |
So the first bar is the best part of the book in every year and carries 58% of the last-6-month income (207k of 357k). Live since 1 Dec: first-bar entries 12-03 (5 lots long, stop), 12-07 (20 short, stop), 12-09 (20 long, stop): 0 of 3-4 against a history win rate of 0.75-0.80 (0.2^4 = 0.0016).
Every other live book's first-bar share (entry inside the first 15 minutes of its session start; file wrong/firstbar_all_books.csv): NFA 57%, NMU10 56%, NMC01 54%, NY-FIB 38%, NK2 33%, NMA06 32%, NMA04 25%, NMD03 21%, NP-DOW 20%, NP-BOND 17%, LNC08 17%, NPA10 12%, MX16 12%, LNB04 10%, LNH07 / LNB07 / LNB09 8-9%, NPA02 8%, LNG03 6%, NPA04 5%, LNA03 4%; Asia books other than MX16 have no entry in the first 15 minutes (the delay). Income per trade type is in the CSV. Highest first-bar edge in the last 6 months: NMD03 (12 trades, avg R +1.46, +204k), NMC01 (58, +0.18), NMU10 (47, +0.42), NMA06 (35, +0.32); negative: NFA (-0.02), LNB07 (-0.03), LNH07 (-0.12).

## (b) How the entry is built (code read, th_grid/trig_bands_regchan.py, gcore2.py)
NMA06 = bands regchan break_stderr_native on row time_m_13. Band: rolling OLS over the last L closes of the row's continuous close array (L = max(round(clk x 60 / seconds-per-bar), 3), at least 4 for 13-minute bars), endpoint smoothed by SMA(3), +/- k x standard error; the row is continuous across session codes, so the band at the first NY AM bar (09:43) is built from the closes of the 08:30-09:30 pre-session bars (code 2) plus the 09:30-09:43 bar: yes, it uses the 08:30-09:30 closes. Signal = first close outside the band. ENTRY PRICE IN THE ENGINE: neither the bar-close print nor the next print: ctx.I0 = first print at least 1.000 s after the bar close (searchsorted(ts, tc + 10^9)) plus a per-session slippage term; brackets measured from that fill. Live fills 0.12-0.37 s after the close.

## (c) The live trades against the engine (tape of 1-7 Dec; engine = EX-FIT's chain probes, same code; gap = how much worse live's fill is than the engine's, points)
| book | live signal (UTC) | side | lots | live fill | engine entry (first print >= 1 s) | gap | last print before the bar close | first print >= 300 ms | engine result pts | live result pts |
|---|---|---|---|---|---|---|---|---|---|---|
| NMA06 | 12-03 14:43:01 | long | 5 | 27435.75 | 27433.00 | 2.75 worse | 27437.50 | 27435.75 | +40.00 (target in 18 s) | -60.35 (stop; best was +39.0) |
| NMA06 | 12-03 16:01:01 | long | 5 | 27630.20 | 27629.50 | 0.70 worse | 27632.75 | 27631.50 | +40.00 | +40.05 |
| NMA06 | 12-04 15:09:01 | short | 3 | 26889.58 | NO ENGINE EVENT | - | - | - | - | -60.25 |
| NMA06 | 12-07 14:43:02 | short | 20 | 26550.81 | 26553.00 | 2.19 worse | 26561.25 | 26551.50 | -60.48 | -61.35 |
| NMA06 | 12-07 16:27:01 | short | 10 | 26452.00 | NO ENGINE EVENT (engine bar delta +75 vs live -26) | - | 26460.50 | 26460.0 | - | -60.75 |
| NMD03 | 12-03 14:36:43 | long | 16 | 27432.75 | 27431.75 | 1.00 worse | 27430.75 | - | -15.29 | -15.61 |
| NMD03 | 12-03 15:31:41 | long | 16 | 27561.58 | 27564.00 | 2.42 better | 27559.75 | - | -15.29 | -16.47 |
| NMD03 | 12-04 15:05:09 | short | 8 | 26974.38 | NO ENGINE EVENT | - | - | - | - | -16.19 |
| N0083 | 12-03 00:00:01 | short | 8 | 27213.78 | 27214.50 | 0.72 worse | 27203.25 | 27207.75 | -30.37 | -30.25 |
| N0083 | 12-04 05:00:01 | short | 4 | 27093.75 | 27094.25 | 0.50 worse | 27086.50 | 27089.50 | -30.37 | -30.63 |
| N0083 | 12-08 00:00:02 | short | 16 | 26417.13 | 26417.75 | 0.62 worse | 26430.75 | 26422.75 | -30.37 | -31.30 |
(12-09 NMA06 long 20 lots 14:43:03: after the tape I hold.) Reading: (1) the engine reproduces the live LOSSES of N0083 (3 of 3: -30.37 vs -30.25 / -30.63 / -31.30) and NMD03 (2 of 2 stops), and the 12-07 first NMA06 short (engine -60.48, live -61.35; the earlier -54.0 was a different file: the engine's own gross is -60.48 points, gap 0.9 point, entry 2.19 worse in live). So for these three books live and engine are the SAME strategy on matched trades; the losing run is in the engine too. (2) The 12-03 NMA06 long is the one decisive fill gap: engine +40 (target), live -60.35 although live's best excursion was +39.00: a 2.75-point worse entry turned a target into a stop. (3) Three live trades have no engine event at all (NMA06 12-04 and 12-07 second short, NMD03 12-04): filter inputs differ (bar delta sign +75 vs -26), a fidelity gap in the engine's flow filter, in LIVE's favour for the loss (live took them and lost). (4) The first NMA06 short on 7 Dec: tape: last print before 14:43:00.000Z = 26561.25 at -21 ms, then the price fell 9.75 points to 26551.50 within 300 ms: the move is REAL (not a stale close); live filled 26550.81 at +247 ms, i.e. at the market. The engine would have waited 1 s and filled 26553.00. At 16:27:00Z the tape shows only 7 prints in +-700 ms and none at 26452: the live fill 26452.00 (8.5 below the last print 26460.5) is not on the print tape (depth, not trades): a market order walking a thin book.
Fill-time effect over the whole history (tape, same events, entry at the first print >= 300 ms instead of >= 1 s): NMA06 mean difference +0.03 points (first bar +0.16, median 0; 11% of first-bar entries are >2 points worse at 300 ms, 2% > 5 points): about -14k x4 on the first-bar trades of 516k; NMD03 -0.23 points (better), N0083 -0.08: the 1-second lag does NOT hide a big entry edge on average; what hurts is the rare large gap (this week three of them).

## Verdict for items (a)(b)(c)
The history edge of NMA06 sits in the 09:43 first-bar entry (32% of trades, 58% of the last 6 months). In the live week those entries lost 0 of 3-4 against 0.75-0.80 in history (p about 0.002), the engine agrees with live on the matched trades (same stops), the fill-time model (+300 ms vs +1 s) is NOT the cause on average, and the one trade where it decided (12-03: target missed by 1 point after a 2.75-point worse fill) shows how thin the target margin is. Not proven: the cause of the run. Open: 12-09 trade (tape beyond 12-08 05:13Z needed), limit-at-close fills (1855Z item 4) and EX-FIT's fill-model rows.

## Addendum 19:25Z item 3c: the clock-bar books rebuilt on price-event bars (chain level, 1 lot, 2023-09..2026-10, 202511 zeroed; same trigger, filters and bracket, row replaced by the range / cusum / point-and-figure row whose median seconds per bar in the book's session is closest to the original time bar; Asia books with the 15-minute entry delay; original = the same chain on the time row)
| book | row | trades new / orig | income new / orig (1 lot $) | 2023 | 2024 | 2025 | 2026 (new / orig $k) | L12M new / orig | L6M new / orig | win new / orig |
|---|---|---|---|---|---|---|---|---|---|---|
| LNG03 | cusum_28 | 1937 / 712 | -23326 / +31193 | -2.3 / -4.3 | -8.5 / +12.8 | -26.6 / +10.7 | +14.0 / +12.0 | +12821 / +14373 | +12273 / +7117 | 0.45 / 0.49 |
| LNG03 | rng_28 | 1793 / 712 | -25684 / +31193 | +0.8 / -4.3 | -7.6 / +12.8 | -27.6 / +10.7 | +8.8 / +12.0 | +7562 / +14373 | +8447 / +7117 | 0.45 / 0.49 |
| LNG03 | pnf_7 | 1656 / 712 | -48484 / +31193 | -6.0 / -4.3 | +0.5 / +12.8 | -44.2 / +10.7 | +1.2 / +12.0 | +2984 / +14373 | +2408 / +7117 | 0.43 / 0.49 |
| LNH07 | cusum_56 | 807 / 1015 | +7886 / +38389 | -3.4 / +6.2 | +4.2 / -11.3 | +8.4 / +14.8 | -1.3 / +28.6 | -3218 / +29531 | +7683 / +16615 | 0.52 / 0.52 |
| LNH07 | pnf_14 | 43 / 1015 | -280 / +38389 | -1.6 / +6.2 | -1.5 / -11.3 | -0.6 / +14.8 | +3.5 / +28.6 | +3489 / +29531 | -106 / +16615 | 0.53 / 0.52 |
| LNH07 | rng_56 | 816 / 1015 | -7852 / +38389 | -3.3 / +6.2 | -4.5 / -11.3 | +0.3 / +14.8 | -0.4 / +28.6 | -2340 / +29531 | +6402 / +16615 | 0.51 / 0.52 |
| MX02 | pnf_14 | 370 / 1109 | +27739 / +98830 | -1.0 / +12.2 | +6.5 / +15.2 | +4.6 / +36.9 | +17.5 / +34.5 | +18457 / +32132 | +8391 / +9774 | 0.61 / 0.62 |
| MX02 | rng_80 | 154 / 1109 | -3489 / +98830 | +0.0 / +12.2 | +7.3 / +15.2 | -11.9 / +36.9 | +1.1 / +34.5 | +780 / +32132 | -264 / +9774 | 0.58 / 0.62 |
| MX02 | cusum_80 | 423 / 1109 | -5074 / +98830 | -0.6 / +12.2 | -4.4 / +15.2 | +1.8 / +36.9 | -1.8 / +34.5 | -417 / +32132 | +1295 / +9774 | 0.57 / 0.62 |
| N0083 | cusum_80 | 380 / 738 | +5464 / +52646 | -1.4 / +1.5 | -0.2 / +19.3 | +4.3 / +15.3 | +2.8 / +16.6 | +2595 / +18226 | +3716 / +10053 | 0.61 / 0.67 |
| N0083 | rng_80 | 138 / 738 | -715 / +52646 | +0.0 / +1.5 | -1.8 / +19.3 | -1.7 / +15.3 | +2.8 / +16.6 | +3151 / +18226 | -678 / +10053 | 0.60 / 0.67 |
| N0083 | pnf_20 | 350 / 738 | -8252 / +52646 | +0.7 / +1.5 | +2.9 / +19.3 | -3.4 / +15.3 | -8.5 / +16.6 | -7890 / +18226 | -6902 / +10053 | 0.58 / 0.67 |
| NMA06 | pnf_56 | 59 / 572 | +14998 / +65591 | +0.0 / +3.6 | +6.4 / +13.8 | +3.4 / +19.5 | +5.2 / +28.6 | +6007 / +26945 | +2008 / +18818 | 0.73 / 0.62 |
| NMA06 | rng_112 | 0 / 572 | +0 / +65591 | +0.0 / +3.6 | +0.0 / +13.8 | +0.0 / +19.5 | +0.0 / +28.6 | +0 / +26945 | +0 / +18818 | nan / 0.62 |
| NMA06 | cusum_112 | 1006 / 572 | -18679 / +65591 | -10.9 / +3.6 | +15.5 / +13.8 | -12.2 / +19.5 | -11.1 / +28.6 | -12757 / +26945 | -11499 / +18818 | 0.57 / 0.62 |
| NPA02 | cusum_112 | 1144 / 1156 | -8581 / +36688 | -1.0 / +2.6 | -1.0 / -1.5 | -4.7 / +21.9 | -1.9 / +13.6 | +2055 / +20229 | +1700 / +10636 | 0.49 / 0.54 |
| NPA02 | rng_112 | 503 / 1156 | -10620 / +36688 | -2.6 / +2.6 | +0.3 / -1.5 | -8.5 / +21.9 | +0.2 / +13.6 | +35 / +20229 | +1117 / +10636 | 0.49 / 0.54 |
| NPA02 | pnf_28 | 883 / 1156 | -12050 / +36688 | +1.0 / +2.6 | +1.4 / -1.5 | -4.3 / +21.9 | -10.1 / +13.6 | -10329 / +20229 | -2109 / +10636 | 0.49 / 0.54 |
| V3C18 | pnf_10 | 536 / 812 | +24818 / +61808 | -1.1 / +1.0 | +10.9 / +14.2 | -4.7 / +17.5 | +19.7 / +29.1 | +26080 / +31643 | +14405 / +6263 | 0.24 / 0.32 |
| V3C18 | cusum_40 | 441 / 812 | +22705 / +61808 | +1.4 / +1.0 | -2.4 / +14.2 | +6.7 / +17.5 | +17.0 / +29.1 | +19346 / +31643 | +18114 / +6263 | 0.26 / 0.32 |
| V3C18 | rng_40 | 411 / 812 | +13491 / +61808 | +0.6 / +1.0 | -0.3 / +14.2 | -2.9 / +17.5 | +16.1 / +29.1 | +16205 / +31643 | +15321 / +6263 | 0.25 / 0.32 |
Reading: with the trigger and bracket left as fitted on the time rows, NO price-event row reproduces a clock book: trade counts are 0-170% of the original (NMA06 pnf_56 59 trades vs 572; rng_112 none; cusum_112 1,006), income per lot is 0-40% of the original at best (V3C18 pnf_10 +24.8k vs +61.8k, cusum_40 +22.7k; MX02 pnf_14 +27.7k vs +98.8k; NMA06 pnf_56 +15.0k vs +65.6k; N0083 cusum_80 +5.5k vs +52.6k; LNH07 cusum_56 +7.9k vs +38.4k) and LNG03 / NPA02 are negative on every row. The only book that holds up in the recent months is V3C18 (last 6 months +14.4k to +18.1k against +6.3k for the time-bar original; but last 12 months and the full history are lower and the win rate falls from 0.32 to 0.24-0.26). Per year the rebuilt books lose most in 2025-2026 against the originals' best years (e.g. MX02 pnf_14 2025 +4.6k vs +36.9k). A price-event row is a different book: the cell would need its own fit (trigger parameters on the new bars), not just a row swap. Event files for the exact engine are staged for EX-GATE (clock_ev, 21 files); I asked for the six positive rows first. Files: wrong/clock_vs_event_compare.csv.
