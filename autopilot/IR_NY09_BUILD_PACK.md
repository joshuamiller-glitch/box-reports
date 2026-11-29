# IR_NY09_BUILD_PACK (W-PLAN-AS, order 0158Z items 1, 2, 4; research only): everything the relay needs to code IR_NY09 (run-merged IRR_NY09: med_dltor_B200 + keltner break_native {clk 20, k 2.0}, target 4 / stop 150, stop-market +1 pt entry, hold to the bell)

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

## 1. R (range ticks) and D (delta contracts) per day: a rule the build computes from its own NQ prints
**Rule (SPEC `th_bars/b2_lib.py` `pick`, `thresholds`; `b2_kern.k_comp`; checked on run-merged prints; B = 200 target bars per session).**
- **Bar:** a bar closes at the FIRST print at which (bar high - low >= R ticks) OR (|cumulative signed size of the bar| >= D contracts); the closing print stays in the bar; the last unfinished bar of the session is dropped (no signal); a session is one trading date's NY AM segment 09:30:00-12:00:00 ET; prints = the run-merged prints (consecutive same price and same side merged, first timestamp kept, never across a session or contract change); signed size = size x side (buy +1, sell -1, unclassified 0).
- **Grids (every value):** R in ticks (1 tick = 0.25 pt): `RG` = 1, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 34, 41, 51, 62, 77, 94, 116, 142, 175, 215, 265, 325, 400 (26 values); D in contracts: `DG` = 5, 6, 8, 11, 14, 18, 23, 30, 38, 49, 64, 82, 106, 137, 176, 227, 293, 378, 487, 628, 810, 1045, 1348, 1738, 2242, 2892, 3729, 4810, 6203, 8000 (30 values).
- **Pairing:** R and D are chosen by TWO SEPARATE searches (not a joint grid point) and then used together in the OR rule above. The bar count of a grid value g is what the bar rule would produce with ONLY that threshold on: nR(g) = number of bars of the session made with (range >= g ticks) alone; nD(g) = number of bars with (|cum delta| >= g) alone, both on that day's NY AM prints.
- **Days used:** for day d, the median over the previous 20 trading dates on which the NY AM session exists (the rows of the activity table, sessions with fewer than 50 prints are skipped), `shift(1)` so day d itself is never used, at least 10 prior sessions required (rolling window 20, min_periods 10).
- **Pick:** R* = the grid value g minimising |ln(max(median nR(g), 0.5) / 200)|, D* likewise over DG with nD; ties: `argmin` returns the FIRST (smallest) grid value. The composite bar then closes at the first of the two, so the realised bars per session are somewhat more than 200.
- **First-days fallback:** fewer than 10 prior sessions: no threshold exists and the library makes no bars (no signal) for that day; the BUILD should use R = 62, D = 106 until 10 sessions of its own history exist (my choice, tested below as the "fixed" variant).
- **Size:** the build recomputes after the NY AM close each day: 26 + 30 counts on that day's prints; cost is small.

**The build rule on merged prints reproduces the library table:** over 73 NY AM days (1 Aug - 11 Nov 2026) R* equals the library value on 100% of days and D* on 96% (the library counts are on contract-level records; the build rule is computed on merged prints). R* moves between 51 and 94 ticks in this window (62 on 1-2 Oct, 77 from late Oct), D* = 106 on every day.

