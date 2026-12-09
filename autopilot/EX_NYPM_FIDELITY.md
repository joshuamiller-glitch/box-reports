# EX_NYPM_FIDELITY (EX-NYPM, 9 Dec 2026, order 02:10Z 9 Dec): do the NY PM live books have an MX16-style gap between the stored events and the live rules?

Status: PARTIAL. What the corrected chain can reproduce is done; the live rules that are not in any file I can read are listed as questions at the end. Code: code/hf/ko_eval.py (tape chain), code/th_brkt/brkt_build.py (ladder-cell builder), code/ex_fibpm/ev0.py, scratchpad rebuild scripts; rebuilt file for the exact row: /mnt/l2/l2vast/_nypm_reb/HF_NPA04_REB.parquet.

## 1. Events: stored vs rebuilt by the same chain (share of stored events reproduced, by (ts, side))
| book | chain | stored | rebuilt | stored events reproduced | rebuilt not in stored | months < 97% | verdict on events |
|---|---|---|---|---|---|---|---|
| NPA04 x2 | tape chain on the tm180 epoch row (ko_eval, trig_confluence_user u3a k2 w1, dlt + B_hma_turn, d_x25_T35_cd1, session 4), full history to 2026-11-13 | 1,253 (HF_NPA04) | 1,255 | 1,248 (99.6%) | 7 | 3 of 44 (Aug 2026 24 of 25 = 96%; the other two months differ by one event) | SAFE on events; exit_ts equal on 1,239 of the 1,248 matched |
| NP-BOND (L8e0bf58c, anch_PDN_B25, trig_xmarket_rates with_ZN {w 1, thr 1.0}, S8U, both) | th_brkt builder (the stored file's own builder) | 1,861 (ev_fs L8e0bf58c.BRS8U) | 1,861 | 1,861 (100%) | 0 | 0 | SAFE on events from the stored feeds and bars |
| NP-DOW (L4bdd521a, tm1800, trig_xmarket_ym follow {w 5, thr 1.0}, F80_40, both) | th_brkt builder | 1,554 (ev_fs L4bdd521a.BRF80_40) | 1,554 | 1,554 (100%) | 0 | 0 | SAFE on events from the stored feeds and bars |
| NY-FIB (L43f0cbfb, pnf_14, trig_levels_fibr_on false_break M3 k0.5, S8U, 6 lots) | ex_fibpm builder (code/ex_fibpm/ev0.py) | 25,009 (ev_fs) | 25,009 (25,014 raw signals before the one-at-a-time cut) | 25,009 of 25,009 by (ts, side, exit_ts); stop_pts and tgt_pts differ on 6 events | 0 | n/a | SAFE on the stored bars; the CORRECTED-scale file (EX-FIT FIB_lots2_corr.parquet, 24,681 events) reproduces only 21,322 of the 25,009 stored events (85.3%) and has 3,316 events not in the stored file: RESTATED by the scale correction (EX-FIT already runs the exact row v102c / R437) |
| NPA02 x4, NPA10 x2 | EX-FIT | | | 100% / 99% | | | SAFE (EX-FIT) |
Caveat that matters: BOND, DOW and NY-FIB stored files are products of the same builders and the same stored bars and feeds, so 100% only says the builder is deterministic. It does NOT test the live rules the order lists (see questions): those are not in the stored events.

## 2. Income / DD / worst week stored vs rebuilt
- NPA04: the 5 missing + 7 extra events are 0.4% / 0.6% of the stream; the exact row on the rebuilt file is handed to EX-GATE (HF_NPA04_REB.parquet, same layout ts side stop_pts tgt_pts lots exit_ts lim, 1 lot, stop 25 / target 25, exit +35 min or session end). Verdict SAFE on events; the within-3% check of income / DD / worst week waits for the exact rows.
- NP-BOND / NP-DOW: rebuilt = stored to the event, so stored = rebuilt by construction on the stored feeds: identical.
- NY-FIB: the stored (old scale) and the corrected-scale series differ: the corrected file is the one in v102c / R437 and later (EX-FIT: v102c +4,308k / DD 27.8k vs the old +4,357k / 24.4k).

## 3. Live checks from 7 Dec (NY-FIB two trades, NPA04 one)
Not done: the trade store (/_bars/trades) ends 2026-11-13 and the extended store ends 2026-12-02 17:30Z on this box: no ticks for 7 Dec. Needed: the 7 Dec tick file (or the relay's 1-minute pulls) to rebuild the 7 Dec bars and test the three live fills.

## 4. QUESTIONS FOR THE RELAY (the live rules I cannot infer; exact)
1. NP-BOND no-entry window: the exact clock times (ET) and whether it applies to the signal bar close or the fill; and the live entry window start / end for NP-BOND (stored events are all NY PM entries).
2. NP-DOW low-range half size: which range statistic (forecast name / column / period), the exact threshold in points or percentile, and the factor (half of which lots, rounded how); same for the 'late-entry halving' (after which ET minute, factor, rounding; the stored late50 files use 50%).
3. Cross-market feeds for NP-BOND (ZN) and NP-DOW (YM): the live reads from the 1-minute pulls: which file / column, the bar timestamp used (minute close or open), the lag, and what the live does when a minute is missing or stale; the stored triggers read the xmkt store (ZN store ends 2026-11-10 02:59 ET). Please send one live day of the 1-minute pull (the file the relay runs on) for ZN and YM so I can rebuild the trigger from it.
4. NY-FIB: the live pnf_14 brick rule and the scale table the live uses (stats_day / stats_sess fix2?), the live fib-line formula inputs (overnight 18:00-09:29 ET range, the 18 lines, R >= 8) and the live entry window / one-trade-at-a-time rule; and the live trade log of 7 Dec with signal bar and fill times.
5. NPA04: any live rule beyond signal + filters + bracket (cooldown cd1, 35-minute exit, session-end flat 16:00 ET, NY PM entry cutoff)? And the 7 Dec fill details (entry time, side, bar).
6. Ticks / pulls for 2026-12-07 (and any later live days) in the format of /_bars/trades/<UTC day>.parquet, so the bars can be rebuilt and the three 7 Dec live trades checked.
