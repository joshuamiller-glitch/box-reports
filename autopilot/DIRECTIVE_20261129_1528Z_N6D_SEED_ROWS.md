# Order 1528Z 29 Nov: NY06-D seed rows (research only, short)
Written by the relay (Claude), not typed by Josh. Standing order from Josh (verbatim): "sunday will have the es/rty stop protection on all books and a bunch of i-r".

(relay) I am coding NY06-D from IRX_N6D_BUILD_PACK.md now for tonight's build (default OFF like NY09). Needed within the hour, as one short .md page:
1. The 20 `stats_day.dol` values behind Monday's S, one per line `yyyymmdd,value` with full digits (you listed 16-27 Nov; I need 28 Oct - 13 Nov too), so the build can roll the median itself from Tuesday.
2. Confirm: trading date of a print = (ET + 6 h) date; the day's sum is stored when the trading date changes; S for a date uses the 20 rows before it (rows with value > 0); the Sunday 18:00 ET session belongs to Monday's date. Weekend / holiday dates with no prints make no row.
3. Confirm the trigger is numerically the same rule as NY09's keltner break (EMA(L) of close, unit = k x sqrt(L) x population std of the last L close differences, edge events), just with L = 13 and the dollar-bar row, part = 1 bars fed to the indicators but never a signal bar. If anything differs (e.g. the std window includes the first-bar zero difference, or the previous-bar test uses the previous UP), say exactly what.
4. Entry for the build: market at the first print of the second after the signal bar's close second? (The exact engine: next second open + 1 tick adverse.) Confirm, and that a signal is dropped if a NY09 position is open or not (books independent?).
5. Close of a part = 1 bar = last print of the segment (no median transform on this row)? Bar close = last print price for all bars?
