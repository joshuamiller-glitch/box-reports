# NY_INPUT_RECIPES_PACK_NYAM_EXNYPM_v1 (NY AM: the recipe of every input the NY ladder pack reads; EX-NYPM, 15 Dec 2026; research only)

## THE ANSWERS FIRST
1. WHAT THE PACK READS: 42 model inputs (the list below) plus the state inputs progress, lots_open_share, stop_now_R and the aliases openR, bestR, age_s, risk_pts, plus the proxy stop_dist_stops. Pack folder: bundle_every_second_NY_manage_ladder_r1 (manifest features = the 42 + these). The members are scored every wall second t >= 1 of a bare trade (from the fill until the bare exit - 5 s, cap 3,600 s).
2. MISSING VALUES: the NY training table was filled with 0.0 for EVERY member INCLUDING THE TREES (D[INP].fillna(0.0) before fitting). So in this pack a missing input is replaced by 0.0 before scoring for every member; NaN is never passed to the trees (this differs from London / Asia, whose trees take NaN). The manifest missing_rule dict, as written in the pack:
```
{
 "path": "trained on inputs with a missing value replaced by 0.0 (the training table was filled with 0.0 before fitting, trees included): a missing raw input is replaced by 0.0 before scoring; NaN is never passed to the trees",
 "flow": "same as path: a missing raw input is replaced by 0.0 before scoring",
 "linear": "a missing raw input is replaced by 0.0 before the standardiser (model_linear.json impute; coefficients are in raw-input form), exactly as in training",
 "stack": "second stage: its inputs are the calibrated outputs of the first-stage members, never missing",
 "state": "open result, progress and age_s are never missing (progress = open result / target distance, divisor 1.0 when the target is undefined)"
}
```
3. WHERE INPUTS ARE UNDEFINED (per book, table below): no NY book lacks a target (progress = opR is never used in practice); the only undefined inputs are the 7 RG range inputs, undefined together when the entry has fewer than 3 usable 1-minute bars (entry before about 09:33 ET) or no previous trading day with prints. NY AM: undefined on a large share of rows for the books that enter at the open (NY-NODE 62% of rows, konmc01 26%, NY-FIB 21%, NY-OFI 14%, NY-EMA 12%, konma04 8%). Those rows were trained with 0.0 in the 7 RG inputs and the live feed must send 0.0, not NaN, not a guess.
4. ROLL DAYS: a roll day is a day whose print contract differs from the previous trading day's (14 roll days in 2023-04 to 2026-12, 121 NY AM entries). The pack's training rows EXCLUDE roll-day trades, so the pack has never seen a roll-day trade; the prior-day levels cannot be computed on them in the research stores (one contract per day, no basis). Nothing in this pack has been tested on a roll day: the relay should not ask the pack on a roll day (or must treat it as an untested case); the old 'send 0 on roll days' option (NY_DESK_RANGE_RECIPE_EXNYPM_v2) describes the earlier cut-fraction members, NOT this pack.
5. DESK STATE DS_* AND RANGE STATE RG_* (what the live strategy must hold in memory): DS_* from the strategy's own trade log of the SAME session on the SAME ET day: for every earlier trade the entry time, the exit time (when the whole position was closed), the side, the lots at entry, R and the realised net dollars (the full-stop test is pnl_R <= -0.8). IMPORTANT DIFFERENCE: in training the earlier trades' outcomes are the BASE (bare engine) outcomes, without any manager action; live they are the REALISED outcomes (including any action of this or another pack), so DS_stops_before, DS_min_since_stop and DS_pnl_before will differ from training whenever an earlier trade of the day was managed. RG_*: from 1-minute NQ bars of the traded contract aggregated from the PRINT stream since 09:30 ET (the strategy keeps only 30 minutes of prints today: NEW plumbing, as the relay accepted at 1810Z) and the previous trading day's RTH close, high and low carried across days (state at the close). Nothing in the list is unavailable live provided that plumbing exists.
6. stop_dist_stops / st_stop_dist_R PROXY: see the table below; the pack, its sequences and the live feed use opR - stop_now_R; training used the engine value at the decision row.
7. PARITY FOLDER: EVERY_SECOND_PARITY_EXNYPM_PACK_NY_v1 (autopilot/): 6 short bare trades with raw prints, the minute bars used for the range inputs, the earlier trades of the day for the desk inputs, and inputs_every_second.csv (every input and the state inputs at 17 significant digits for every second t = 1 .. last_row_second). Verified with independent code (below).

