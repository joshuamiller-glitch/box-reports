# NYAM_EVENTS_V2_PLAN_EXNYPM_v1: the file list I would hand W-OPS from my 22-case full folder (EX-NYPM, 15 Dec 2026; sizes measured, gzip level 6)

Source: /mnt/l2/l2vast/_exnypm_box1/NYAM_ENTRY_PARITY_REPLAY_EXNYPM_v3/<case>/ (815 MB, final). Goal: one events.csv.gz per case under a 40 MB base64 cap, built so that NO trimmed-set artefact remains (the five of the relay: nprints is table-side, xm_nq needs >= 65 min of quotes, pdh needs the full prior RTH, the trail seed must not be synthetic quotes, mid-zero case c37 ignored).

## Files per case (all times exact ns -> .NET ticks by W-OPS; same event kinds as events.csv)
1. NQ prints with price and aggressor, last 70 min before the signal (kind P): NQ_prints_150min_before_signal.csv filtered to ts >= signal - 70 min.
2. ES and RTY prints, last 70 min (kind O): ES_prints_150min_before_signal.csv, RTY_prints_150min_before_signal.csv filtered the same way.
3. NQ top-of-book quote events, last 70 min (kind Q): NQ_quotes_top_of_book_150min_before_signal.csv.gz filtered to >= signal - 70 min (>= 65 min is needed for the one-hour sigma of xm_nq_z30; the 5 extra minutes cover the 3,600-second label window plus edge).
4. NQ per-level depth: snapshot + updates for the last 5 minutes (kind D): NQ_depth_per_level_updates_last5min.csv.gz whole (the book inputs read the last minute; 5 minutes is already 2-10 MB).
5. NQ prints from the Globex day start (18:00 ET) to signal - 70 min with price and size, aggressor unknown (kind P with aggressor from the raw file where available): NQ_prints_globex_day_start_to_signal.csv.gz: used for overnight high / low, session VWAP, RTH high / low (RAW prints, 0.2-2.4 MB each: a per-second summary is not needed).
6. NQ prints of the prior RTH session (09:30 < ceil(t) <= 16:00 ET of the last prior weekday: the label rule), raw: NQ_prints_prior_RTH_session.csv.gz (0.1-2.9 MB each); the TRUE prior-day high / low / close are printed per case in the table below (use them as the check value, not a summary event).
7. Trail seed: mid_minute_bars_since_last_reset.csv (derived minute bars of the per-second mid since the last >= 3 h gap, 45-313 kB): load as SEED BARS (a new event kind or a seed call), NOT as synthetic quotes (the synthetic seed in events v1 is what made dist_*, atr_rel, mv_sp*, avg_with differ).
8. Earlier trades: earlier_trades_events_Opened_Closed.csv (kind U / T; entry times included).
9. expected.csv from expected_inputs_77.csv; signal.csv from entry_v2b.json; tolerances: NYAM_TOLERANCES_EXNYPM_v1.csv; SKIP: rg_ratioU, rg_ratioB; case c37: mid_range300_R / mid_sd1s300_R SKIP; c31 / c32: NQM6.

## Sizes per case (kB, gzip; base64 = x 1.334)

