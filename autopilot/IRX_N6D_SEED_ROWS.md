# IRX_N6D_SEED_ROWS (W-PLAN-AS, relay order 1528Z, 29 Nov 2026; research only). Seed rows and rule confirmations for NY06-D (dol_350 + atrchan break_ema_native clk 5 k 2.0), answered from the code (th_bars/stats.py, build_month.py, common.py, th_grid/bandlib_wgrida.py, ind.py, replica/sim.py, th_combo/mf_multi.py)

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

## 1. The 20 `stats_day.dol` rows behind Monday 30 Nov's S (one per line: trading date,value; value = sum over all prints of the trading date of price_ticks x 5 x size, integer dollars; full digits)
```
20261028,358490414505
20261029,469145749905
20261030,585776715585
20261105,308198446495
20261106,460504486010
20261109,432868911695
20261110,377545835755
20261111,361615652590
20261112,401135688635
20261113,450818727210
20261116,483124166590
20261117,509713721325
20261118,493267632765
20261119,535838157255
20261120,700206791060
20261123,562634739385
20261124,465461091085
20261125,383270007255
20261126,63747688710
20261127,241407498600
```
Rows 20261028..20261113 are the D8 store's `stats_day.dol` (all instruments, run-merged prints: the sum does not depend on merging). Rows 20261116..20261127 are MY sums from the mbp-10 extract (front outright only: 0.3% below the store on 13 Nov: 4.4938e11 vs 4.5082e11; **20261125 is TRUNCATED in my source (NY AM ends 09:40 ET), the true value is higher; 20261126 is the Thanksgiving day, 20261127 the early close**). Median of the 20 = 455,661,606,610; **S = median / 169,605,053,025 = 2.686603957152355; THR for dol_350 = 350 x 300,000 x S = $282,093,415.5 per bar (dollar metric of a print = price_ticks x 5 x size).**
**GAP TO KNOW: the store has NO rows for the real trading dates 20261102, 20261103, 20261104 (and 20261031 / 1101 are weekend dates): the tape is missing there. A build that has its own prints for those three days would have 20 rows = 20261102..20261127 and a different median. Sensitivity (the three missing days replacing the three oldest rows 1028-1030): if they were as low as the store minimum (3.08e11) or about 4.0e11, median 4.1700e11, S = 2.4587, THR = $258.2M (-8.5%); if as high as the store maximum (5.86e11), median 4.6298e11, S = 2.7298, THR = $286.6M (+1.6%).** The builds should use their own days; a threshold 2-8% off moves bar edges, not the logic.

