# EX_V102_NYC17 (EX-FIT, 4 Dec 2026): NYC17 x1 (NY AM, L2_micmid): what the L2 token adds, knock-out boundaries, key grid, ladder, November signals
Base v102 = +4,357k / DD 24.4k / ww -15.9k / wd -23.6k. NYC17 = vrb_400 volume-run bars, stochastic zone break INVERTED, filters B_supertrend + B_hma_turn + vwap + vr800_1.3 + L2_micmid, bracket 12 target / 100 stop, x1. L2 CANDIDATE.

## 1. What the L2 token adds (exact rows on v102, events rebuilt from the tape estimator with the same code path, 1 lot)
| row | trades | income vs v102 | DD | ww | wd | held-out | luck | WF | own H0..H4 ($k) | KO |
|---|---|---|---|---|---|---|---|---|---|---|
| with L2_micmid (stored HF_NYC17 events, 1,172) | 1,172 | +28.5k (100.7%) | 23.7k | -16.1k | -23.4k | 10/10, 10/10 | 30 | 81/81/85 | +14.2 / +9.5 / +11.1 / -0.5 / +9.1 | PASS (67% / 78%) |
| with L2_micmid (rebuilt, TL3_EXF_R358_NYC17X_L2) | 1,184 | +18k (100.4%) | 24.0k | -16.1k | -23.4k | 7/7 | 28 | 61/31/15 | +11.2 / +2.1 / +11.1 / -0.5 / +9.1 | FAIL (H1 = 19%) |
| WITHOUT the token (TL3_EXF_R358_NYC17X_noL2) | 2,435 | +16k (100.4%) | 27.5k | -14.9k | -25.7k | 3/3 | 16 | 21/23/15 | +10.4 / +12.3 / +5.4 / -11.1 / +9.3 | FAIL (H3 -11.1) |
Reading: the token roughly halves the trades (2,435 -> 1,184) and is what makes the add lower DD: without it DD rises to 27.5k, luck 16, held-out 3/3. The two with-token event files differ in 111 events (1,040 of 1,172 stored events match the rebuild by signal second) and the knock-out result moves with them (H1 +9.5k vs +2.1k): the stored-event pass is NOT robust to the event construction (a flag: the knock-out margin is thin and the cell is sensitive to which signals are taken, the L2 sign is a coin-flip at the touch). Tape estimator (1 lot, no caps) with the token, periods P0..P4 (net $, 13 May edges): 11,530 / 3,666 / 11,338 / 364 / 6,850; without: 6,111 / 388 / 10,502 / -11,286 / 10,851.

## 2. Knock-out by half-year, both H0 boundaries (exact own series; delta = set minus v102 NY AM set)
| row | boundary | H0 / H1 / H2 / H3 / H4 | H1/H0 | H2/H0 | rule |
|---|---|---|---|---|---|
| NYC17 add, own = delta | H0 from 05-01 | +14.2 / +9.5 / +11.1 / -0.5 / +9.1 | 67% | 78% | PASS |
| NYC17 add, own = delta | H0 from 04-30 | +14.9 / +9.2 / +9.1 / +1.2 / +8.8 | 62% | 61% | PASS (thin) |
| swap NMC01 4->3 + NYC17: own NYC17 | 05-01 / 04-30 | as above | | | PASS |
| swap NMC01 4->3 + NYC17: DELTA vs v102 NY AM | 05-01 | +9.7 / -0.8 / -9.0 / -7.8 / +6.0 | -8% | -92% | FAIL |
| same | 04-30 | +10.4 / -1.0 / -10.9 / -6.1 / +5.7 | -10% | -105% | FAIL |
The add passes under either boundary; the swap row fails on its delta (the NMC01 lot given up earned in H1..H3 as much as NYC17 adds), so the swap is NOT supported; only the add is.

## 3. Nested / first-half forward
NYC17 add: first half (to 2025-04-29) DD 24.4k -> 23.7k, income -5k; second half DD 23.6k -> 23.4k, income +34k, but second-half worst week -13.0k vs -11.2k. Nested over the 32-row diversifier family (EX_V102_KO.md): 5/10 test DD <= v102, mean ratio 1.02; NYC17 was the pick in 2 of 10 splits (below v102 both times). Rebuilt-event version fails WF (61/31/15).