### R / D series, NY AM, every day 1 Aug - 11 Nov 2026
| trading date | R* ticks (build rule, merged prints) | D* contracts | median bars at R* | median bars at D* | R library (records) | D library |
|---|---|---|---|---|---|---|
| 20260803 | 94 | 106 | 243.0 | 187.0 | 94 | 106 |
| 20260804 | 94 | 106 | 243.0 | 187.0 | 94 | 106 |
| 20260805 | 94 | 106 | 237.0 | 183.0 | 94 | 106 |
| 20260806 | 94 | 106 | 237.0 | 186.0 | 94 | 106 |
| 20260807 | 94 | 106 | 237.0 | 189.5 | 94 | 106 |
| 20260810 | 94 | 106 | 237.0 | 189.5 | 94 | 106 |
| 20260811 | 94 | 106 | 237.0 | 189.5 | 94 | 106 |
| 20260812 | 94 | 106 | 221.5 | 189.5 | 94 | 106 |
| 20260813 | 94 | 106 | 221.5 | 185.5 | 94 | 106 |
| 20260814 | 94 | 106 | 210.0 | 189.5 | 94 | 106 |
| 20260817 | 94 | 106 | 196.0 | 189.5 | 94 | 106 |
| 20260818 | 94 | 106 | 196.0 | 189.5 | 94 | 106 |
| 20260819 | 94 | 106 | 196.0 | 190.5 | 94 | 106 |
| 20260820 | 94 | 106 | 196.0 | 194.5 | 94 | 106 |
| 20260821 | 94 | 106 | 188.5 | 190.5 | 94 | 106 |
| 20260824 | 94 | 106 | 182.5 | 188.5 | 94 | 106 |
| 20260825 | 77 | 106 | 231.5 | 188.5 | 77 | 106 |
| 20260826 | 77 | 106 | 190.5 | 185.0 | 77 | 106 |
| 20260827 | 77 | 106 | 178.0 | 185.0 | 77 | 106 |
| 20260828 | 77 | 106 | 178.0 | 181.5 | 77 | 106 |
| 20260831 | 77 | 106 | 178.0 | 181.5 | 77 | 106 |
| 20260901 | 77 | 106 | 170.0 | 181.5 | 77 | 106 |
| 20260902 | 77 | 106 | 170.0 | 183.5 | 77 | 106 |
| 20260903 | 77 | 106 | 166.0 | 181.0 | 77 | 106 |
| 20260904 | 77 | 106 | 163.5 | 181.0 | 77 | 106 |
| 20260907 | 62 | 106 | 249.5 | 183.5 | 62 | 106 |
| 20260908 | 62 | 106 | 247.0 | 183.5 | 62 | 106 |
| 20260909 | 62 | 106 | 247.0 | 183.5 | 62 | 106 |
| 20260910 | 62 | 106 | 240.0 | 186.0 | 62 | 106 |
| 20260911 | 62 | 106 | 247.0 | 186.0 | 62 | 106 |
| 20260914 | 62 | 106 | 247.0 | 183.5 | 62 | 106 |
| 20260915 | 62 | 106 | 247.0 | 183.5 | 62 | 106 |
| 20260916 | 62 | 106 | 240.0 | 181.0 | 62 | 106 |
| 20260917 | 62 | 106 | 233.5 | 181.0 | 62 | 106 |
| 20260918 | 62 | 106 | 216.0 | 181.0 | 62 | 106 |
| 20260921 | 62 | 106 | 198.0 | 178.5 | 62 | 106 |
| 20260922 | 62 | 106 | 193.0 | 178.5 | 62 | 106 |
| 20260923 | 62 | 106 | 188.0 | 178.5 | 62 | 106 |
| 20260924 | 62 | 106 | 188.0 | 181.0 | 62 | 106 |
| 20260925 | 62 | 106 | 188.0 | 183.5 | 62 | 106 |
| 20260928 | 62 | 106 | 188.0 | 183.5 | 62 | 106 |
| 20260929 | 62 | 106 | 188.0 | 186.0 | 62 | 106 |
| 20260930 | 62 | 106 | 189.5 | 188.0 | 62 | 106 |
| 20261001 | 62 | 106 | 193.5 | 190.5 | 62 | 106 |
| 20261002 | 62 | 106 | 193.5 | 192.0 | 62 | 106 |
| 20261005 | 62 | 106 | 203.5 | 194.5 | 62 | 106 |
| 20261006 | 62 | 106 | 203.5 | 194.5 | 62 | 106 |
| 20261007 | 62 | 106 | 203.5 | 197.0 | 62 | 106 |
| 20261008 | 62 | 106 | 193.5 | 210.0 | 62 | 106 |
| 20261009 | 62 | 106 | 172.0 | 223.0 | 62 | 106 |
| 20261012 | 62 | 106 | 172.0 | 229.0 | 62 | 106 |
| 20261013 | 51 | 106 | 240.0 | 229.0 | 51 | 106 |
| 20261014 | 62 | 106 | 177.0 | 234.5 | 62 | 106 |
| 20261015 | 62 | 106 | 184.0 | 237.0 | 62 | 106 |
| 20261016 | 62 | 106 | 192.5 | 237.0 | 62 | 106 |
| 20261019 | 62 | 106 | 202.5 | 242.0 | 62 | 137 |
| 20261020 | 62 | 106 | 231.0 | 237.0 | 62 | 106 |
| 20261021 | 77 | 106 | 173.0 | 242.0 | 77 | 137 |
| 20261022 | 77 | 106 | 184.0 | 237.0 | 77 | 106 |
| 20261023 | 77 | 106 | 193.0 | 237.0 | 77 | 137 |
| 20261026 | 77 | 106 | 195.5 | 234.5 | 77 | 106 |
| 20261027 | 77 | 106 | 204.5 | 234.0 | 77 | 106 |
| 20261028 | 77 | 106 | 204.5 | 228.5 | 77 | 106 |
| 20261029 | 77 | 106 | 204.5 | 223.0 | 77 | 106 |
| 20261030 | 77 | 106 | 204.5 | 221.0 | 77 | 106 |
| 20261102 | 77 | 106 | 212.5 | 221.0 | 77 | 106 |
| 20261103 | 77 | 106 | 212.5 | 221.0 | 77 | 106 |
| 20261104 | 77 | 106 | 219.5 | 221.0 | 77 | 106 |
| 20261105 | 77 | 106 | 229.5 | 222.0 | 77 | 106 |
| 20261106 | 77 | 106 | 234.5 | 224.0 | 77 | 106 |
| 20261109 | 77 | 106 | 238.5 | 216.5 | 77 | 106 |
| 20261110 | 77 | 106 | 242.0 | 224.0 | 77 | 106 |
| 20261111 | 94 | 106 | 168.0 | 224.0 | 94 | 106 |

