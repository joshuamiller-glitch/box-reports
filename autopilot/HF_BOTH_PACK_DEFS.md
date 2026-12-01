# HF_BOTH_PACK_DEFS - definitions needed to write build packs for the BOTH cells (EX-HF; tape estimator conventions; no host addresses)
## Cells (set -> row -> base -> variant -> bracket)
* BOTH25 = TL3_HF_BOTH25_wrenko_10: row wrenko_10, base LAD_levels_vwap_bands_break_native_55298_both_WITH, filters ema100 + B_supertrend, bracket e_t120_s60_T0_cd5.
* BOTH12 = TL3_HF_BOTH12_tick_300: row tick_300, base LAD_bands_vwap_break_native_35136_both_WITH, filters ema500 + vr800_1.5 + B_psar, bracket c_t12_s60_cd1.
* BOTH4 = TL3_HF_BOTH4_dchg_10: row dchg_10, base LAD_levels_stack_reject_96666_both_INV (side flipped), filters ema500 + vr800_1 + B_supertrend, bracket c_t12_s60_cd1.
(full map: autopilot/HF_BOTH30_SETS.csv; events /mnt/l2/l2vast/_major_f/ev/HF_BOTH<k>_<row>.parquet = ts (s, known_ts + 1), side, stop_pts, tgt_pts, lots, exit_ts, lim; exact sets TL3_HF_BOTH<k>_<row>; per-trade tape lists on server C /mnt/l2/l2vast/_hf/both30_trades/<row>/.)
## Bar rows (W-BAR; builder code/th_bars/{kernels,build_month}.py, spec autopilot/BAR_REGISTRY.csv + code/th_bars/spec.py; stored /mnt/l2/l2vast/_bars/<row>/<YYYYMM>.parquet, schema sess_id, bidx, o,h,l,c (ticks), vol, n, dlt, t0, t1, known_ts, iid, part, spb)
* wrenko_10: Renko with wicks (BetterRenko style): classic Renko bricks whose high/low include the raw print extremes since the previous brick; size 10 x s_rng (scaling by the daily high-low range, thresholds fixed at session open from the trailing 20 prior trading dates' median - registry rule: no look-ahead).
* tick_300: tick-count bar: closes after N trade prints (MBO T records), closing print belongs to the closing bar; N = 300 x s_ntr (daily trade-print count scale, trailing).
* dchg_10: directional-change bars (Guillaume et al.): an event when price reverses by theta ticks from the running extreme; bar = leg between events; theta = 10 x s_rng.
* A bar is usable at its known_ts (print that completes it); part = 1 (unfinished last bar of the session) is never a signal bar; sess_id = trading day x 10 + session code (0 Asia 18:00-02:00 ET).
## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); params + 'variant' = key below; edge events, evaluated on bar i with bars <= i)
* base_55298: trig_levels_vwap_bands | variant break_native | {"n": 2, "k": 0.25} | mode both.
* base_35136: trig_bands_vwap | break_native | {"clk": 6, "k": 1.0} | both.
* base_96666: trig_levels_stack | reject | {"k": 2, "cw": 0.5} | both; the cell is the INVERSE (every signal side flipped).
(the same keys are in /mnt/l2/l2vast/_hf/lad_map.csv, tag = LAD_<module>_<variant>_<crc32(param)%100000>_<mode>.) Registry/ladder gate that found them: code/th_grid/gscore.py + gtop.py.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* emaN: close_i > EMA(close, span=N, adjust=False) (short: <). ema100 / ema500.
* vrS_x: ATR14_i / ATR_S_i <= x, ATR = Wilder (ewm alpha=1/n) of true range of the row's bars; vr800_1.5 = (14 vs 800, <= 1.5), vr800_1 = (<= 1.0). Same for long and short.
* B_supertrend / B_psar: second-trigger state agrees: code/th_grid/trig_trend_supertrend.state_fn (DEFAULTS variant plain, len 10, width 3.0) / trig_trend_psar.state_fn (DEFAULTS) on the same bars: state_i == +1 for long, -1 for short.
* vwap / delta / lookback / L2 are not used by these three.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).