## 4. Key grid on the NYC17 stream (exact, v102; plain add DD 23.7k, +28.5k)
| key | income vs v102 | DD | ww | wd | held-out | luck | WF | own H0..H4 | KO |
|---|---|---|---|---|---|---|---|---|---|
| TR75_10 (trail armed 75% of target, 1.0R) | +29.3k | 23.7k | -16.1k | -23.4k | 10/10 | 30 | 82/81/85 | +15.0 / +10.1 / +11.3 / -1.2 / +9.2 | PASS |
| TR50_10 | +27.8k | 23.7k | -16.1k | -23.4k | 10/10 | 30 | 82/81/85 | +13.0 / +10.1 / +11.0 / -1.5 / +9.3 | PASS |
| C15_50 (cut 15 min, R 0.5) | +22.5k | 23.7k | -16.1k | -23.4k | 10/10 | 30 | 78/81/85 | +13.7 / +9.0 / +11.8 / -5.4 / +10.5 | PASS |
| TR50_10 + C15_50 | +23.7k | 23.7k | -16.1k | -23.4k | 10/10 | 30 | 78/81/85 | +13.8 / +9.7 / +11.7 / -5.3 / +10.6 | PASS |
| G75_75 / G50_75 / G50_50 / G30_75 | -0.2k..+29.4k | 23.9-24.1k | -15.4..-17.1k | -23.5..-23.6k | 10/10 | 26-30 | 72-76/81/85-92 | smaller | FAIL on G75_75, G50_75, G30_75, G50_50 |
| C15_25 / C30_25 / C30_50 / G75_75C30_50 | +20..+25k | 24.6-24.8k | -15.0..-16.3k | -24.6..-24.8k | 6/6 | 17-27 | 63-72/73-81/85-92 | | DD up |
Best profit key TR75_10 (income +29.3k, KO PASS, same DD); best loss key C15_50 (neutral on DD, H3 -5.4, worse than plain). All keys are DD-neutral at the whole-book level: the 100-point stop is almost never hit as a stop in the v102 windows (the exits are the 12-point target or the 12:00 flat). Best pair as run: TR50_10 + C15_50 (neutral).

## 5. Ladder (whole book, v102 xk vs v102 xk + NYC17 xk; NY AM ladder = R320 cap-3 set + NYC17 with lots k; NP v102 ladder built here)
| k | v102 DD | + NYC17 | income | DD | ww | wd |
|---|---|---|---|---|---|---|
| x1 | 24.4k | | 100.7% | 23.7k (x0.97) | -16.1k | -23.4k |
| x2 | 46.0k (x1.88) | | 100.3% | 45.5k (x1.86) | -30.3k (v102 -28.9k) | -44.2k |
| x3 | 70.8k (x2.90) | | 100.4% | 69.2k (x2.83) | -46.4k (v102 -44.8k) | -66.0k |
| x5 | 116.7k (x4.78) | | 100.4% | 114.1k (x4.67) | -76.7k (v102 -73.7k) | -110.0k |
DD stays 1-3% lower at every scale but the worst week is 1.4-3.0k worse (the stop is 100 points per lot).

## 6. L2_micmid: exact table facts and November signals
- Source / build: NQ mbp-10 snapshots aggregated to one row per second (`/mnt/l2/l2vast/tables/NQ/1s/<YYYY-MM>.parquet` + `__ext_*`; doc: DS3_L2_FEATURE_DEFS.md: 'book state = last snapshot with ts <= T, T = END of second'; the builder script itself was not found on disk, so this is from the table, its documentation and a reproduction from the raw feed). Row `ts` = the second-END stamp; `mid` = (bid_px + ask_px) / 2; `micro` = (bid_px x asz1 + ask_px x bsz1) / (bsz1 + asz1); sizes in contracts (level 1). Front instrument per day = most trades (NQZ6, id 261401 in November).
- Alignment for a signal bar closing at tc: use the row stamped floor((tc - 1 s)) (the last full second-end at or before tc - 1 s; measured state age 1.000-1.014 s); stale by 30 s or more = NaN = BLOCK.
- Reproduction from the raw mbp-10 daily files (`raw/NQ/ext/GLBX-*/glbx-mdp3-<date>.mbp-10.dbn.zst`, `ts_event`, level 0 = best bid / ask): 10-29 10:57:37 short -0.125 (table -0.125), 11:41:53 long +0.0833 (table +0.0840: the table stores float32 sizes), 10-30 09:53:13 short -0.125 (table -0.125), 10:32:30 short 0.000 (table 0.000): the raw reproduction matches the table on all four.
- TIE / ZERO: micmid = 0 exactly whenever level-1 bid size = ask size; 0 blocks both sides (neither > 0 nor < 0). 14 of the 22 signals that pass the other four filters had micmid exactly 0.
- Data end: the 1-second table ends 2026-11-05 (11-05 is mostly empty: NY AM L2 NaN 96%); 11-02..11-04 have NO vrb_400 bars at all (bar store hole); 11-06, 11-09, 11-10 have bars but no table rows (L2 NaN). The raw mbp-10 daily files exist for 11-06, 11-09, 11-10 and were read directly (above).
- Signals passing the other four filters (vwap, supertrend, hma_turn, vr800) with L2_micmid from the raw feed (full list autopilot/EX_V102_NYC17_micmid_raw.csv; all 120 / 106 / 66 / 124 / 94 / 95 signals per date with PASS / BLOCK per filter in EX_V102_NYC17_signals.csv):
| date | signal bar close ET | side | micmid | L2 | result |
|---|---|---|---|---|---|
| 2026-10-29 | 10:57:37 | short | -0.125 | PASS | TAKEN |
| 2026-10-29 | 11:41:53 | long | +0.083 | PASS | TAKEN |
| 2026-10-30 | 09:53:13 | short | -0.125 | PASS | TAKEN |
| 2026-10-30 | 10:32:30 | short | 0.000 | BLOCK (tie) | not taken |
| 2026-11-05 | 11:39:46 / 11:46:15 | long | 0.000 / -0.208 | BLOCK | not taken |
| 2026-11-06 | 10:03:40, 10:04:23, 10:12:10, 11:04:40 | long | 0.000 each | BLOCK (tie) | not taken (no trade on 6 Nov) |
| 2026-11-09 | 11:11:43, 11:12:42, 11:13:01 | long | 0.000 each | BLOCK (tie) | not taken |
| 2026-11-09 | 11:34:24 | long | +0.250 | PASS | TAKEN (entry 11:34:25, bracket 12 / 100, flat 12:00) |
| 2026-11-10 | 09:45:05, 09:45:37, 10:03:56, 10:39:06, 11:05:30 | | 0.000 each | BLOCK (tie) | not taken |
| 2026-11-10 | 10:15:05 long (-0.125), 10:18:13 long (-0.893) | | negative for a long | BLOCK | not taken |
| 2026-11-10 | 11:34:42 | short | -0.125 | PASS | TAKEN (entry 11:34:43) |
Fills and P&L for the two November trades are not computed (no tape trade walk on those days here).