## 1c. SIMPLER threshold variants, exact engine (alone, bare bracket 4/150, 2 lots, 42 months, hold to the bell, run-merged prints)
Fixed = R 62 ticks / D 106 contracts for every day; median pair = the all-history median of the daily picks (R 51 ticks, D 106; computed over 945 library NY AM days 2023-03..2026-11); 2-week refresh = the rule re-computed every 14 calendar days and held; per-day = the library rule every day (the IRR_NY09 rows).

| variant | trades | net | max_DD_weekly | net_per_DD | full_stops_per_100 | win | fold_A | fold_B | L6M |
|---|---|---|---|---|---|---|---|---|---|
| per-day rule (reference) | 644 | 38945 | -9057 | 4.3 | 0.93 | 96 | 20000 | 18945 | 9610 |
| fixed R 62 / D 106 | 634 | -3941 | -29729 | -0.1 | 1.58 | 95 | 6045 | -9987 | -5726 |
| all-history median pair R 51 / D 106 | 707 | 51341 | -10801 | 4.8 | 0.85 | 97 | 30124 | 21217 | 9460 |
| 2-week refresh | 596 | 33128 | -8757 | 3.8 | 1.01 | 96 | 17682 | 15447 | 9610 |

**Tick tape (IR2, 150 ms, 1 lot, both exits, same gates; autopilot/IR2_FASTBARS.md section IRV):** per-day thresholds (reference) PASS: 35.4k / 35.6k, DD 3.0k, income / DD 11.8 / 11.8 (60 min / bell), folds +17.0k / +18.4k, luck p 0.05, survives 1,000 ms. FIXED 62 / 106 FAILS both exits (income -1.1k / +3.4k, DD 9.2k / 8.2k, ratio -0.1 / 0.4, walk-forward 2/4, luck p 0.29 / 0.19). MEDIAN PAIR 51 / 106 FAILS both exits (income -4.8k / -1.0k, DD 16.5k / 15.6k, fold B and L6M negative). 2-WEEK REFRESH PASSES both exits: income 23.5k / 23.3k, DD 3.7k, income / DD 6.4 / 6.3 (stop-market +1 pt), fold A +10.1k / +9.9k, fold B +13.4k, L6M +4.9k, walk-forward 10/11, luck p 0.05, survives 1,000 ms: about 55% of the per-day income / DD (11.8) but both folds and the luck test kept; it is the simplest threshold scheme that still passes.
**READING (honest):** the two engines DISAGREE on the median pair: the exact engine says R 51 / D 106 makes MORE (net 51.3k, net / DD 4.8) while the tick tape says it fails, and both agree that FIXED 62 / 106 fails (exact -3.9k, folds +6.0k / -10.0k). A book whose sign flips between R 62 and R 51 (and between engines) is fragile to its bar edges: the result depends on exactly which bars exist, so the threshold rule must be the per-day rule with its trailing 20-day calibration, coded exactly as in section 1; do NOT ship fixed R / D. The 2-week refresh keeps 85% of the exact net (33.1k, net / DD 3.8, folds 17.7k / 15.4k, L6M 9.6k, full stops 1.0 per 100) and the exact fold B is still positive; tick tape: PASSES (6.4 / 6.3, see above). Recommendation for the relay: code the per-day rule (cheap: 56 counts per day); if that is too heavy for Sunday, the 2-WEEK REFRESH is the simplest scheme that passes both engines (exact net 85%, tick tape 55% of the income / DD, remember the NY09 DD denominator is one full-stop trade); do NOT ship fixed R / D or the median pair.

