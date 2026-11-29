# IRX_N6D_BUILD_PACK (W-PLAN-AS, LEAD decision 1 + relay 1447Z item 1, 29 Nov 2026; research only). Second run-merged NY AM "with" breakout lead: D8 dollar bars dol_350 + atrchan break_ema_native {clk 5, k 2.0}, 4 / 150, 2 lots

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**EXACT SET AND FEE BASIS (confirmed): the exact-engine set of variant D is `TL3_DX_NY_IRX_N6G2_A` (events file `ev/IRX_N6G2.parquet`, 370 events -> 346 trades); IRJ's inference is correct. EVERY dollar figure in this pack is on the ENGINE FEE basis: `net_fee` = gross minus $2.36 per 2-lot trade. The tick tape charges $4.84 per lot = $9.68 per 2-lot trade, which is $7.32 per trade more: the 346-trade net of 43,888 becomes 41,356 on that basis (43,888 - 346 x 7.32); EARLIER 32,722 -> 30,804; FORWARD 11,167 -> 10,552; the DD figures move by the same per-trade amount (a few hundred dollars). All numbers are EXACT-ENGINE, IN-SAMPLE for the search, FORWARD = 2025-10..2026-10.**

**ANSWER FIRST. LABEL: LEAD, EXACT ENGINE ONLY (no tick-tape, no fill-sensitivity check), 12 bar x band variants tried on the full history. The pick check says the variant I reported yesterday (dol_500 clk 10 k 2.0, "C") would NOT have been the pick: using EARLIER months only (2023-04..2025-09), the best income / DD among the 12 variants with >= 100 trades and <= 1 full stop per 100 is dol_350, clk 5, k 2.0 ("D"), and it holds forward. This pack is for D; C is its neighbour (rank 2 on EARLIER, 99 trades, fails the 100-trade floor by one).**
- Exact engine, alone, 2 lots, run-merged D8 bars, 42 months, hold to the bell, weekly DD: **346 trades, net +43,888, weekly max DD -3,736, 0 full stops, worst trade -2,912 (a bell exit), win 98.0%, 38 of 42 months positive.**
- EARLIER 2023-04..2025-09: 262 trades, +32,722, DD -3,736, 0 stops (income / DD 8.8). **FORWARD 2025-10..2026-10: 84 trades, +11,167, DD -1,862, 0 stops, 11 of 12 trading months positive** (one -1,384 month).
- **Caveats:** (1) 12 variants (bar size 350 / 500 x clk 5 / 10 / 20 x k 1.5 / 2.0; k = 3.0 does not exist in the trigger grid) read on one history; the pick used EARLIER only and the forward read is then in sample for the SEARCH, not for the pick. (2) **0 full stops in 346 trades is not "no stop risk": a 150 pt stop on 2 lots is -6,000 and the 95% upper bound of the stop rate with 0 in 346 is 0.9 per 100 (3 / 346).** (3) It trades the SAME days as NY09 (150 of its 266 trading days are NY09 trade days; daily P&L correlation 0.09), so the two books can be long (or short) together: NY09 + D together have weekly DD -10,670 over 42 months (NY09 alone -9,057), forward -5,647 (NY09 alone -5,805). (4) Bars and prints are the D8 rule: the seed below is from the mbp-10 extract and is approximate (0.2% bar-count agreement, individual closes drift). (5) Fill sensitivity is untested: with a 4 pt target and 150 pt stop the NY09 and W4 experience says exact vs tick tape can differ.

## 1. The pick check (all 12 variants, exact engine; pick on EARLIER, read FORWARD)
Rule: rank by EARLIER net / weekly max DD among variants with >= 100 EARLIER trades and <= 1 full stop per 100 (the same gates as the IRV forward test).

