# EX_NYPM BAR SIZES AND LINE ANSWERS (order 0325Z; tape bar store on the research box; research only)

Method: scale s_rng(td) from the bar-store stats table (th_bars/build_month.py scales()): 20261106 2.7663, 20261109 2.9295, 20261110 3.0483 (abs_rng 529.75 / 561.00 / 583.75). Sizes below = the builder rule applied to these values AND measured on the stored bars (they agree to the tick). Ticks are 0.25 pt. NOTE: KO_PACK_76 / EX-LON2's corrected table gives s_rng 2.9295 / 3.0483 / 3.2657 for the same three dates, i.e. one stats row later than the store; the live port must be told which table is in force (the store's bricks are the ones the relay's own rows reproduce).

## 1. NME03 (row rng_56 = true-range bars, bar closes when a print would make high - low > size)
| date | s_rng | size = max(1, round(56 x s_rng)) ticks | points | measured modal bar range (store) | bars all sessions | NY AM bars |
|---|---|---|---|---|---|---|
| 20261106 | 2.7663 | 155 | 38.75 | 38.75 pt (332 of 655 bars) | 655 | see pack |
| 20261109 | 2.9295 | 164 | 41.00 | 41.00 pt (207 of 357) | 357 | |
| 20261110 | 3.0483 | 171 | 42.75 | 42.75 pt (175 of 282) | 282 | 109 (session) |

CONFIRMED: the NME03 bar size on 20261110 is 171 ticks (42.75 pt), 282 bars all sessions (the relay's count).

VWAP-family line that fired (trig_levels_vwap, break n=3 k=0.5, u = 5 pt; lines tested in this order: VWAP0 (18:00 session VWAP), RVWAP0 (09:30 RTH VWAP), LVWAP0 (London 02:00 VWAP), YVWAP (prior-day VWAP), AVPDH, AVPDL (prior-day-extreme anchored VWAPs), WVWAP (weekly VWAP), MVWAP (monthly VWAP); value known at the start of the minute of the previous bar's t_close). For the five signal bars on 20261110 the ONLY line with a break event is the WEEKLY VWAP (WVWAP):
| signal bar close ET | module side | bar close | line fired | line value | other lines at that bar (VWAP0 / RVWAP0 / LVWAP0 / YVWAP / AVPDH / AVPDL / MVWAP) |
|---|---|---|---|---|---|
| 09:32:38 | -1 | 27677.75 | WVWAP | 27701.03 | 27882.43 / nan / 27823.07 / 27873.28 / 27929.98 / 27883.85 / 27324.89 |
| 09:35:20 | +1 | 27742.00 | WVWAP | 27700.89 | 27874.86 / nan / 27815.07 / 27873.28 / 27923.35 / 27881.86 / 27325.98 |
| 10:59:03 | +1 | 27740.25 | WVWAP | 27732.99 | 27882.96 / 27875.31 / 27861.08 / 27873.28 / 27909.65 / 27883.76 / 27369.18 |
| 11:35:31 | +1 | 27770.50 | WVWAP | 27735.28 | 27872.96 / 27860.04 / 27852.16 / 27873.28 / 27898.73 / 27879.26 / 27376.83 |
| 11:47:34 | -1 | 27663.75 | WVWAP | 27735.39 | 27868.98 / 27854.19 / 27848.27 / 27873.28 / 27894.66 / 27877.37 / 27378.78 |
(RVWAP0 is nan before 09:30:00-based first minute at the first two bars. The weekly line is the VWAP anchored at the week start (Sunday 18:00 ET) from the 1-minute line store; it needs ticks from 8 Nov 18:00 ET, so a tick file starting 9 Nov cannot build it. The monthly line is MVWAP (27,3xx), the prior-day line YVWAP 27,873.28.)

## 2. NMC10 (row renko_40 = classic Renko; trend brick B ticks, reversal needs 2B and the new brick opens one brick back)
| date | s_rng | brick B = max(2, round(40 x s_rng)) ticks | points | measured | bricks all sessions |
|---|---|---|---|---|---|
| 20261106 | 2.7663 | 111 | 27.75 | 27.75 pt (323 bricks) | 323 |
| 20261109 | 2.9295 | 117 | 29.25 | 29.25 pt | 185 |
| 20261110 | 3.0483 | 122 | 30.50 | 30.50 pt | 135 |
CONFIRMED: brick 122 ticks on 20261110. On 20261110 the NY AM pack lists 2 eligible signals (12 base signals all sessions, 49 NY AM bricks): 10:00:04 (module +1, trade side -1, B_hma_turn state +1: BLOCK) and 10:15:25 (module -1, trade side +1, state -1: BLOCK). Both BLOCK, but they are on OPPOSITE sides (-1 then +1), not the same side; no trade taken.

## 3. NYC27 (row mrenko_20): builder verbatim and first 30 NY AM bricks of 20261110 are in KO_PACK_NYC27.md (section MEDIAN-RENKO BAR BUILDER). Brick B = max(2, round(20 x s_rng)) = 55 / 59 / 61 ticks (13.75 / 14.75 / 15.25 pt) on 20261106 / 20261109 / 20261110; 1768 / 930 / 733 bricks all sessions; every brick body = B.

## 4. One line each (bar size in ticks on 20261106 / 20261109 / 20261110)
- BOTH14_cusum_28 (row cusum_28, CUSUM bars: a bar ends when the cumulative up-sum or down-sum of print price changes exceeds h = max(2, 28 x s_rng) ticks, float, not rounded): h = 77.5 / 82.0 / 85.3 ticks (19.4 / 20.5 / 21.3 pt); stored bars have modal h-l 19.5 / 20.75 / 21.5 pt; bars all sessions 2482 / 1338 / 1066.
- NMB02 (row tm30): time bars of 30 seconds (no tick size); 2760 bars on a full 23-hour day (20261106, 20261109, 20261110: 2760 each).
- LND07 (row tm10): 10-second time bars (no tick size). LNF09 (row time_m_2): 2-minute time bars (no tick size). (Their packs are EX-LON's.)