## 2. HALF-LOT CUT (`part`): exact definition, vectors, corrected scoring
**Definition (SPEC `th_ls/ir_mgr.py` `part` key, evaluated by `th_dynexit/dx_algo.py` hook; exact engine):**
- **Decision clock:** once per exchange second, at the FIRST print of each new second AFTER the fill second (`sec <= t_fill // 1e9` is skipped: it cannot fire in the second of the entry fill); the decision uses that print's price (the last print seen at the decision, not every print).
- **Trigger:** open P&L in points in the trade direction measured from the AVERAGE ENTRY PRICE of the fill (`entry`), `openR = side x (px - entry) / risk0 <= -f_R` with risk0 = the book's stop distance (150 pt) and f_R = cut points / 150: INCLUSIVE (<=). -5.0 pt = f_R 0.03333.
- **Action:** once per trade, only with at least 2 lots in the position: MARKET sell of max(1, int(0.5 x position)) lots = 1 of 2; the remaining lot KEEPS the original 150 pt stop and the 4 pt target (distances unchanged, they do not shrink); the cut leg fills like any engine market exit (first print after the decision + latency, on the book side).
- **Not a resting stop:** it is a sampled market exit; a resting -5 pt stop would trigger on any touch.
- Vectors (cut then target of the rest, cut then stop-out of the rest, no cut): `INVR_PART_VECTORS.md`.
**Corrected scoring: the half-lot cut LOWERS income on every run-merged book on the exact engine at 2 lots; it lowers max DD more than it lowers income only on IRR_NY09 and IRC_NY06 (weekly net / max DD).** This is an independent check of IRM's retraction (its tick-tape bug had credited the full-lot target after the cut; corrected IRM numbers, income / max DD bell: NY09 11.7 -> 9.9, NY05 4.0 -> 1.7, NY06 3.9 -> 1.1, AS02 4.6 -> 2.1 at -5 pt, no peak at -5 pt). The earlier gain figures (NY09 10.9 -> 24-25) were wrong and are withdrawn. In the exact engine the cut fires in 205 of 644 IRR_NY09 trades at -5 pt (32%; the average fill is already 1-3 pt worse than the next print) and in 180 of those 205 the remaining lot still reaches its 4 pt target, so the cut turns a +157 $ winner into a -72 $ trade.