| case | NQ 70 min | ES 70 | RTY 70 | quotes 70 min | depth 5 min | Globex-day raw | prior RTH raw | trail seed | plan total kB | base64 MB | prior-day H / L / C by the label rule |
|---|---|---|---|---|---|---|---|---|---|---|---|
| c01_NYOFI | 464 | 497 | 95 | 13206 | 2854 | 1734 | 1693 | 181 | 20724 | 27.6 | H 30599.75 L 30033.0 C 30513.75 |
| c03_NYOFI | 233 | 233 | 73 | 5907 | 6028 | 670 | 2462 | 306 | 15912 | 21.2 | H 28944.75 L 28552.0 C 28684.25 |
| c04_NYOFI | 285 | 300 | 100 | 7443 | 6792 | 904 | 151 | 45 | 16020 | 21.4 | H 30705.0 L 30631.75 C 30647.0 |
| c06_NYEMA | 191 | 195 | 69 | 4361 | 7654 | 764 | 1868 | 111 | 15213 | 20.3 | H 30693.0 L 30292.0 C 30571.5 |
| c07_NYEMA | 281 | 273 | 105 | 6884 | 7232 | 821 | 2580 | 176 | 18352 | 24.5 | H 29296.0 L 28742.0 C 29174.25 |
| c08_NYEMA | 140 | 118 | 41 | 3257 | 2577 | 779 | 1805 | 45 | 8762 | 11.7 | H 29341.0 L 28859.5 C 29339.75 |
| c09_NYEMA | 181 | 249 | 64 | 5584 | 6333 | 1022 | 2568 | 306 | 16307 | 21.8 | H 30193.0 L 29295.75 C 29748.75 |
| c10_NYEMA | 701 | 897 | 252 | 17100 | 4397 | 1336 | 2198 | 242 | 27123 | 36.2 | H 30545.75 L 29923.0 C 29995.0 |
| c13_KONK2 | 463 | 501 | 132 | 14565 | 9657 | 1240 | 2911 | 111 | 29580 | 39.5 | H 29356.25 L 28814.75 C 29098.75 |
| c17_konma04 | 461 | 809 | 157 | 15967 | 5047 | 1151 | 2580 | 310 | 26482 | 35.3 | H 29544.25 L 28577.5 C 29456.75 |
| c18_konma04 | 352 | 346 | 100 | 8919 | 6277 | 904 | 125 | 45 | 17068 | 22.8 | H 29955.25 L 29884.5 C 29901.75 |
| c20_konma04 | 481 | 615 | 116 | 15649 | 3087 | 2441 | 2911 | 117 | 25417 | 33.9 | H 29356.25 L 28814.75 C 29098.75 |
| c22_konmc01 | 463 | 800 | 157 | 16146 | 4782 | 1136 | 2580 | 309 | 26373 | 35.2 | H 29544.25 L 28577.5 C 29456.75 |
| c24_konmc01 | 135 | 130 | 38 | 3453 | 2073 | 765 | 2642 | 176 | 9412 | 12.6 | H 29126.5 L 28663.0 C 28924.5 |
| c25_konmc01 | 602 | 870 | 211 | 17043 | 5209 | 1474 | 2568 | 308 | 28285 | 37.7 | H 30193.0 L 29295.75 C 29748.75 |
| c28_konma04 | 647 | 735 | 192 | 18078 | 2528 | 1683 | 2211 | 237 | 26311 | 35.1 | H 30192.0 L 29877.5 C 30047.25 |
| c30_NYEMA | 591 | 638 | 187 | 15475 | 5775 | 1145 | 2097 | 47 | 25955 | 34.6 | H 30536.0 L 30270.0 C 30397.0 |
| c31_NYEMA | 82 | 678 | 181 | 13509 | 4893 | 222 | 553 | 113 | 20231 | 27.0 | H 30612.5 L 30302.25 C 30567.0 |
| c32_konma04 | 75 | 644 | 143 | 13260 | 3156 | 242 | 553 | 114 | 18187 | 24.3 | H 30612.5 L 30302.25 C 30567.0 |
| c33_konma04 | 418 | 440 | 86 | 14266 | 2844 | 1562 | 1820 | 247 | 21683 | 28.9 | H 28725.75 L 28336.0 C 28710.75 |
| c34_konma04 | 382 | 778 | 122 | 11412 | 3691 | 1464 | 2580 | 313 | 20742 | 27.7 | H 29544.25 L 28577.5 C 29456.75 |
| c37_konma04 | 63 | 63 | 15 | 1826 | 329 | 497 | 2002 | 310 | 5105 | 6.8 | H 30783.25 L 30391.0 C 30692.75 |

Total 439 MB for 22 cases (base64 586 MB); largest case c13_KONK2 39.5 MB base64: under the 40 MB cap for every case. If the disk is tight: the quotes dominate (70 minutes of quote changes: 1.8-18 MB gz); 65 minutes instead of 70 saves 7%. Building it from the folder takes about 10 minutes (one script; the files already exist).