| variant | EARLIER trades / net / DD / full stops | EARLIER net / DD | passes gates | FORWARD trades / net / DD / full stops |
|---|---|---|---|---|
| dol_350 clk 5 k 2.0 | 262 / 32722 / -3736 / 0 | 8.8 | yes | 84 / 11167 / -1862 / 0 |
| dol_500 clk 5 k 1.5 | 1919 / 92646 / -23611 / 15 | 3.9 | yes | 732 / -428 / -27093 / 12 |
| dol_350 clk 5 k 1.5 | 1406 / 50957 / -22743 / 11 | 2.2 | yes | 560 / 1383 / -29674 / 10 |
| dol_350 clk 20 k 1.5 | 333 / 14329 / -6908 / 3 | 2.1 | yes | 145 / 15828 / -5587 / 1 |
| dol_350 clk 10 k 1.5 (= IRC_NY06) | 679 / 34548 / -21848 / 6 | 1.6 | yes | 223 / 1639 / -11506 / 4 |
| dol_350 clk 10 k 2.0 | 62 / 6614 / -1729 / 0 | 3.8 | no (n<100 or stops>1 per 100) | 22 / 3468 / 0 / 0 |
| dol_500 clk 10 k 1.5 | 716 / 18050 / -21055 / 9 | 0.9 | no (n<100 or stops>1 per 100) | 277 / -2999 / -16685 / 5 |
| dol_500 clk 10 k 2.0 | 99 / 13086 / -1822 / 0 | 7.2 | no (n<100 or stops>1 per 100) | 32 / 5039 / 0 / 0 |
| dol_350 clk 20 k 2.0 | 11 / 1724 / 0 / 0 | no DD | no (n<100 or stops>1 per 100) | 7 / 1108 / 0 / 0 |
| dol_500 clk 5 k 2.0 | 485 / 20825 / -12678 / 5 | 1.6 | no (n<100 or stops>1 per 100) | 184 / -8304 / -10945 / 4 |
| dol_500 clk 20 k 1.5 | 341 / 10805 / -10659 / 5 | 1.0 | no (n<100 or stops>1 per 100) | 143 / 5678 / -7281 / 2 |
| dol_500 clk 20 k 2.0 | 19 / -4115 / -5992 / 0 | -0.7 | no (n<100 or stops>1 per 100) | 8 / 1251 / 0 / 0 |

**The ranking puts D first (8.8), then none of the others above 4.** C (dol_500 clk 10 k 2.0, 7.2) is excluded by the 100-trade floor (99). The record-level IR_NY06 / run-merged IRC_NY06 (dol_350 clk 10 k 1.5) ranks far down (1.6 and 10 EARLIER full stops).