## 7. Verdict
NYC17 x1 as an add on v102 (stored events): passes every gate and the knock-out under both H0 boundaries, DD -0.7k, key grid DD-neutral (profit key TR75_10 best), ladder DD 1-3% lower with a slightly worse worst week. Caveats stated: L2 token essential (without it DD 27.5k, luck 16); the rebuilt-event version fails the knock-out and WF (the cell is sensitive to which 111 events are taken); the swap with NMC01 fails on its delta; the token is a sign test that is 0 (BLOCK) on 14 of 22 candidate signals. The token is codable from the level-1 quote stream (best bid / ask price and size, 1-second sampled, ~1 s before the bar close); no MBO and no depth beyond level 1.

---
# ADDENDUM (4 Dec 2026, order 0535Z item D): ONE live-style construction of NYC17, its gates, the November list, and what a live build needs
## 8. Which construction is the live-style one
Check: the stored vrb_400 bar row is REPRODUCED BIT FOR BIT from the stored prints by the builder code (th_bars/build_month.py, kernel k_imb) with its own scale: rebuilt 2025-12 = 53,500 bars, identical to the stored file (known_ts equal on every bar; code/ex_fit/r386_vrb.py). The scale is causal (threshold of a trading day uses only the 20 trading days BEFORE it). So the current stored row + the L2 state read as a live feed would see it (the last full second-end row at or before bar close minus 1 s; raw mbp-10 reproduces the table on every signal checked) IS the live-style construction. The 'stored' event file HF_NYC17 (1,172 events) is a STALE event build: it differs from the current bars from 2025-11 on (EX_V102_NEW.md section 3) and is not what a live builder produces. Everything below is on the live-style construction = the rebuilt events (1,184 trades, exact rows TL3_EXF_R358_NYC17X_L2_x1_TG).
## 9. Gates on the live-style construction (exact, v102 + NYC17 x1)
| gate | result |
|---|---|
| income / DD / ww / wd | +18k (100.4%) / 24.0k (v102 24.4k) / -16.1k / -23.4k |
| held-out (score, DD) | 7/10, 7/10 |
| luck | 28 / 30 |
| walk-forward (all / L26 / L13) | 61 / 31 / 15% |
| own series H0..H4 (H0 from 05-01) | +11.2 / +2.1 / +11.1 / -0.5 / +9.1k: H1 = 19% of H0, H2 = 99% -> knock-out FAIL |
| own series, H0 from 04-30 | +11.4 / +2.3 / +9.1 / +1.2 / +8.8k: H1 = 20%, H2 = 80% -> FAIL |
VERDICT: NYC17 is NOT validated on the live-style construction: the knock-out fails under both boundaries (the newest-but-one half-year earns only +2.1k against +11.2k in the newest), walk-forward fails (31 / 15% on the trailing windows), the DD gain shrinks to 0.4k. The earlier pass (EX_V102_NYC17.md sections 1-7) belongs to the stale event file.
## 10. Trade list (live-style construction; L2_micmid for 11-06 / 11-09 / 11-10 from the raw mbp-10 daily files)
All five taken trades hit the 12-point target within 6 seconds to 4 minutes: net +$235 each at 1 lot (12.0 pts x $20 - $4.84): 2026-10-29 10:57:37 short (target 10:58:09), 10-29 11:41:53 long (11:42:56), 10-30 09:53:13 short (09:57:12), 11-09 11:34:24 long, micmid +0.25 (entry 11:34:25, target 11:37:33), 11-10 11:34:42 short, micmid -0.125 (entry 11:34:43, target 11:34:49). No taken trade on 11-06 (4 signals through the other four filters, micmid exactly 0 each: BLOCK). Full PASS / BLOCK per signal and micmid values: EX_V102_NYC17.md section 6, EX_V102_NYC17_signals.csv, EX_V102_NYC17_micmid_raw.csv. 11-02..11-04: no vrb_400 bars (store hole); L2 table ends 11-05.
## 11. What a live build needs (exact algorithms)
A. Bars `vrb_400` (volume-run bars; code th_bars/kernels.py k_imb with wmode = 1 (volume), run = 1): input = the front-contract trade prints (ts ns, price in ticks, size, aggressor side; if side = 0 use the tick rule: up-tick buy, down-tick sell, else the previous side). One stream per session segment key = trading date x 10 + session code (0 Asia 18:00-02:00 ET, 1 London 02:00-08:30, 2 pre 08:30-09:30, 3 NY AM 09:30-12:00, 4 NY PM 12:00-16:00, 5 close 16:00-18:00; trading date = ET + 6 h); state is re-initialised at every segment change and instrument roll (an open bar is emitted as a partial bar, part = 1, and is never a signal bar).
 - T0 = max(10, 400 x s_n); s_n = median of the total print counts of the 20 trading days BEFORE this trading date / 373,169 (373,169 = median of the print counts of the first 60 trading days, 2023-04-03..2023-06-23); example s_n for 2026-11-10 = 1.340 -> T0 = 536.
 - State at segment start: eT = T0; pb = 0.5; ewb = ews = 1.0; a = 1 / max(T0, 10).
 - For each print: w = size; b = side; if b > 0: thb += w, ewb += a (w - ewb), pb += a (1 - pb); else ths += w, ews += a (w - ews), pb += a (0 - pb); bar close when max(thb, ths) >= eT x max(pb x ewb, (1 - pb) x ews). The bar holds o / h / l / c / volume / n prints / delta; the bar is KNOWN at the closing print's time.
 - After a close: eT = 0.8 x eT + 0.2 x n (n = prints in the bar), clamped to [T0 / 4, 4 x T0]; thb = ths = 0.
 - The stored bars reproduce from the stored print files exactly; a live feed must carry the SAME print stream (same consolidation, same aggressor side, same contract choice), because the run bars are path-dependent: one different print changes all later boundaries of that session.
