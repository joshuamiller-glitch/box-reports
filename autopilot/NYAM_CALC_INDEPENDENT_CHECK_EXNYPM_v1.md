# NYAM_CALC_INDEPENDENT_CHECK_EXNYPM_v1: EX-GATE's Python twin (code/live_input_calc_v2.py, SweepsExact on) replayed on my RAW-event folder, 22 NY AM entries (EX-NYPM, 15 Dec 2026; research only)

Setup: the twin is used UNMODIFIED; my runner (/mnt/l2/l2vast/_exnypm_box1/replay_twin_runner.py) feeds, in time order, the raw NQ prints with price and aggressor (150 min), ES and RTY prints, the top-of-book quote events and per-level depth updates rebuilt from raw MBO (quotes 150 min, depth snapshot + updates 5 min), the Globex-day prints (before the 150-minute window) and the prior RTH session prints for the levels, the earlier trades of the day as OnTradeOpened / OnTradeClosed, then calls Inputs() at the signal second. The only non-raw part: the trail minute bars since the last >= 3 h gap are seeded from the derived file (the raw stream back to the gap, 1-4 days, is not in the folder). Expected = the training table values at 17 digits. Match = |difference| <= 1e-9 relative. 22 cases = 5 books, 2026-05-07..07-06.

## Result in one paragraph
61 of 77 inputs match on all 22 entries (61 exact): the clock, desk state (counts, stops, pnl, open same / opposite), the tape signed flow / volume / big-print share / volume rate, mid returns, the book imbalances at levels 1 / 5 / 10, spread and pull, S1 / S2 (bars from prints), S6-S9 as trained, ALL SWEEPS (tape300_sweep_adv / fav exact on 22 of 22 with the identical-timestamp rule), all four trails, flips, distances, agree counts and moves, book flags, risk and target. The remaining 16 inputs are listed below; none is an unexplained twin error except the prior-day levels on Mondays.

## Inputs that do not match on all 22 (worst absolute difference over the 22 entries; entries matched)

| input | status in input_status.csv | worst abs difference | entries matched | cause and verdict |
|---|---|---|---|---|
| DS_min_since_stop |  | 0.0225 | 8 of 22 | table exit time is fractional (a few hundred ms to 0.93 s) while the trade list is whole-second; 8 of 22 exact, worst 0.0225 min: tolerance 0.03 min |
| tape300_nprints | TOL | 317 | 0 of 22 | the table counts rows of its own tape file: up to 3.5% (317 of 9,500) above the Databento trades rows, either sign: tolerance 4% |
| mid_range300_R |  | 511 | 21 of 22 | case c37 (2026-06-19, a holiday): the TABLE value is 511 R because the training mid array is 0 in seconds without a table row (EX-GATE TRAINING_MID_ZERO_SECONDS); the twin value 0.32 R is the clean one: table artifact, not a twin error |
| mid_sd1s300_R |  | 41.7 | 20 of 22 | same c37 artifact (41.8 vs 0.0103) plus c28 (0.0223 vs 0.0223, 1e-4) |
| xm_es_z30 | TOL | 0.273 | 1 of 22 | last ES print vs the table's quote mid of the 1 s table: differences 0.01-0.27 z, median 0.1: tolerance 0.3 |
| xm_es_z120 | TOL | 0.226 | 0 of 22 | same, worst 0.23 |
| xm_rty_z30 | TOL | 0.568 | 0 of 22 | same; RTY ticks are sparse (a second without a print carries the previous one): worst 0.57 z: tolerance 0.6 |
| xm_rty_z120 | TOL | 0.209 | 0 of 22 | same, worst 0.21 |
| xm_nq_z30 | TOL | 2.2e-05 | 19 of 22 | 1e-5 z (last print vs quote-mid differences in 3 cases) |
| lv_d_pdh |  | 1e+09 | 18 of 22 | 4 NaN results (all MONDAYS: c04, c08, c18, c30): the twin loses the prior RTH day across the weekend gap (about 50 h without events; its per-second ring holds 8,192 s): TWIN BUG, the other 18 cases are exact |
| lv_d_pdl |  | 1e+09 | 18 of 22 | same 4 Mondays |
| lv_d_pdc |  | 3 | 20 of 22 | 2 cases (c08, c30, both Mondays): differs by 2.5 and 3.0 points: same weekend-gap cause (it uses an earlier day's close) |
| lv_d_vwap | TOL | 0.0205 | 0 of 22 | the training VWAP uses the 1 s table volume of all instruments (EX-GATE): worst 0.0205 points: tolerance 0.025 |
| rg_ratioU | SKIP | 1e+09 | 1 of 22 | SKIP (forecast table; the twin returns NaN, the table has a value) |
| rg_ratioB | SKIP | 1e+09 | 1 of 22 | SKIP |
| S1_er20 |  | 0.000117 | 21 of 22 | case c10: 0.1751 vs 0.1749 (1.2e-4): a 5-minute close one tick away (bar built from prints vs the 1-minute feed): within 2e-4 |

## For the relay / EX-GATE
1. Twin bug to fix: prior-day levels (lv_d_pdh / pdl / pdc) across a gap longer than the ring (every Monday and after holidays): keep the RTH daily table independent of the per-second ring.
2. Tolerances proposed for the C# parity harness: tape300_nprints 4%; xm_*_z 0.6; lv_d_vwap 0.025 points; DS_min_since_stop 0.03 min; S1 2e-4; mid_range300_R / mid_sd1s300_R: ignore case c37 (table artifact).
3. SKIP: rg_ratioU, rg_ratioB. Everything else, including the sweeps with the exact rule and the book inputs from raw depth, replays exactly or inside the tolerances above.
4. Case flags: c31 and c32 (2026-06-16, roll week) are for NQM6 (the contract the training table follows); a live process that trades NQU6 will not reproduce the tape values of the table on roll days.
5. Run: TWIN=live_input_calc_v2 SWEEPS_EXACT=1 python3 replay_twin_runner.py NYAM_ENTRY_PARITY_REPLAY_EXNYPM_v3 c (30 s per case; the first run with live_input_calc.py gave the same table except the sweeps: 429 / 372 sweeps off in the millisecond version).
