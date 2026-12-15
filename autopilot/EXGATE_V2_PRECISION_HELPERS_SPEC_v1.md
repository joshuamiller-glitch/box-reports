# EXGATE_V2_PRECISION_HELPERS_<SESSION>_v1.parquet (order 0035Z)
Location: serverC /mnt/l2/l2vast/_exgate_v157/ (ASIA 15,754,191 rows; NYPM 9.58M; NYAM 10.15M; LONDON 5.51M). Keys (book, entry_ns, t_wall), plus `row`. Same row set and t_wall as V2_ODDS_LABELS_*_v2 (decision rows, ~2.1 s apart; carry forward to wall seconds as for the labels). Script /mnt/l2/l2vast/_fwd1207/prec.py.
Fill: last engine row at or before t_wall+1 s (same as the labels); R = risk0 points.
- rest_R_to_exit = (exit pnl - pnl at fill)/risk0 (rest of the bare trade from the fill).
- close_value_R = pnl at fill/risk0 - cost_close_R; cost_close_R = $38/(lots*20*risk0) (EXGATE_V2_ACT_COST_v1.csv, close). bare_result_R = whole bare trade result in R; open_R_fill.
- out_right = bare result < close_value_R (= rest_R_to_exit < -cost_close_R). ended_at_stop = exit_name == 'Stop' (per trade; original safety stop only).
- max_further_best_gain_R = max(0, highest pnl after the fill row up to and including the exit price - best so far at the fill)/risk0. pay_right = gain <= 0.1.
- halved_before_new_best: 1 if after the fill pnl falls to <= half of the fill-row open profit before any pnl above the best at the fill; 0 if a new best (or no halving) comes first; -1 undefined when open profit at fill <= 0 (PROTECT needs a profit). The exit price counts as a final row.
- seconds_to_exit = exit time - (entry + t_wall); roll_day, w_trade (0 on roll days).
Row-share base rates (not a precision): Asia out_right 0.51, pay_right 0.48, ended_at_stop 0.15; PROTECT undefined on 32% (Asia) to 50% (London) of rows.
Undefined: PROTECT on non-green rows; stop exit row is not in the dump so the exit price is a virtual last row. Assumes the act cost is $38 per act regardless of lots. Half-level and exit tables: HALF_SALE_LEVELS_PER_BOOK_EXGATE_v1.csv, V2_LABELS_BARE_*_TRADES.