### IRR_NY09 (exact engine, alone, 2 lots, 42 months, hold to the bell)
| cut | trades | net | max_DD_weekly | net_per_DD | full_stops_per_100 | win | fold_A | fold_B | L6M |
|---|---|---|---|---|---|---|---|---|---|
| no cut | 644 | 38945 | -9057 | 4.3 | 0.93 | 96 | 20000 | 18945 | 9610 |
| -3 pt | 644 | 28705 | -5157 | 5.57 | 0.93 | 75 | 17595 | 11110 | 5300 |
| -4 pt | 644 | 28505 | -5332 | 5.35 | 0.93 | 67 | 17660 | 10845 | 4965 |
| -5 pt | 644 | 28265 | -5407 | 5.23 | 0.93 | 69 | 16945 | 11320 | 4965 |
| -6 pt | 644 | 26725 | -5522 | 4.84 | 0.93 | 70 | 16815 | 9910 | 4605 |
| -8 pt | 644 | 28980 | -5007 | 5.79 | 0.93 | 76 | 18240 | 10740 | 5080 |
| -0.1 R (-15 pt) | 644 | 32895 | -4607 | 7.14 | 0.93 | 85 | 20220 | 12675 | 5750 |
| -0.2 R (-30 pt) | 644 | 38310 | -5832 | 6.57 | 0.93 | 92 | 19835 | 18475 | 6995 |
| -0.33 R (-49.5 pt) | 644 | 35390 | -7417 | 4.77 | 0.93 | 94 | 17780 | 17610 | 7130 |
Best cut by net / max DD: **-0.1 R (-15 pt)** (7.14 vs 4.30 with no cut); best by net income: **no cut**.

### IRC_NY05 (exact engine, alone, 2 lots, 42 months, hold to the bell)
| cut | trades | net | max_DD_weekly | net_per_DD | full_stops_per_100 | win | fold_A | fold_B | L6M |
|---|---|---|---|---|---|---|---|---|---|
| no cut | 949 | 65565 | -13062 | 5.02 | 0.42 | 90 | 26033 | 39533 | 27240 |
| -3 pt | 950 | 30233 | -6417 | 4.71 | 0.42 | 85 | 12483 | 17750 | 12588 |
| -4 pt | 950 | 28203 | -7106 | 3.97 | 0.42 | 79 | 12353 | 15850 | 11738 |
| -5 pt | 950 | 27668 | -7761 | 3.56 | 0.42 | 70 | 10838 | 16830 | 11798 |
| -6 pt | 950 | 27898 | -7841 | 3.56 | 0.42 | 55 | 11383 | 16515 | 12393 |
| -8 pt | 950 | 28618 | -8827 | 3.24 | 0.42 | 60 | 12478 | 16140 | 11378 |
| -0.1 R (-15 pt) | 950 | 32408 | -9657 | 3.36 | 0.42 | 73 | 16743 | 15665 | 10063 |
| -0.2 R (-30 pt) | 950 | 43473 | -8397 | 5.18 | 0.42 | 83 | 20898 | 22575 | 11033 |
| -0.33 R (-49.5 pt) | 950 | 43893 | -12872 | 3.41 | 0.42 | 87 | 18618 | 25275 | 12663 |
Best cut by net / max DD: **-0.2 R (-30 pt)** (5.18 vs 5.02 with no cut); best by net income: **no cut**.

### IRC_NY06 (exact engine, alone, 2 lots, 42 months, hold to the bell)
| cut | trades | net | max_DD_weekly | net_per_DD | full_stops_per_100 | win | fold_A | fold_B | L6M |
|---|---|---|---|---|---|---|---|---|---|
| no cut | 902 | 36186 | -21848 | 1.66 | 1.11 | 96 | 16168 | 20018 | 2725 |
| -3 pt | 903 | 31029 | -10603 | 2.93 | 1.11 | 77 | 15548 | 15481 | 3165 |
| -4 pt | 903 | 29699 | -10868 | 2.73 | 1.11 | 67 | 14583 | 15116 | 3280 |
| -5 pt | 903 | 28789 | -11633 | 2.47 | 1.11 | 68 | 14428 | 14361 | 3215 |
| -6 pt | 902 | 30286 | -11853 | 2.56 | 1.11 | 71 | 15788 | 14498 | 3060 |
| -8 pt | 902 | 30086 | -11903 | 2.53 | 1.11 | 75 | 15268 | 14818 | 3290 |
| -0.1 R (-15 pt) | 902 | 34506 | -10363 | 3.33 | 1.11 | 85 | 18068 | 16438 | 3365 |
| -0.2 R (-30 pt) | 902 | 34341 | -11133 | 3.08 | 1.11 | 91 | 18683 | 15658 | 3275 |
| -0.33 R (-49.5 pt) | 902 | 30701 | -12718 | 2.41 | 1.11 | 93 | 17293 | 13408 | 605 |
Best cut by net / max DD: **-0.1 R (-15 pt)** (3.33 vs 1.66 with no cut); best by net income: **no cut**.