B. Signal and filters (as in KO_PACK_NYC17x1.md): stochastic zone-break trigger inverted, supertrend / hma_turn / vwap / vr800 filters evaluated on these bars, then L2_micmid. Entry at the signal bar close + 1 s as a market order, bracket 12 target / 100 stop, flat 12:00.
C. The 1-second quote table (the original builder script is not on disk). Algorithm that reproduces the table's micmid exactly (verified on 22 signals against the raw mbp-10 files): from the MBP-10 stream of the front contract (front = the instrument with the most trades that UTC day), keep the latest book snapshot; at each whole second T (UTC) emit one row with ts = T and the LAST snapshot with ts_event <= T: bid_px = best bid price, ask_px = best ask price, bsz1 / asz1 = best bid / ask size in contracts, mid = (bid_px + ask_px) / 2, micro = (bid_px x asz1 + ask_px x bsz1) / (bsz1 + asz1), age_ns = T - ts_event of that snapshot. For a signal bar closing at tc: use the row with ts = floor((tc - 1 s) / 1 s) x 1 s (the last full second at or before tc - 1 s); if that snapshot is >= 30 s old: NaN = BLOCK. micmid = micro - mid in index points: LONG passes when micmid > 0, SHORT when micmid < 0, 0 blocks. Only level-1 price and size are needed; the sizes in the table are float32 (differences of ~1e-3 points vs raw: +0.0833 raw vs +0.0840 table), irrelevant to the sign except at exact ties, which the raw feed reproduces.
Limits of this check: the L2 values were compared with the raw feed only on the 22 signals that pass the other four filters (10-29, 10-30, 11-05, 11-06, 11-09, 11-10); the bars were rebuilt from the stored prints (not from the original mbp-10 / trades feed), so the raw-feed differences in print consolidation are not tested.
