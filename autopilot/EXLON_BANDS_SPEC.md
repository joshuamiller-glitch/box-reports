# EXLON BANDS SPEC: the five bands + cap + stand-down + entry map, in the engine's terms (EX-LON, 12 Dec; research only)

For EX-GATE's exact Asia / London run. Nothing here changes the execution server, a live chart, a key, spend or data. Every number is a TAPE (chain price-path) result on my own blocked one-position-per-book walks at the live base lots (round turn 0.242 pt per lot, 20 USD per point). Reproduce the SHAPE (piece order, columns), not the dollars. Companion: autopilot/EXLON_SETB_SPEC.md (per-book inputs table, T / R / plan lots / M), FEATURE_BOOK.md (every model input), SIDECAR_V1_RECOMMENDATION.md (models and thresholds).

## 1. The score files (add-only, /mnt/l2/l2vast/_scores/, last 12 months Dec 2025 - Nov 2026, my ten books)
One parquet per target: a_rest_worse.parquet, c_best_next_h1.parquet, d_straight_stop.parquet, f_entry_straight_stop.parquet.
Columns: tag (live / engine book name), book (my short name), ent (entry time, UTC ns, the first print at / after the signal), ent_utc, sec (seconds after the fill; the key of the gate hook is (tag, ent, sec)), score, score_holdout, score_final.
- tag mapping (my book -> live tag): MX16 = KO-FIB, N0122 = KO-FADE, V3B16 = KO-V3B16, ASRSI = AS-RSI, ASPNF = AS-PNF, ASFADE = AS-FADE, RDO6 = KO-RVWB, LOCRUDE = LO-CRUDE, LOBOND = LO-BOND, LNB09 = kolnb09 (matched by stop / target / M; check against your own tag list).
- score = the month-by-month WALK-FORWARD score (each month scored by models trained on trades exited before the month; calibrated; LightGBM). THIS IS THE COLUMN TO TEST ON. score_holdout = the mean of lgbm + xgb + cat + logit trained on trades exited before 2026-05-01 (out of sample from May on, in sample before). score_final = the same family trained on everything to the cap: IN SAMPLE for the whole file, do not use it to judge a band; it is what the sidecar will run.
- sec grids: a: 30 / 60 / 120 / 180 / 300 / 450 / 600 / 900 / 1200 / 1800 / 2700 / 3600 / 5400 / 7200 s (rows exist while the trade is open at that second on my bare walk; 58,604 rows). c1: the same grid, only at-best rows (open profit > 0 and within 0.1 R of the best; 18,297 rows). d: sec = 5 / 10 / 20 / 60 (24,145 rows). f: sec = 0 (6,100 entries).
- Coverage: my signal lists (nightly chain lists), so (tag, ent) pairs the engine does not trade have no use, and engine entries that are not in my list have no score: treat a missing key as "no action".
- The files were built from the final model families listed in /mnt/l2/l2vast/_models/<target>_<family>/strategy_only_{holdout,final}.

## 2. The pieces, exact
Order of operations at an entry: SD gate -> f -> sizer -> CAP -> fill. During the trade: A, (D).
- SD, 60-MINUTE STAND-DOWN (as coded in my walks; per BOOK, NO same-side condition, no guard elsewhere): a STRAIGHT stop = the trade exited at its stop (bare walk: price reached -R) AND its best open profit never reached T/6. After it THAT BOOK takes no entry for 60 minutes after the exit, inside the same session (Asia session id = ET date + 6 h; London = ET date). Earlier prose called it "same-side": the code is per book, either side.
- F, ENTRY MAP: at the fill, f = f_entry_straight_stop (sec 0). f >= 0.25 -> the first clip (the whole entry on the no-step-in books) is multiplied by 0.5 (round, at least 1 lot). It MULTIPLIES the sizer lots (sizer lots x 0.5); never replaces the sizer, never min(). Acts on about 11 percent of entries.
- CAP, DOLLAR-RISK CAP PER TRADE: lots = min(lots, max(1, floor(cap / (R x 20)))) with R = the book's stop in points; cap 10k (15k as the alternative). Per-book lots at cap 10k: MX16 18 -> 16, N0122 6 -> 6, V3B16 12 -> 8, AS-RSI 18 -> 8, AS-PNF 18 -> 11, AS-FADE 3 -> 3, RDO6 18 -> 8, LO-CRUDE 24 -> 5, LO-BOND 2 -> 2, LNB09 6 -> 6 (the exact floor values follow from R in the table of EXLON_SETB_SPEC.md; check yours).
  Optional group cap: open same-side full-stop dollars (sum of lots x R x 20 of the open books of the same side in the session) <= 25k / 40k; a new entry gets the lots that fit, zero = skipped (binds on 40 / 27 percent of trades, costs 55 / 29 percent of income: NOT in the recommended set).