### IRC_AS02 (exact engine, alone, 2 lots, 42 months, hold to the bell)
| cut | trades | net | max_DD_weekly | net_per_DD | full_stops_per_100 | win | fold_A | fold_B | L6M |
|---|---|---|---|---|---|---|---|---|---|
| no cut | 357 | 18077 | -7380 | 2.45 | 0.56 | 92 | 9813 | 8264 | 11337 |
| -3 pt | 357 | 2102 | -6055 | 0.35 | 0.56 | 68 | 3628 | -1526 | 2597 |
| -4 pt | 357 | 442 | -6889 | 0.06 | 0.56 | 46 | 3088 | -2646 | 2392 |
| -5 pt | 357 | -603 | -7006 | -0.09 | 0.56 | 48 | 2518 | -3121 | 2167 |
| -6 pt | 357 | -1093 | -7013 | -0.16 | 0.56 | 52 | 2353 | -3446 | 1162 |
| -8 pt | 357 | 302 | -6888 | 0.04 | 0.56 | 60 | 2523 | -2221 | 1777 |
| -0.1 R (-15 pt) | 357 | 3862 | -7208 | 0.54 | 0.56 | 76 | 5323 | -1461 | 2602 |
| -0.2 R (-30 pt) | 357 | 11517 | -8569 | 1.34 | 0.56 | 88 | 6753 | 4764 | 7577 |
| -0.33 R (-49.5 pt) | 357 | 10467 | -9170 | 1.14 | 0.56 | 90 | 9283 | 1184 | 6047 |
Best cut by net / max DD: **no cut** (2.45 vs 2.45 with no cut); best by net income: **no cut**.

**READING (honest):** (1) Income falls with every cut level on every book (IRR_NY09 38.9k -> 26.7-32.9k at -3..-8 pt and -0.1 R, -5 pt = 28.3k, -27%; fold B and L6M fall more than fold A: L6M 9.6k -> 5.0k). (2) The max DD falls more than income only for IRR_NY09 (-9.1k -> -5.4k at -5 pt; best -0.1 R: net 32.9k, DD -4.6k, net / DD 7.1 against 4.3) and IRC_NY06 (-21.8k -> -10.4k at -0.1 R, net / DD 3.3 against 1.7); on IRC_NY05 net / DD is flat (best -0.2 R 5.2 against 5.0); on IRC_AS02 every cut level is worse than no cut (-5 pt turns the book negative: -0.6k against +18.1k). (3) Therefore "every IR book carries the half rule" is NOT supported by the corrected exact numbers: no cut is the best level on IRC_AS02 and the best income level on all four books; a cut level of about -0.1 R (-15 pt) is the only one that improves net / max DD on two books (NY09, NY06) at a cost of 15-20% of income on NY09 and 5% on NY06; the -3..-8 pt levels cost 20-30% of income. The decision per book is for Josh with these numbers; the exact engine result is also consistent with IRM's corrected tick-tape numbers (cut lowers income / DD there).

## 4. In-sample stack keys named on NY09 (trend0.5, cut15m_75pt, stop120): exact definitions + vectors (from IRM_KEY_DEFINITIONS.md / IRM_VECTORS.md). STATUS: in-sample leads only; no protection stack passes the fold-A-pick / fold-B check (IRM ADDENDUM C); NOT part of the delivery.