## Conventions (shared by every input)
F = the fill instant = entry_ns (the entry second); "second t" = F + t seconds; only prints of the TRADED contract (the contract with the most prints that day, column iid); side +1 long / -1 short; R = the original stop in points. P0 = the price of the first print at or after F (in the research; live: the strategy's own fill price: a difference of the fill slippage, the inputs use opR relative to P0). Causal one-second buckets: bucket u = prints with F + (u - 1) s < ts <= F + u s. The same arithmetic as NY_INPUT_RECIPES_EXNYPM_v1.md (14 Dec) and its code ny_parity_build.py; the pack's training table is built by evsec_v2_build.py (tape part) + feat3 / feat4 (desk, range) + the engine fields; sequences of the pack by seqrows_util.make_seq_frame (the same code).
EX-LON recipe pages (EVERY_SECOND_INPUT_RECIPES_EXLON_v1b.md) cover a DIFFERENT input set (30 + 5 inputs: opT, pkT, gbT, T_over_R, tosess_end, N1..N12, F1..F6, et_min_cont); the shared names (opR, pkR, wR, age_s, side, bookc, R) use the same conventions (stops, per-second last-print grid) but no NY input is borrowed from there: this page is self-contained. NOTE the clock: NY et_min is the plain ET minute of the entry, static; London / Asia et_min_cont is continuous and advances with t.

## The inputs (42 model inputs, then the state inputs and aliases)

| input | recipe (page / section) | arithmetic | unit | undefined / missing |
|---|---|---|---|---|
| opR | NY_INPUT_RECIPES_EXNYPM_v1 section 1 (1) | side x (P(t) - P0) / R, P(t) = price of the last print of the traded contract with timestamp <= F + t s (held through seconds without prints); P0 = price of the first print at or after F (F = the entry second, entry_ns) | stops (open result / original stop) | never |
| pkR | same, section 1 (2) | max over u = 0 .. t of opR(u) (the u = 0 value is about 0) | stops | never |
| wR | same, (3) | - min over u = 0 .. t of opR(u) (worst excursion, 0 or more) | stops | never |
| t_since_pk | same, (4) | t - (the first u in 0..t at which opR equals its running maximum) = seconds since the last strict new best | seconds | never |
| t_since_worst | same, (5) | t - (the first u in 0..t at which opR equals its running minimum) | seconds | never |
| sp10 / sp30 | same, (6)(7) | opR(t) - opR(t - 10) / opR(t) - opR(t - 30); opR at a negative second uses the prints BEFORE the fill (the strategy keeps 30 minutes of prints) | stops | never |
| sp60 | same, (8) | opR(t) - opR(t - 60) if t >= 60, else opR(t) | stops | never |
| sv30 / sv60 / sv300 | same, (9)(10)(11) | side x the sum over the last 30 / 60 / 300 one-second buckets of (aggressor_side x size); bucket u = the prints with F + (u - 1) s < ts <= F + u s (CAUSAL, upper edge inclusive); buckets before the fill count; a bucket without prints is 0 | contracts (signed) | never |
| cn30 / cn300 | same, (12)(13) | number of prints in the last 30 buckets / (number of prints in the last 300 buckets) / 10 | prints / prints per 10 | never |
| vol30 | same, (14) | sum of print sizes over the last 30 buckets | contracts | never |
| min_cl_against | same, (15) | count of m in 1 .. min(floor(t / 60), 5) with opR(t - 60 m) < 0 (the open result at the checkpoint seconds, NOT minute-bar closes) | count 0..5 | never |
| t | same, (16) | the age in whole seconds since the fill; the row at t = 1, 2, ... (the pack scores every wall second t >= 1 up to the bare exit - 5, cap 3,600) | seconds | never |
| side | NY_INPUT_RECIPES_EXNYPM_v1 section 2 | +1 long / -1 short, static | - | never |
| et_min | same, section 2 (PLAIN, STATIC: not a continuous clock) | ET hour x 60 + ET minute of the entry second (whole minutes; the seconds are dropped); constant for the whole trade (it does NOT advance with t; London / Asia use et_min_cont, which does) | minutes of the ET day | never |
| bookc | same, section 2 | index of the book name in the sorted list of the pack's books (see the session table below); static | code | never |
| R | same, section 2 | the original stop distance in points of this entry (NY-FIB: the entry's own stop from EXGATE_NY_ENTRY_STOPS_v1); static | points | never |
| gv_best_share | new here (evsec_v2_build.py) | min(pkR / H, 3.0), H = st_H = half of the Target distance in stops | share, capped at 3 | undefined if the entry has no target (fed 0); every NY book has a target |
| gv_given_back | new here | clip((pkR - opR) / max(pkR, 1e-9), -1.0, 3.0) | share in [-1, 3] | never |
| gv_t_since_best | new here | = t_since_pk as a float (same value, separate column) | seconds | never |
| st_stop_dist_R | training: engine; pack and live: PROXY | training used the engine's stop distance at the decision row divided by R (stop_dist_now / R). The pack, its sequences and the live feed use the PROXY opR - stop_now_R = 1 + opR in the bare state (stop at -1 R). See the proxy table below | stops | never |
| st_dist_target_R | new here | st_target_R - opR (Target distance in stops minus the open result) | stops | undefined if no target (fed 0) |
| st_H | new here | 0.5 x target_pts / R (half of the Target distance in stops; the half-sale level) | stops | undefined if no target (fed 0) |
| st_target_R | new here | target_pts / R (Target distance in stops; static) | stops | undefined if no target (fed 0) |
| st_lots | new here | the lots of the entry at the fill (static) | lots | never |
| st_risk_usd | new here | st_lots x 20 x R (dollars at risk at the original stop; static) | USD | never |
| DS_n_before | NY_DESK_RANGE_RECIPE_EXNYPM_v1 section A (1) | number of trades of the SAME session (NY PM: DELTA, DOW, BOND, KO-NPA04; NY AM: NODE, OFI, FIB, BOLL, EMA, KO-NK2, konmc01, konma04) that entered before this entry on the same ET day | count | never (0 when empty) |
| DS_stops_before | same (2) | number of those trades already DONE (exit time <= this entry) that ended as a full stop (pnl_R <= -0.8; pnl_R = realised dollars / (lots at entry x 20 x R)) | count | never |
| DS_min_since_stop | same (3) | minutes from the latest exit among the done full-stop trades to this entry; 999 when there is none | minutes | never (999) |
| DS_pnl_before | same (4) | sum of pnl_R over the done trades | stops | never |
| DS_open_same / DS_open_opp | same (5)(6) | number of earlier trades still open at this entry with the same / the opposite side | count | never |
| RG_pos | NY_DESK_RANGE_RECIPE_EXNYPM_v2 (range inputs) | (px - lo) / (hi - lo), 0.5 if hi = lo; px / hi / lo from the usable 1-minute RTH bars of the day (09:30-16:00 ET, minutes strictly before the entry minute, the bars built from the PRINT store, contract = the print contract of the day) | fraction | undefined (fed 0) with fewer than 3 usable bars (entry before 09:33 ET) or no previous trading day with >= 200 RTH minutes |
| RG_range_R | same | (hi - lo) / R | stops | same |
| RG_vwap_R | same | side x (px - vwap) / R, vwap = sum(close x volume) / max(sum volume, 1) over the usable bars | stops | same |
| RG_or_R | same | side x (px - (oh + ol) / 2) / R, oh / ol = high / low of the usable bars that start before 10:00 ET (px if none) | stops | same |
| RG_prior_close_R / RG_prior_hi_R / RG_prior_lo_R | same | side x (px - pc / ph / pl) / R; pc, ph, pl = close, high, low of the previous trading day's RTH prints (the last earlier day with >= 200 RTH minutes) | stops | same; also undefined (0) on a ROLL day (see below) |
| progress | state input | opR / st_target_R when st_target_R > 0, else opR (divisor 1.0) | fraction of the Target | never |
| lots_open_share | state input | lots open now / initial lots (1.0 until a part is sold) | share | never |
| stop_now_R | state input | the working stop in R from the entry (-1 original; the pack never moves it) | stops | never |
| openR / bestR / age_s / risk_pts | aliases | openR = opR, bestR = pkR, age_s = t, risk_pts = R | - | never |
| stop_dist_stops | proxy (manifest state_inputs) | opR - stop_now_R (= 1 + opR in the bare state); read by the pack beside st_stop_dist_R | stops | never |

## Per-book table of undefined inputs (share of per-second rows of the pack's training table; 0 = defined everywhere)

Books and bookc codes: KO-NK2 0, NY-BOLL 1, NY-EMA 2, NY-FIB 3, NY-NODE 4, NY-OFI 5, konma04 6, konmc01 7. Rows = per-second rows of the pack's table (roll-day trades excluded); 6,587,748 rows.

| book | trades | rows | trades with a target | median stop points | median target points | inputs with undefined share > 0 (share of rows) |
|---|---|---|---|---|---|---|
| KO-NK2 | 426 | 455,580 | 426 of 426 | 120 | 40 | none |
| NY-BOLL | 246 | 365,172 | 246 of 246 | 120 | 60 | none |
| NY-EMA | 232 | 162,513 | 232 of 232 | 80 | 40 | the 7 RG inputs together: 11.7% of rows (fed 0.0) |
| NY-FIB | 814 | 1,914,682 | 814 of 814 | 120 | 120 | the 7 RG inputs together: 20.6% of rows (fed 0.0) |
| NY-NODE | 469 | 1,220,319 | 469 of 469 | 90 | 30 | the 7 RG inputs together: 61.6% of rows (fed 0.0) |
| NY-OFI | 560 | 1,191,622 | 560 of 560 | 60 | 60 | the 7 RG inputs together: 14.4% of rows (fed 0.0) |
| konma04 | 1084 | 653,508 | 1084 of 1084 | 60 | 40 | the 7 RG inputs together: 7.9% of rows (fed 0.0) |
| konmc01 | 414 | 624,352 | 414 of 414 | 120 | 60 | the 7 RG inputs together: 25.8% of rows (fed 0.0) |

No book lacks a target (progress = opR would apply to a book without one: none exists in NY). NY-FIB uses the entry's own stop (72 to 120 points).

## st_stop_dist_R: pack proxy against training
NY AM: mean absolute difference 0.0195 stops over 1,000,000 sampled rows (median 0.0139, p95 0.0583, p99 0.0938, max 0.287; 7.4% of rows differ by more than 0.05). The pack, its test sequences and the live feed use opR - stop_now_R (= 1 + opR in the bare state); training used the engine's stop distance at the decision row, carried forward to the wall second. A small inconsistency that the members were not trained against; stated, not hidden.

## Parity folder and independent check
Folder autopilot/EVERY_SECOND_PARITY_EXNYPM_PACK_NY_v1/: trades.csv (case, kind, book, side, lots, R_pts, target_pts, entry price, entry time, fill print, last_row_second, print contract, book_code), prints.csv (raw prints of the traded contract from 310 s before the fill to 2 s after the last row: ts_ns, offset_ns from the fill, px_raw = quarter-tick x 4 as stored, px in points, sz, aggressor_side, iid), minute_bars.csv (the RTH 1-minute bars the range inputs use: today's usable bars and the previous trading day's), desk_trades.csv (the earlier trades of the session that day: book, entry_ns, exit_ns, side, lots, stop_pts, base_usd, pnl_R), inputs_every_second.csv (17 significant digits), SHA256SUMS (written after every file was closed).

Cases: 0 = near the session open: fewer than 3 usable minute bars, the 7 RG inputs undefined (fed as 0), first trade of the day (NY-FIB, short, 3 lots, R 120, 215 rows, 2026-11-12); 1 = long, NY-FIB (per-entry stop) (NY-FIB, long, 3 lots, R 120, 245 rows, 2026-02-17); 2 = short, NY-NODE (stop 90 pts, target 30 pts) (NY-NODE, short, 4 lots, R 90, 200 rows, 2026-10-21); 3 = NY-OFI (stop 60 pts) (NY-OFI, long, 5 lots, R 60, 335 rows, 2026-04-10); 4 = konma04 (stop 60 pts, target 40 pts) (konma04, short, 2 lots, R 60, 157 rows, 2026-06-01); 5 = another trade of the session open at the entry (konma04, long, 2 lots, R 60, 401 rows, 2026-01-07). No case lacks a target (none exists); no roll-day case (the pack has none).

INDEPENDENT CHECK (plain-python reference ny_parity_build.ref_inputs from the raw prints; desk and range inputs recomputed from desk_trades.csv and minute_bars.csv; gv_ and st_ columns from the trade facts): path inputs max absolute difference 0; derived (gv_*, st_*, progress) 0; desk inputs 0; range inputs 0 on the cases with >= 3 usable bars (the cases with fewer have the RG inputs = 0.0 in the file). Tolerance for the relay: 1e-9 relative on the path inputs, 1e-6 on the desk and range inputs.

SHA256SUMS of the folder:
```
059d217df6e37fd8485dcd8deaec38dd8ba4caab83c880b85c86ecfec41a368a  desk_trades.csv
23cd162375e6b95e33df773b5f60a243956f7ca167b6d4b2e1576c8d1add68e9  inputs_every_second.csv
889f726de2d23e108eff075005bc6db7366c5b7d46e8a854cef4685354f75666  minute_bars.csv
ca1c1921ea2d3755e22562aedb4faf3b61bb37f4db0b2ec3d1e82ee604d7e7c1  prints.csv
538de16f87f747712092e27f160ec892890c01a8de89421d9afa59c45d643787  trades.csv
```

## Honest caveats
- The research fill price P0 is the first print at or after the entry second; the live fill differs by slippage; the strategy must compute opR with its own P0 (that is what training did relative to the traded price path, but the P0 itself differs by the fill).
- DS_* in training are bare-engine outcomes; live they are realised (section 5). The members were never trained on managed-trade desk states.
- NY AM entries at the open have the 7 RG inputs at 0.0 (undefined): the members saw this often (NODE 62%).
- The proxy st_stop_dist_R differs from training by about 0.02 stops on average.
- Roll days are untested (section 4).
- The folder is a parity set (5 or 6 short trades), not a proof of every input on every book; the relay's own log comparison (1e-9 against its logged inputs) is the proof.

## Added in v2 (15 Dec): the TAKE rung and the rows
- TAKE (close the whole trade) needs a STRICT run of 60 consecutive wall seconds in which PAY's two tests AND PROTECT_ALT's question all hold on a green trade and the veto is false; a gap in the wall-second sequence resets the run to 0 (no carrying of the run across a gap). Counting the run across gaps would give more TAKE fires (NY PM 107 against 94 trades, NY AM 212 against 188 on dial 1 in the out-of-fold replay).
- Trade denominators in the pack manifest (fires per 100 trades): NY PM 2,608 and NY AM 4,245 trades = the trades in the training table after dropping the roll-day trades by TWO flags: the engine roll-day flag (3 NY PM, 0 NY AM) and my range-feed roll-day flag RG_roll_day (51 NY PM, 46 NY AM); EX-GATE's tables keep every trade that is not on his own roll-day list (2,678 and 4,393). The per-100 figures therefore differ by the denominator only.
- PROTECT_ALT right share in the manifest was computed with my family label q_rev_half (halved before a new best, graded at the decision step); EX-GATE's helper column halved_before_new_best (exit price counted as a final row) grades 7 of 717 NY PM fires differently (0.739 against 0.729 pooled on dial 1); the shipped lines are the lines chosen with my label; the two labels agree on the Target part (o_p_target against the exit class: 0 differences on the 717 fires).

## Added in v3 (15 Dec; the v2 pages were sent and are not edited): the ONE-LOT RULE
- PAY and PROTECT sell a third and are never asked for the last lot: the condition of PAY and of PROTECT is FALSE whenever only one lot is open (lots_open = 1; the third is q = max(1, min(lots_open - 1, floor(initial_lots / 3))), "never the last lot; no sale when lots_open = 1"). The relay's code must therefore gate PAY and PROTECT on the open lots (lots_open_share x lots_initial) >= 2 BEFORE the run counter counts a second (the logged cond_pay / cond_protect columns already contain this gate). NY AM trades have few lots, so this bites there: a scorer without the gate showed 196 PAY rows on dial 1 and 171 PROTECT rows on dial 2 where the pack's own conditions are false (EX-GATE PACK_CHECK_NYAM_EXGATE_v2).
- TAKE closes ALL open lots: it is NOT gated by the lot count (it fires with one lot open). TAKE keeps its own rule: green trade, strict 60 consecutive wall seconds, no veto.
- This line goes into install_notes of any next revision of the NY packs (the shipped r3fs folders are not edited).