## 2. Confirmations (S and trading date)
- **Trading date of a print = the ET date of (print time + 6 hours)** (`common.sessionize`: `td = date(ET + 6h)`; so 18:00:00 ET starts the next date). CONFIRMED.
- **The Sunday 18:00 ET session belongs to Monday's date** (Sunday 18:00 + 6 h = Monday 00:00). CONFIRMED (Asia session code 0 of date 20261130 starts Sun 18:00 ET).
- **The day's sum covers every print of the trading date (all six session codes, 18:00 to 18:00 ET); it is stored when the date is complete** (offline `stats.py` groups by td; live: add up and store at the 18:00 ET roll). CONFIRMED in semantics; the code computes all dates after the fact.
- **S for a date uses the 20 rows BEFORE it** (`scales()`: row i of the table sorted by td, `w = x[max(0, i-20):i]`, rows with value > 0 only, `S = median(w) / r0_dol` if len(w) >= 5, else S = 1; r0_dol = median of the first 60 rows = 1.69605053025e11). Rows are table rows, not calendar days. CONFIRMED.
- **Weekend / holiday dates with no prints make no row** (the table is a group-by of existing prints). CONFIRMED. A thin holiday session WITH prints (26 Nov) is a row (and counts as one of the 20).
- The threshold of a date is one number for all its sessions (the bar's `td` row). The same S is used for the Sunday-evening Asia session of Monday's date, so it must be known at Sunday 18:00 ET (it needs rows through Friday 27 Nov only).

## 3. The trigger is numerically the same rule as NY09's keltner break (CONFIRMED, from `bandlib_wgrida.py` / `ind.py`; both `trig_bands_keltner break_native` and `trig_bands_atrchan break_ema_native` call the same `native_unit`, `ind.ema`, `events('break')`)
- **L = clip(round(clk x 60 / sref), 3, 600), sref = median of the `spb` of the FIRST 2,000 bars of the row (finite, > 0): sref 23.40 s, clk 5 -> L = 13, a constant.**
- **m = EMA(close, L)**, alpha = 2 / (L + 1), seeded with the first close (`ind.ema`). **unit = k x sqrt(L) x s, s = POPULATION standard deviation of the last L bar-to-bar close differences INCLUDING the current bar's difference** (`roll_sd_cumsum(d, L)`: sqrt(max(E[x^2] - mean^2, 0)) over the window d[t-L+1..t], computed by cumulative sums, so numerically equal to a direct window up to ~1e-9). **d[0] = 0 for the very first bar of the row only** (it is in the window of the first L bars only: irrelevant after bar L). The differences run across session changes (continuous row, no reset), and `part = 1` bars are in the series.
- **UP = m + unit, LO = m - unit**, both at the current bar. NaN until L bars exist.
- **Edge event, previous-bar test uses the PREVIOUS bar's own UP / LO:** outside_up[t] = close[t] > UP[t]; outside_dn[t] = close[t] < LO[t]; LONG event = outside_up[t] and not outside_up[t-1] (the previous bar compared with ITS own UP[t-1]); SHORT likewise; both on the same bar -> no signal. No signal on bars 0..1999 of the row. Same as NY09 (clk 20 / L = 20 on the med_dltor row).
- **`part = 1` bars (the unfinished last bar of each session segment) feed the EMA / std / edge state exactly like any bar, but a signal on a `part = 1` bar is dropped** (`part_ok = (part == 0)` in `gcore2.RowCtx`). A part = 1 bar that closes outside the band still sets the "previous bar was outside" state, so the next bar's break is not an edge.
- Only bars of the NY AM session code (3) are traded; the event's time is the closing print's second.

## 4. Entry and independence (from the replica engine, `replica/sim.py` + `th_combo/mf_multi.py`)
- **It is NOT "next second open + 1 tick".** The event time is the SECOND (floor) of the signal bar's closing print. The engine submits a MARKET order at that second boundary (`mment` at ts x 1e9) and fills it **LAT_FILL = 1.0 s later by walking the L2 book for the order size** (`s.walk(t, side, qty)`: lifts the asks / hits the bids for 2 lots at the book state at the fill time; LAT_BOOK = -1). So the fill is between 1.0 s and about 2.0 s after the actual closing print, at the book price (usually the best ask / bid, deeper if the book is thin). The "+1 tick vs the next-second open" figure in my earlier audits is a MEASUREMENT of that fill, not the rule.
- **Stop / target from the fill price:** stop 150 pt (resting), target 4 pt, bracket placed after the fill; exit at the 12:00 bell by market (`exit_ts`). 2 lots.
- **Books are independent in the engine:** every event stream has its own `Book` (own position, pending order, day cap); `try_entry` skips only on the book's OWN flags (in trade, exit pending, entry pending, day / week halt, blackout). **A NY09 position does NOT drop a D signal (and vice versa).** In these rows each book was run ALONE (day cap 72,000 / 21,600 per book, stack cut off, book lock off, no-trade-set rule off: 2 lots on every trade), so a joint run with a shared stack rule or margin limit is untested; the NY09 + D sums in my pages are sums of two alone runs.
- Within one book: one position at a time (a signal while its own position or entry order is open is skipped).

## 5. Bar close (CONFIRMED, `kernels.k_cum` + `build_month.finish`)
- **Bar close = the price of the LAST (closing) print of the bar, for every bar; high / low = max / min print price in the bar; open = first print.** The closing print stays in the bar. For a `part = 1` bar the close is the last print of the segment (its time is the last print's time). **No median transform on this row (the (h + l) / 2 close is only the NY09 `med_dltor` row).** Prices are integer ticks (0.25) in the store; the loader presents points (ticks / 4).
- Bar volume = sum of sizes of the merged prints (sum of records), delta = signed sum, n = number of merged prints; t0 = first print time, t1 = last print time = known time.