### trend0.5 (entry side, new; relay 1911Z "still to add")
- Definition: at the signal, trade direction d = +1 / -1; M = (signal-time print - first print of the session segment) x d, in points, where the session segment is the engine's session (Asia 18:00-02:00 ET, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00; the segment open = its first print); F = median over the previous 20 sessions of the SAME session code of (high - low of the segment), needs >= 5 sessions else the gate is off. BLOCK (signal dropped, not delayed) when M <= -0.5 x F: no entry against a day that has already moved 0.5 typical sessions the other way.
- NY09: 27 of 605 entries removed (32 signals meet the line); it cost $397 and cut max DD 1,557 -> 905 in-sample (see the affected-trades table); it was not picked on fold A (the fold-A pick used recov10pt_b2), so treat as LEAD.


### trend0.5 on IR_NY09 (entry side): blocked signals

| signal time (UTC) | side | session open to signal, trade direction (pt) | F: median session range of last 20 same-code sessions (pt) | block line -0.5 x F (pt) | decision |
|---|---|---|---|---|---|
| 2023-06-09 14:41:12 | short | -60.25 | 119.12 | -59.56 | BLOCK |
| 2023-10-02 15:37:54 | short | -115.50 | 133.75 | -66.88 | BLOCK |
| 2023-11-07 16:47:54 | short | -83.50 | 138.50 | -69.25 | BLOCK |
| 2023-12-05 16:20:59 | short | -74.00 | 112.88 | -56.44 | BLOCK |
| 2024-01-02 15:00:49 | long | -79.75 | 118.00 | -59.00 | BLOCK |
| 2024-01-11 15:20:20 | long | -94.00 | 108.38 | -54.19 | BLOCK |
| 2024-04-03 15:56:05 | short | -158.50 | 142.12 | -71.06 | BLOCK |
| 2024-07-01 14:18:34 | long | -80.25 | 139.12 | -69.56 | BLOCK |
| 2024-09-06 15:00:45 | long | -320.50 | 228.50 | -114.25 | BLOCK |
| 2024-10-04 14:17:29 | long | -106.50 | 201.75 | -100.88 | BLOCK |
| 2024-11-01 14:43:45 | short | -113.25 | 171.25 | -85.62 | BLOCK |
| 2024-11-18 16:52:58 | short | -100.00 | 168.88 | -84.44 | BLOCK |

32 signals meet the block line in 42 months (27 of them would have been entries of the bare book; the rest fell inside an open trade); gain/cost: IRM_affected.md.



### cutat (relay key cutat, exists as CUT [15, 0.5])
- One check at the first decision second after 15 min in the trade: open P&L <= -75 pt (-0.5 R) -> market exit (ExAlgoAll_cutat). Key form in the build: cutat [15, 0.5]. IRM variants: cut5m_20pt = [5 min, -20 pt], cut5m_10pt = [5 min, -10 pt], cut15m_30pt, cut30m_30pt.


### stop120 (tighter resting stop)
Definition: the book's resting stop at 120 pt instead of 150 pt (event `stop_pts` = 120; target 4 pt, nothing else changes); a resting order, no per-second state, so no vector is needed beyond the trade rows (IRM: the only stop change that held both folds on the record-level tick tape: stop 120 -> income / DD 12.8 against 10.9 bare 60-min; a 90 pt stop LOWERS income / DD). In-sample, record-level book, 1 lot: treat as a lead; no exact-engine row has been run for 120 on the run-merged book.

### Vector: cut15m_75pt on IR_NY09

Trade: fill 2024-02-29 16:40:17 UTC, side short, entry 17900.50, bare net $-1,685 -> managed net $-1,535