- A, SELL HALF: at the FIRST grid second where a >= 0.70 (a_rest_worse), once per trade: sell floor(N / 2) at market (N >= 2, never all). N = 1: instead pull the stop to (current price - R/4) in the trade's favour (never looser than the original stop). The remaining lots keep the original stop and target.
- D, CLOSE (20 s): at sec = 20, d_straight_stop >= 0.50 -> close all at market. RECOMMENDATION: DROP FROM v1 (section 5).
- c1 (c_best_next_h1): not in the set (optional, log-only first; band c1 >= 0.30 SELL HALF at an at-best second). The score file is provided for completeness.

## 3. Tape reference rows (ten books, 12 months, base lots, no clip, no step-in; bare bracket T / R; scores walk-forward)
| set | largest loss | full-stop$ | best-before-red | days below half-peak | worst day | losing run | income | months > 0 |
|---|---|---|---|---|---|---|---|---|
| BARE | -43.3k | -28.6M | 19.1M | 83/224 | -264k | -225k | +6.49M | 11/12 |
| CAP 10k | -10.0k | -18.1M | 12.9M | 78/217 | -148k | -143k | +3.65M | 11/12 |
| F+A+D+SD + CAP 10k | -10.0k | -11.7M | 10.1M | 87/224 | -107k | -104k | +3.41M | 12/12 |
| F+A+SD + CAP 10k (without D) | -10.0k | -12.2M | 9.6M | 82/223 | -107k | -109k | +3.47M | 12/12 |
Leave-one-out on the four bands + CAP 10k (what each piece carries): CAP: largest loss, worst day; A: full-stop dollars (+1.7M, income price 331k); SD: best-before-red (+1.4M), consistency across months, adds income; F: best-before-red (+2.0M); D: full-stop +0.45M, income about neutral. Days below half-peak is not moved by any piece.

## 4. Stress and live record (read before relying on the tape)
- Friction (1-2 ticks, 1-2 s) leaves the benefit intact in the tape model. Adverse-fill stress (band exits fill at the worst of the next 5 / 20 / 100 prints or 2 / 5 / 10 s; stops fill at the worst of the next prints after the touch): with the stops at the stop price the benefit is 93-99 percent of the zero-stress benefit in full-stop dollars, 87-98 percent in losing run, and the income price rises from 240k to 386k-985k; with the gap on every stop the bare book pays it too and the bands look better (that column flatters). Windows are cut at the bare exit of my walk.
- LIVE RECORD (189 Asia / London rows, 23 Nov - 11 Dec): the set is NEGATIVE on income (+58.9k live -> -25.6k with the set), largest loss -20.3k -> -9.2k, full-stop$ -320k -> -192k, worst day -7.7k -> -19.6k, days below half-peak 8/14 -> 8/12. The damage is concentrated: SD skipped KO-FIB entries after straight stops that then ran +120 pts (57.5k, 28.8k, 7.2k), and f / D / A cut or halved 120-pt KO-FIB winners (29k, 22k). SD alone is -94k live. See MORNING.md block "THE BANDS ON THE LIVE RECORD ONE TRADE AT A TIME" for every trade. 19 days and 189 trades: read as a range, but the KO-FIB 120-pt target is the book the set hurts.

## 5. D band decision
Drop D from v1. Acts on 2.4 percent of trades (131-171 closes), 98 percent of them MX16 (KO-FIB); of the closes 81 percent were bare stops (they saved 1.38M of full-stop dollars) and 19 percent were bare winners (they cost 0.88M), net +26k to +96k on 3.4M (about 1 percent), inside the set its leave-one-out effect is income -66k and nothing in worst day; live (60 s score, there is no 20 s live grid) it closed a 120-pt KO-FIB winner at -3 pts (-29k) and gave a net zero. If kept, MX16 only and log-only first.

## 6. What the engine run should print
Per set the columns of section 3 (objective columns first, income last), month by month income / worst day / largest loss, per piece the number of trades acted on and the dollar change, and the leave-one-out table. Run the sets: BARE, CAP, F, A, SD each alone, then F+A+SD+CAP and F+A+D+SD+CAP, with the score column = score (walk-forward); repeat the best set with score_holdout for May-Nov.