## 2. Bars: exact rule (D8 dollar bar `dol_350`, `_d8spec/bars_c/dol_350`; code `th_bars/build_month.py` + `kernels.k_cum`, D8 print rule)
- **Prints:** NQ trade prints (action T), price in ticks of 0.25, size, aggressor side; **run-merge (D8 `_CANC`):** consecutive prints with the same price, the same side, the same session segment and the same instrument merge into one print (sizes add, the FIRST print's time is kept).
- **Sessions (reset segments, key = trading date x 10 + code; trading date = ET + 6 h, so 18:00 ET starts the next date):** 0 Asia 18:00-02:00, 1 London 02:00-08:30, 2 pre-market 08:30-09:30, 3 NY AM 09:30-12:00, 4 NY PM 12:00-16:00, 5 close 16:00-18:00 (17:00-18:00 halt; empty). **All six segments feed the ONE continuous series** (unlike the W4 row: pre-market and the 16:00-18:00 close bars ARE in this row).
- **Bar:** dollar metric of a print = price in ticks x 5 x size (= points x $20 x size). A bar closes at the first print for which the cumulative metric of the bar is >= THR; the closing print stays in the bar (no split); the next bar opens at the next print; the cumulative restarts at 0 at each session key change or instrument change. The unfinished bar at the end of a segment is emitted as the LAST bar of the segment with `part = 1` (it stays in the series for the indicators; no signal is accepted on a `part = 1` bar).
- **Threshold, fixed per trading date for all its sessions:** THR = 350 x 300,000 x S dollars, where S = (median of the previous 20 rows (rows before the date, values > 0) of `stats_day.dol`) / r0_dol; `stats_day.dol` = sum over all prints of the Globex trading date (px_ticks x 5 x size); r0_dol = 1.69605053025e11 (median of the first 60 rows, 2023-04-03..2023-06-23); fewer than 5 rows -> S = 1. The median is over ROWS (days with tape), not calendar days.
- **Monday 30 Nov (trading date 20261130 = Sun 18:00 ET .. Mon 18:00): previous 20 rows = 20261028..20261127, median 4.5566e11, S = 2.6866, THR dol_350 = $282.09M per bar (about 530 contracts at 26,600).** Sensitivity: the 25 Nov row is truncated in my source (NY AM cut at 09:40 ET) and the 26 Nov row is the thin Thanksgiving day (6.37e10); replacing 25 Nov by 5.2e11 changes S by +1.6%. `stats_day` values for 16-27 Nov come from my mbp-10 extract (front outright only, 0.3% below the store on 13 Nov: 4.4938e11 vs 4.5082e11). Rows 20261102..20261113 are the store's.
- Bars per day (27 Nov): Asia 131, London 138, pre 29, NY AM 514, NY PM 43 (closes 12:30:02 ET, early close).

## 3. Trigger: exact rule (`th_grid/trig_bands_atrchan`, variant `break_ema_native`, params clk 5, k 2.0; machinery `bandlib_wgrida`)
1. **Row:** all bars of all sessions in time order, part = 1 bars included for the indicators; nothing resets at a session change.
2. **L = clip(round(clk x 60 / sref), 3, 600), sref = median seconds-per-bar of the FIRST 2,000 bars of the row (2023): sref = 23.40 s -> L = 13 (a constant: do not recompute).**
3. **EMA m = EMA(close, L = 13)** (standard alpha 2 / (L + 1), seeded at the first bar); **unit u = k x sqrt(L) x s**, s = POPULATION standard deviation of the bar-to-bar close differences over the last L = 13 bars; **UP = m + u, LO = m - u** (levels in force at each bar, both include the current bar).
4. **Break event (edge):** LONG when close > UP and the previous bar's close was not > the previous UP; SHORT when close < LO and the previous was not below. Both true in one bar: no signal. No signals in the first 2,000 bars of the row.
5. **WITH the break** (long on the up-break). **Traded only if the bar is NY AM (code 3) and part = 0**; 1 position at a time; MARKET entry at the signal (exact engine: next second open +1 tick adverse), target 4 pt, stop 150 pt, hold to the 12:00 bell (UWTime exit), 2 lots.
(The event stream of this trigger on the store's dol_350 row, run through the same code, reproduces IRC_NY06's 983 events exactly: validation of the machinery.)

## 4. Vectors and seed state
- `IRX_N6D_BARS200.md` (200 bars ending at the signal bar of the last of the 10 trades), `IRX_N6D_TRADES10.md` (last 10 exact-engine trades through 2026-10), `IRX_N6D_SEEDBARS200.md` (last 200 bars of Fri 27 Nov with EMA / UP / LO).
- **Seed after the last bar of Fri 27 Nov (12:30:02 ET, NY PM part = 1, row position 1,497,884 of 1,497,885):** close 26,631.75, EMA13 26,631.765, unit 85.345, UP 26,717.11, LO 26,546.42, not above UP, not below LO, previous bar not outside. Last 20 close differences (oldest first): -0.75, 4.75, -12.5, 5.25, -12.0, 14.75, 6.75, 20.0, 11.75, -9.75, -5.75, 0.75, 6.75, -6.25, -3.5, -20.5, 7.25, 19.75, -14.0, 2.0. Last bar of each session on 27 Nov (all `part = 1`): Asia 01:59:59 close 26,769.00 EMA 26,802.98 UP 26,884.37 LO 26,721.59; London 08:29:59 close 26,689.25 EMA 26,700.94 UP 26,805.37 LO 26,596.50; pre 09:29:59 close 26,579.50 EMA 26,612.51 UP 26,702.83 LO 26,522.19; NY AM 11:59:59 close 26,606.00 EMA 26,635.26 UP 26,693.47 LO 26,577.05.
- NY AM signals since 16 Nov: only **19 Nov 11:51:53 and 11:52:02 ET, SHORT (closes 27,128.25 and 27,076.75)** (the second would be skipped by the one-position rule) and none on 27 Nov: compare with the build's log.
- **The seed is approximate** (the EMA has memory of about 13 bars, std window 13 bars: any build that starts 200+ bars earlier converges to the same values within the tick-level differences of its own prints).

## 5. Exact-engine rows (alone, 2 lots, run-merged D8 bars, 4 / 150, hold to the bell, engine fee, weekly DD)
| window | trades | net $ | weekly max DD $ | full stops | worst day $ | worst trade $ | win % | months positive / negative |
|---|---|---|---|---|---|---|---|---|
| EARLIER 2023-04..2025-09 | 262 | 32,722 | -3,736 | 0 | -2,912 | -2,912 | 97.7 | 27 / 3 |
| FORWARD 2025-10..2026-10 | 84 | 11,167 | -1,862 | 0 | -1,862 | -1,862 | 98.8 | 11 / 1 |
| ALL | 346 | 43,888 | -3,736 | 0 | -2,912 | -2,912 | 98.0 | 38 / 4 |
Exit mix: 339 Target, 7 UWTime (bell losers, -1.3k to -2.9k), 0 Stop. By year: 2023 76 trades +4.9k, 2024 101 +14.4k, 2025 103 +16.2k, 2026 (to October) 66 +8.3k. Sides 178 long / 168 short.
### Monthly series (exact, $)
| month | trades | net |
|---|---|---|
| 2023-04 | 13 | +1539 |
| 2023-05 | 8 | +1261 |
| 2023-06 | 6 | +941 |
| 2023-07 | 11 | -356 |
| 2023-08 | 9 | -1646 |
| 2023-09 | 9 | +1414 |
| 2023-10 | 5 | +788 |
| 2023-11 | 11 | +1734 |
| 2023-12 | 4 | -804 |
| 2024-01 | 8 | +1256 |
| 2024-02 | 11 | +1084 |
| 2024-03 | 4 | +626 |
| 2024-04 | 9 | +1429 |
| 2024-05 | 10 | +721 |
| 2024-06 | 12 | +1887 |
| 2024-07 | 8 | +1266 |
| 2024-08 | 5 | +783 |
| 2024-09 | 6 | +946 |
| 2024-10 | 15 | +2370 |
| 2024-11 | 6 | +951 |
| 2024-12 | 7 | +1113 |
| 2025-01 | 11 | +1744 |
| 2025-02 | 8 | +1261 |
| 2025-03 | 6 | +936 |
| 2025-04 | 8 | +1256 |
| 2025-05 | 8 | +1271 |
| 2025-06 | 9 | +1424 |
| 2025-07 | 14 | +2207 |
| 2025-08 | 14 | +2217 |
| 2025-09 | 7 | +1103 |
| 2025-10 | 7 | +1093 |
| 2025-12 | 11 | +1734 |
| 2026-01 | 12 | +1882 |
| 2026-02 | 5 | +793 |
| 2026-03 | 2 | +315 |
| 2026-04 | 4 | -1384 |
| 2026-05 | 5 | +788 |
| 2026-06 | 11 | +1704 |
| 2026-07 | 5 | +783 |
| 2026-08 | 7 | +1078 |
| 2026-09 | 11 | +1744 |
| 2026-10 | 4 | +636 |

## 6. Overlap with NY09 and W4 (exact rows, daily P&L, entry date, 2023-04..2026-10)
- Correlation of daily P&L: D vs NY09 0.09, D vs W4 -0.008, D vs C 0.14. D trades 266 days; 150 of them are NY09 trade days, 46 are W4 trade days.
- Full stops: D has none; NY09's 6 and W4's 11 are unaffected.
- **NY09 + D (2 lots each):** ALL 990 trades, net 82,834, weekly max DD -10,670 (NY09 alone -9,057), 6 full stops (all NY09's); EARLIER net 59,670 DD -10,670; **FORWARD net 23,164, DD -5,647, 2 stops, 10 / 12 months positive**. NY09 + D + W4: net 102,765, DD -11,327, 17 stops.
- The pair's DD is worse than NY09's alone (the books are active on the same days: 150 shared days); the gain is +43.9k of net for +1.6k of weekly DD (-9,057 -> -10,670).

## 7. Verdict
1. A LEAD, ahead of W4 and C: it passes the earlier-pick / forward-read split with the most trades (346), 0 full stops and the best income / DD of the 12 variants; it is NOT a proven edge (12 variants on one history, exact engine only, 0 observed full stops with an upper bound of 0.9 per 100).
2. If the relay builds it in shadow: the bar row is the D8 dollar row (all six segments, thresholds from `stats_day`), not the NY09 row, and not the W4 row; it needs the Monday THR and S above, L = 13, and the seed.
3. The next validation, if wanted: a tick-tape / second-engine score and a fill-sensitivity check on its 346 entries (the one thing that could break it, as it did W4 and NY09's stop count).

## 8. PLATEAU of the neighbours (relay 1447Z): 4 bar sizes x 3 clk x 3 k = 36 cells, EXACT ENGINE, same basis (2 lots, 4 / 150, hold to the bell, engine fee, weekly DD)
All 36 bars were rebuilt by me on run-merged prints with the same D8 dollar rule and scale (`ir_rm_build_dol.py`); my dol_350 / dol_500 rows agree with the store's `_CANC` bars on 99.6% of bars, and **D on my rebuild (dol_350 clk 5 k 2.0): 346 trades, +43,893, DD -3,736, 0 stops, vs the store version +43,888: a check that the bar edges do not matter at this level**. k = 2.5 is outside the trigger's stored grid; it was run with the same formula. Entry per cell: trades / net $ / weekly max DD $ / full stops.
| dollar bar (x 300,000 x S) | clk | k | EARLIER | FORWARD | ALL | positive in both windows |
|---|---|---|---|---|---|---|
| dol_250 | 5 | 1.5 | 1654 / +74387 / -15725 / 15 | 630 / +58263 / -5104 / 5 | 2284 / +132650 / -15725 / 20 | yes |
| dol_250 | 5 | 2.0 | 263 / +10169 / -16217 / 2 | 103 / +2582 / -5815 / 1 | 366 / +12751 / -16217 / 3 | yes |
| dol_250 | 5 | 2.5 | 45 / +2149 / -4802 / 0 | 10 / -704 / -2122 / 0 | 55 / +1445 / -4802 / 0 | NO |
| dol_250 | 10 | 1.5 | 684 / +54766 / -9855 / 4 | 271 / +25855 / -4809 / 2 | 955 / +80621 / -9855 / 6 | yes |
| dol_250 | 10 | 2.0 | 63 / +8836 / -742 / 0 | 13 / +2049 / 0 / 0 | 76 / +10886 / -742 / 0 | yes |
| dol_250 | 10 | 2.5 | 4 / +631 / 0 / 0 | 0 / +0 / 0 / 0 | 4 / +631 / 0 / 0 | NO |
| dol_250 | 20 | 1.5 | 371 / +26224 / -10304 / 1 | 144 / -2680 / -8834 / 3 | 515 / +23545 / -10304 / 4 | NO |
| dol_250 | 20 | 2.0 | 16 / +2507 / 0 / 0 | 7 / +1103 / 0 / 0 | 23 / +3611 / 0 / 0 | yes |
| dol_250 | 20 | 2.5 | 0 / +0 / 0 / 0 | 1 / +163 / 0 / 0 | 1 / +163 / 0 / 0 | NO |
| dol_350 | 5 | 1.5 | 1406 / +52387 / -22743 / 11 | 560 / +1383 / -29674 / 10 | 1966 / +53770 / -29674 / 21 | yes |
| dol_350 | 5 | 2.0 | 262 / +32722 / -3736 / 0 | 84 / +11172 / -1862 / 0 | 346 / +43893 / -3736 / 0 | yes |
| dol_350 | 5 | 2.5 | 47 / +3594 / -2229 / 0 | 14 / +2212 / 0 / 0 | 61 / +5806 / -2229 / 0 | yes |
| dol_350 | 10 | 1.5 | 679 / +34558 / -21848 / 6 | 223 / +1634 / -11501 / 4 | 902 / +36191 / -21848 / 10 | yes |
| dol_350 | 10 | 2.0 | 62 / +6614 / -1729 / 0 | 22 / +3468 / 0 / 0 | 84 / +10082 / -1729 / 0 | yes |
| dol_350 | 10 | 2.5 | 7 / +1103 / 0 / 0 | 1 / +153 / 0 / 0 | 8 / +1256 / 0 / 0 | yes |
| dol_350 | 20 | 1.5 | 333 / +14334 / -6908 / 3 | 145 / +15843 / -5587 / 1 | 478 / +30177 / -6908 / 4 | yes |
| dol_350 | 20 | 2.0 | 11 / +1724 / 0 / 0 | 7 / +1108 / 0 / 0 | 18 / +2833 / 0 / 0 | yes |
| dol_350 | 20 | 2.5 | 0 / +0 / 0 / 0 | 1 / +158 / 0 / 0 | 1 / +158 / 0 / 0 | NO |
| dol_500 | 5 | 1.5 | 1921 / +94096 / -21843 / 15 | 732 / -348 / -27098 / 12 | 2653 / +93749 / -27098 / 27 | NO |
| dol_500 | 5 | 2.0 | 485 / +21855 / -12408 / 5 | 184 / -8209 / -10850 / 4 | 669 / +13646 / -12408 / 9 | NO |
| dol_500 | 5 | 2.5 | 147 / +4908 / -12772 / 2 | 47 / -5641 / -11464 / 2 | 194 / -733 / -12896 / 4 | NO |
| dol_500 | 10 | 1.5 | 717 / +18163 / -21045 / 9 | 277 / -2989 / -16680 / 5 | 994 / +15174 / -22522 / 14 | NO |
| dol_500 | 10 | 2.0 | 99 / +13086 / -1822 / 0 | 32 / +5044 / 0 / 0 | 131 / +18131 / -1822 / 0 | yes |
| dol_500 | 10 | 2.5 | 8 / +1261 / 0 / 0 | 2 / +315 / 0 / 0 | 10 / +1576 / 0 / 0 | yes |
| dol_500 | 20 | 1.5 | 341 / +10825 / -10659 / 5 | 143 / +5678 / -7281 / 2 | 484 / +16503 / -10659 / 7 | yes |
| dol_500 | 20 | 2.0 | 19 / -4120 / -5997 / 0 | 8 / +1251 / 0 / 0 | 27 / -2869 / -5997 / 0 | NO |
| dol_500 | 20 | 2.5 | 1 / +158 / 0 / 0 | 1 / +158 / 0 / 0 | 2 / +315 / 0 / 0 | yes |
| dol_700 | 5 | 1.5 | 1962 / +84230 / -15269 / 13 | 773 / -7624 / -26488 / 14 | 2735 / +76605 / -26488 / 27 | NO |
| dol_700 | 5 | 2.0 | 648 / +8831 / -21069 / 6 | 229 / +5330 / -14182 / 3 | 877 / +14160 / -21069 / 9 | yes |
| dol_700 | 5 | 2.5 | 249 / +4267 / -10832 / 1 | 85 / +4174 / -3842 / 0 | 334 / +8442 / -10832 / 1 | yes |
| dol_700 | 10 | 1.5 | 717 / +56528 / -12236 / 2 | 293 / +12489 / -16208 / 4 | 1010 / +69016 / -16208 / 6 | yes |
| dol_700 | 10 | 2.0 | 118 / +3042 / -11079 / 2 | 33 / +2287 / -1704 / 0 | 151 / +5329 / -11079 / 2 | yes |
| dol_700 | 10 | 2.5 | 24 / +3663 / 0 / 0 | 8 / +306 / -787 / 0 | 32 / +3969 / -787 / 0 | yes |
| dol_700 | 20 | 1.5 | 320 / +15860 / -7631 / 3 | 127 / +4680 / -6607 / 1 | 447 / +20540 / -7631 / 4 | yes |
| dol_700 | 20 | 2.0 | 20 / +3143 / 0 / 0 | 13 / +2039 / 0 / 0 | 33 / +5182 / 0 / 0 | yes |
| dol_700 | 20 | 2.5 | 1 / +158 / 0 / 0 | 1 / +153 / 0 / 0 | 2 / +310 / 0 / 0 | yes |

**Counts:** positive in BOTH windows (net > 0 EARLIER and FORWARD): **25 of 36 cells; 14 of the 20 cells that have at least 100 trades.** The 11 failures: 5 cells with <= 55 trades (dol_250 clk 5 k 2.5, clk 10 k 2.5, clk 20 k 2.5, dol_350 clk 20 k 2.5, dol_500 clk 20 k 2.0 with 27: too few trades to count), and 6 cells with more trades that LOSE FORWARD while winning EARLIER: dol_500 clk 5 (k 1.5 -0.3k, k 2.0 -8.2k, k 2.5 -5.6k), dol_500 clk 10 k 1.5 (-3.0k), dol_250 clk 20 k 1.5 (-2.7k), dol_700 clk 5 k 1.5 (-7.6k): the dollar-bar sizes 500 and 700 at clk 5 and the k 1.5 cells are the weak region.
**Axis neighbours of D (one step in one direction): dol_250 clk 5 k 2.0 (366 trades, +12.8k, DD -16.2k, 3 stops) positive in both; dol_500 clk 5 k 2.0 (669 trades, +13.6k, FORWARD -8.2k) NOT; clk 10 k 2.0 (84 trades, +10.1k, 0 stops) positive; k 1.5 (1,966 trades, +53.8k but DD -29.7k and 21 stops) positive; k 2.5 (61 trades, +5.8k, 0 stops) positive: 4 of 5 positive in both windows.**
**Plain reading: an INCOME plateau, not a RISK plateau.** The wide-band breakout family (k 2.0-2.5 on dollar bars with clk 5-10) is positive in both windows in most cells, so the book is not one lucky cell. But D's risk is the best corner: at similar trade counts the neighbours have weekly DD -10.8k to -16.2k and 1-3 full stops (dol_250 clk 5 k 2.0: -16.2k, 3 stops; dol_700 clk 5 k 2.5: 334 trades, -10.8k, 1 stop; dol_700 clk 5 k 2.0: 877 trades, -21.1k, 9 stops) and the other 0-stop cells (dol_500 clk 10 k 2.0, k 2.5 cells) have 10-131 trades. So "0 full stops and -3.7k DD" is a favourable draw inside a family whose typical weekly DD is -10k to -20k: expect the next full stop (-6k at 2 lots) to arrive, and size the book from the family, not from D's DD.

## 9. Same-day stops with NY09 and what the live feed must supply
- **Same-day stops:** D has no full stops; NY09's 6 stop days (2023-08-04, 2024-07-11, 2024-08-05, 2024-11-21, 2025-10-01, 2026-02-03): D did not trade on 4 of them and traded one winner (+158 and +163) on the other 2 (2024-07-11 on the opposite side, 2024-11-21 on the same side). No same-day stop pair in 42 months; correlation 0.09; both books are active together on 150 of D's 266 trade days.
- **Does D need anything the live feed does not have?** The trades feed with side (as NY09) is enough: no L2, no quote messages. **The one extra input is the scale S: the dollar bar threshold is 350 x 300,000 x S dollars with S = (median of the previous 20 trading days of daily dollar volume) / 1.69605053025e11, where the daily dollar volume = sum over every print of the Globex trading date (18:00 ET to 18:00 ET) of price in points x $20 x size.** Live it is computed from the same trade prints (running sum per trading day, stored at the day close, median of the last 20 stored values, `1.69605053025e11` is a constant). It needs 20 stored days of history at start: the 20 values for Monday 30 Nov are the store's `stats_day.dol` rows 20261028..20261113 (from the D8 store) and my extract's sums for 20261116..20261127 (4.8312e11, 5.0971e11, 4.9327e11, 5.3584e11, 7.0021e11, 5.6263e11, 4.6546e11, 3.8327e11 (25 Nov, source truncated at 09:40 ET: the true value is higher), 6.375e10 (26 Nov, Thanksgiving), 2.4141e11 (27 Nov, early close)), median 4.5566e11, S = 2.6866. Front outright only is 0.3% below the store (which sums every instrument), a 0.3% threshold difference: it moves a few bar closes, not the logic (my own 0.3% shortfall already gave 99.6% bar agreement on the extract test).
- Timing: S for a trading date is fixed for all its sessions, including the Sunday-evening Asia session (trading date 20261130).