| s since fill | NQ px | open pt | best pt | worst pt | key state | note |
|---|---|---|---|---|---|---|
| 0 | 17900.50 | 0 | 0 | 0 | -75.00 (checked once after 15:00) |  |
| 1 | 17902.00 | -1.5 | 0.5 | -3.5 | -75.00 (checked once after 15:00) |  |
| 2 | 17906.25 | -5.75 | 0.5 | -5.75 | -75.00 (checked once after 15:00) |  |
| 61 | 17903.00 | -2.5 | 2.25 | -10 | -75.00 (checked once after 15:00) |  |
| 121 | 17923.50 | -23 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 181 | 17924.75 | -24.25 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 240 | 17924.75 | -24.25 | 2.25 | -30.25 | -75.00 (checked once after 15:00) |  |
| 301 | 17931.25 | -30.75 | 2.25 | -37.5 | -75.00 (checked once after 15:00) |  |
| 361 | 17928.75 | -28.25 | 2.25 | -37.5 | -75.00 (checked once after 15:00) |  |
| 420 | 17938.25 | -37.75 | 2.25 | -40.5 | -75.00 (checked once after 15:00) |  |
| 480 | 17949.25 | -48.75 | 2.25 | -51.5 | -75.00 (checked once after 15:00) |  |
| 540 | 17953.00 | -52.5 | 2.25 | -55.5 | -75.00 (checked once after 15:00) |  |
| 600 | 17960.50 | -60 | 2.25 | -65.75 | -75.00 (checked once after 15:00) |  |
| 660 | 17961.50 | -61 | 2.25 | -65.75 | -75.00 (checked once after 15:00) |  |
| 721 | 17962.50 | -62 | 2.25 | -68.75 | -75.00 (checked once after 15:00) |  |
| 781 | 17969.00 | -68.5 | 2.25 | -69.5 | -75.00 (checked once after 15:00) |  |
| 840 | 17971.00 | -70.5 | 2.25 | -73.75 | -75.00 (checked once after 15:00) |  |
| 890 | 17974.75 | -74.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 891 | 17974.00 | -73.5 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 892 | 17972.75 | -72.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 893 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 894 | 17974.50 | -74 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 895 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 896 | 17974.25 | -73.75 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 897 | 17975.00 | -74.5 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 898 | 17973.75 | -73.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 899 | 17974.75 | -74.25 | 2.25 | -75.5 | -75.00 (checked once after 15:00) |  |
| 900 | 17977.75 | -77.25 | 2.25 | -77.25 | -75.00 (checked once after 15:00) |  |
| 901 | 17976.75 | -76.25 | 2.25 | -77.25 | -75.00 (checked once after 15:00) | EXIT: cut15m_75pt (ty 7, reason 16) net $-1,535 |



### Vector: trend0.5 on IR_NY09 (entry side): blocked signals

| signal time (UTC) | side | session open to signal, trade direction (pt) | F: median session range of last 20 same-code sessions (pt) | block line -0.5 x F (pt) | decision |
|---|---|---|---|---|---|
| 2023-06-09 14:41:12 | short | -60.25 | 119.12 | -59.56 | BLOCK |
| 2023-10-02 15:37:54 | short | -115.50 | 133.75 | -66.88 | BLOCK |
| 2023-11-07 16:47:54 | short | -83.50 | 138.50 | -69.25 | BLOCK |
| 2023-12-05 16:20:59 | short | -74.00 | 112.88 | -56.44 | BLOCK |
| 2024-01-02 15:00:49 | long | -79.75 | 118.00 | -59.00 | BLOCK |
| 2024-01-11 15:20:20 | long | -94.00 | 108.38 | -54.19 | BLOCK |
| 2024-04-03 15:56:05 | short | -158.50 | 142.12 | -71.06 | BLOCK |
| 2024-07-01 14:18:34 | long | -80.25 | 139.12 | -69.56 | BLOCK |
| 2024-09-06 15:00:45 | long | -320.50 | 228.50 | -114.25 | BLOCK |
| 2024-10-04 14:17:29 | long | -106.50 | 201.75 | -100.88 | BLOCK |
| 2024-11-01 14:43:45 | short | -113.25 | 171.25 | -85.62 | BLOCK |
| 2024-11-18 16:52:58 | short | -100.00 | 168.88 | -84.44 | BLOCK |

32 signals meet the block line in 42 months (27 of them would have been entries of the bare book; the rest fell inside an open trade); gain/cost: IRM_affected.md.


