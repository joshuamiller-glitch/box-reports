# HF_NT8_BUILD_PACK: Asia swing-break WITH + EMA100 + bar delta + Supertrend, RV 12/7, MARKET entry, 8 / 40 (CANDIDATE, one cell)

Written by EX-NT8 2026-11-30 18:09Z. Research only; nothing is on the live or execution servers. Status: **CANDIDATE, POST-HOC, THIN (passes the exact-engine sign test in every window and the engine random-entry null, but found after seeing both halves, sits on a ridge in bracket and bar size, and the shifted-label null is not clean)**. Only the MARKET-entry cell survives the exact engine; every resting-limit variant fails in the engine (see section 5).

## 1. Definition (build spec)
- **Instrument / session:** NQ front contract (roll as the live book does). Trade ONLY signals whose revealing print is in the ASIA session (18:00 to 02:00 ET; minute-of-day >= 1080 or < 120). Flat at 02:00 ET (market) if the bracket has not resolved. One position at a time; cooldown 5 completed bars after the exit; no daily cap; no VWAP or volatility filter (the 'ema100+vr100_1.5+dlt+supertrend' variant produces the identical trade set).
- **Bars: RV (reversal) bars, body 12 ticks, reversal 7 (row id rv_12_7).** Per trading day (label day = ET + 6 h date, resets at 18:00 ET). First print p0: A = floor(p0 / 12) x 12 (ticks), upper limit catHigh = A + 12, lower limit catLow = A - 12. A print inside (catLow, catHigh) accumulates. A print EQUAL to catHigh completes the bar (close = that print), then catHigh += 12 and catLow = catHigh - 8 x 12 (that is (reversal + 1) bodies = 8 x 12 ticks = 24 pt); a print EQUAL to catLow completes the bar and catLow -= 12, catHigh = catLow + 8 x 12. A print BEYOND a limit: the previous bar ended at the previous print (close = last inside print) and is revealed by this print, which opens the new bar; the limit then moves by whole bodies until it contains the print, the opposite limit = (reversal+1) bodies away. The last unfinished bar of the day is never a signal bar. A bar is KNOWN at the revealing print (for an AT-limit completion this is its last print; for a BEYOND completion it is the next print). Builder: code/irx/IRX_hfbars.py rv_bounds (identical kernel); validated bar for bar on 10 rows.
- **Signal (swing break WITH):** swing pivots left 7 / right 15 on the bar highs / lows of the same trading day: pivot high at bar j = high strictly greater than the 7 bars before and not exceeded by the 15 bars after (ties on the right allowed), known only at bar j + 15 (same trading day); mirror for pivot lows (strict on the left, ties allowed on the right). Latest confirmed pivot high H and low L, reset at each new trading day. LONG when a bar CLOSE is above H and the previous bar close was <= H; SHORT when a bar close is below L and the previous close was >= L. Evaluated on the revealing print of the bar (known_ts); order stamped known_ts + 1 s.
- **Filters (all must agree with the side):** (i) close vs EMA100 (pandas ewm span 100, adjust False, on the closes of the continuous bar series, not reset per day): long close > EMA100, short close < EMA100. (ii) bar delta (aggressor buy volume minus aggressor sell volume inside the signal bar, from the print side flag): long delta > 0, short delta < 0. (iii) Supertrend direction (plain, Wilder ATR length 10, width 3.0, band ratchet, flip on close through the band; code th_grid/triggers_b/core.supertrend, module trig_trend_supertrend DEFAULTS): long needs +1, short needs -1.
- **Entry (decision timing, precise):** MARKET, 1 lot. The signal is decided at the revealing print of the bar (known_ts, e.g. 20:23:29.051). The order is released at the next WHOLE second after that print (event ts = floor(known_ts) + 1 s = 20:23:30.000) and the exact engine fills it one further second later (20:23:31.000 in the examples, i.e. about 1.5 to 2 s after the revealing print), at the book price (buy at the ask, sell at the bid; engine entry in the vectors is the book fill, not the bar close). The tape model used first print >= known_ts + 1 s, so the engine result already contains the slower fill. No limit entry (limit entries lose in the engine).
- **Bracket:** target 8.00 pt passive limit at entry +/- 8; stop 40.00 pt stop-market at entry -/+ 40 (engine stop fills slipped to -39.75 / -40.50 in the examples); no breakeven, no trail, no time stop other than the 02:00 ET session end.
- **Costs:** fee $4.84 per lot round trip (0.242 pt). Slippage measured by the engine's book walk (market entry fills at the book, example entries below).
- **Frequency:** 4.3 fills per Asia night over all history (3.1 earlier half, 5.4 later half, 6.5 in L6M, 5.1 in L3M); one lot; max concurrent 1 lot.

## 2. EXACT-ENGINE results (JL3 clone + mf_inject, market events; set TL3_HF_NT8_EMA_M, 43 months; engine net re-computed with the build fee 4.84 per lot because the engine's own net_fee uses about \$1.18)
```
NT8_EMA_M months 37 trades 1938
          fills    win     be  net_per_trade   lo90   hi90  gross  per_night
all      1938.0  0.832  0.822          0.442 -0.199  1.063  0.684      4.336
earlier   645.0  0.819  0.814          0.176 -0.946  1.195  0.418      3.086
later    1293.0  0.838  0.825          0.574 -0.186  1.361  0.816      5.433
L6M       823.0  0.842  0.827          0.660 -0.298  1.560  0.902      6.480
L3M       316.0  0.864  0.826          1.694  0.257  3.076  1.936      5.097
```
(net_per_trade in pt per 1 lot after fee; lo90 / hi90 = 90% bootstrap interval; be = break-even win rate from the realised average win / loss.) Tape comparator (same signals, tape fills): +0.574 all, +0.51 earlier, +0.60 later, +0.97 L6M, +1.47 L3M per trade, win 83.9% vs BE 82.6%, 4.9 per night. The exact engine confirms the tape in sign in both halves and in L6M / L3M (engine net +0.44 / +0.18 / +0.57 / +0.66 / +1.69, i.e. lower than the tape by about 0.1 to 0.4 pt: stop fills slip to 39.75 / 40.5 pt and the fill is at the book). **Statistical strength is marginal:** the 90% intervals of all, earlier, later and L6M include zero (all: -0.20 to +1.06); only L3M excludes it (+0.26 to +3.08). The whole payoff is 83% wins of +8 against losses of about -40.

## 3. Evidence beyond the engine
- Same-bracket random-entry null (same Asia nights, same counts, 200 draws, tape): actual +0.57 per fill against null -0.86 +/- 0.37 (z 3.9; 0 of 200 null draws above +0.27); later half 0.000, L6M 0.000, L3M 0.005 (HF_NT8_NULL.csv).
- Plateau: 50 of the stack's cells (targets 5-10, stops 3-6 x, market and limit) are positive in all five windows on the tape; market neighbours (all history): t6/s36 +0.43, t8/s32 +0.43, t8/s40 +0.57, t8/s48 +0.33, t10/s30 +0.40, t10/s40 +0.51, t10/s60 +0.48; targets <= 5 are negative.
- Walk-forward over 7,772 cells (trailing-12-month pick): top-1 +0.52 OOS per fill, top-10 -0.27: the edge is in few cells, and the lists were pre-selected by EX-HF on the same history.


## 3b. Added controls (steps 1-3 of the 16:xxZ order)
- **Exact-engine random-entry null (10 draws, same Asia nights and per-night counts as the actual events, random completed Asia rv_12_7 bars, random side, market 8/40, same engine, fee 4.84; sets TL3_HF_NT8_NULL0..9):** null net per trade -1.10 +/- 0.40 (range -1.78 to -0.44) against +0.44; earlier -1.23 vs +0.18; later -1.04 vs +0.57; L6M -1.23 vs +0.66; L3M -1.09 vs +1.69 (z about 3.8; 0 of 10 draws reach the actual; null win rate 79.9% vs 83.2%). Only 10 exact draws (the tape null has 200: z 3.9).
- **Shifted-label tape null** (every signal time moved by +/-1..10, 14, 21 calendar days, same side; HF_NT8_SHIFT_NULL.csv): mean -0.68 over 24 shifts; best +0.57 (+4 days) which TIES the actual +0.57; next +0.05. So p is about 0.04 and not clean: one of 24 shifts reproduces the result.
- **Plateau in the EXACT ENGINE (20 neighbours, one parameter at a time; own generator reproduces EX-HF's list 100%; HF_NT8_PLATEAU_ENGINE.csv; net per trade after fee, all / earlier / later / L6M / L3M):** centre +0.44 / +0.18 / +0.57 / +0.66 / +1.69. EMA 150 +0.60 / +0.37 / +0.69 / +1.08 / +1.25; EMA 200 +0.56 / +0.76 / +0.47 / +0.81 / +1.29; EMA 50 +0.22; no EMA +0.24; delta > 10 +0.76 / +0.26 / +0.98 / +1.42 / +2.14; delta > 25 +0.76 (earlier -0.09); NO delta +0.02; supertrend len 14 +0.38; len 7 +0.29; width 2 +0.34; width 4 +0.07; NO supertrend +0.02; swing L5/R10 +0.20; swing L10/R20 -0.27; bars rv_12_8 +0.24, rv_12_6 -0.06, rv_15_7 +0.03, rv_10_7 -0.42; bracket 6/30 -0.13 and 10/50 -0.01. **15 of 20 neighbours are positive over all history, median +0.21, worst -0.42 (rv_10_7), best +0.76 (delta thresholds).** Reading: the parameters of the filters (EMA length, delta threshold, supertrend length) are a plateau, and removing the delta or the supertrend filter removes the edge (both +0.02), so those two filters carry the signal; the bar row and the 8/40 bracket are NOT a plateau (6/30 and 10/50 are about zero, rv_10_7 / rv_12_6 / rv_15_7 are zero or negative), i.e. the cell sits on a ridge in bracket and bar size.
- **Selection history (walk-forward point):** on fold A (2023-04..2025-09, >= 150 fills) this cell ranks 54 of 1,943 market cells (25 of 402 at 1:4-1:5 with target >= 6). The fold-A top 10 market cells (adx_di and supertrend&macd stacks, +0.8 to +2.2 in fold A) are ALL negative in fold B (share positive: top-10 0%, top-25 28%, top-50 28%). A rule 'pick on the earlier half' would NOT have chosen this cell; it was found after seeing both halves, so its fold-B result is not a clean out-of-sample test.

## 4. Vectors (check a re-implementation against these)
Bar / state vectors (raw bar prices in points; ET; the signal bar is bar 0; 'swingH / swingL' = latest confirmed pivot levels; prints back-adjusted library space, compare points not levels):
```
SIG 09-30 20:23:30.000 side -1 bar o/h/l/c(pt) 30755.75 30755.75 30753.0 30753.0 prev close 30756.0 swingH 30834.25 swingL 30754.25 ema100 30767.19 dlt -54.0 st -1 vol 54.0
   bar -3 close ts 20:23:00.046 O 30765.0 H 30768.0 L 30762.0 C 30762.0 dlt 9.0
   bar -2 close ts 20:23:07.627 O 30762.5 H 30763.5 L 30759.0 C 30759.0 dlt -33.0
   bar -1 close ts 20:23:29.051 O 30758.75 H 30765.25 L 30756.0 C 30756.0 dlt -52.0
   bar 0 close ts 20:23:29.051 O 30755.75 H 30755.75 L 30753.0 C 30753.0 dlt -54.0
SIG 09-30 21:33:17.000 side 1 bar o/h/l/c(pt) 30818.0 30839.75 30817.75 30839.75 prev close 30819.0 swingH 30834.25 swingL 30755.0 ema100 30788.21 dlt 41.0 st 1 vol 281.0
   bar -3 close ts 21:25:28.398 O 30834.0 H 30837.0 L 30830.0 C 30837.0 dlt -6.0
   bar -2 close ts 21:25:28.959 O 30837.25 H 30840.0 L 30837.25 C 30840.0 dlt 23.0
   bar -1 close ts 21:31:08.494 O 30840.0 H 30841.0 L 30819.0 C 30819.0 dlt -34.0
   bar 0 close ts 21:33:16.721 O 30818.0 H 30839.75 L 30817.75 C 30839.75 dlt 41.0
SIG 10-01 20:12:50.000 side 1 bar o/h/l/c(pt) 30851.0 30855.0 30845.75 30855.0 prev close 30852.0 swingH 30854.75 swingL 30797.75 ema100 30815.77 dlt 27.0 st 1 vol 217.0
   bar -3 close ts 20:10:27.598 O 30843.75 H 30846.0 L 30843.25 C 30846.0 dlt 28.0
   bar -2 close ts 20:11:24.839 O 30845.0 H 30848.75 L 30835.5 C 30847.25 dlt -19.0
   bar -1 close ts 20:11:45.810 O 30849.25 H 30852.0 L 30843.0 C 30852.0 dlt 31.0
   bar 0 close ts 20:12:49.215 O 30851.0 H 30855.0 L 30845.75 C 30855.0 dlt 27.0
SIG 10-01 21:21:38.000 side -1 bar o/h/l/c(pt) 30810.0 30811.0 30807.0 30807.0 prev close 30810.0 swingH 30864.0 swingL 30810.0 ema100 30842.87 dlt -26.0 st -1 vol 36.0
   bar -3 close ts 21:20:55.403 O 30818.75 H 30821.25 L 30816.25 C 30816.25 dlt -12.0
   bar -2 close ts 21:20:57.323 O 30815.5 H 30815.5 L 30813.0 C 30813.0 dlt -22.0
   bar -1 close ts 21:21:35.289 O 30812.75 H 30818.75 L 30810.0 C 30810.0 dlt 2.0
   bar 0 close ts 21:21:37.594 O 30810.0 H 30811.0 L 30807.0 C 30807.0 dlt -26.0
SIG 10-04 20:10:02.000 side 1 bar o/h/l/c(pt) 31170.0 31173.0 31168.5 31173.0 prev close 31170.0 swingH 31169.0 swingL 31117.75 ema100 31117.33 dlt 41.0 st 1 vol 55.0
   bar -3 close ts 20:05:49.471 O 31161.25 H 31164.0 L 31160.5 C 31164.0 dlt -1.0
   bar -2 close ts 20:08:28.752 O 31163.75 H 31167.0 L 31147.25 C 31167.0 dlt 49.0
   bar -1 close ts 20:10:01.122 O 31167.0 H 31170.0 L 31159.5 C 31170.0 dlt 2.0
   bar 0 close ts 20:10:01.478 O 31170.0 H 31173.0 L 31168.5 C 31173.0 dlt 41.0
SIG 10-04 20:59:17.000 side 1 bar o/h/l/c(pt) 31188.0 31191.0 31186.75 31191.0 prev close 31188.0 swingH 31188.5 swingL 31120.0 ema100 31145.94 dlt 21.0 st 1 vol 47.0
   bar -3 close ts 20:43:29.381 O 31178.0 H 31182.0 L 31176.0 C 31182.0 dlt 5.0
   bar -2 close ts 20:53:38.441 O 31182.0 H 31185.0 L 31169.75 C 31185.0 dlt -30.0
   bar -1 close ts 20:58:51.224 O 31185.25 H 31188.0 L 31176.25 C 31188.0 dlt -11.0
   bar 0 close ts 20:59:16.060 O 31188.0 H 31191.0 L 31186.75 C 31191.0 dlt 21.0
```
First 20 exact-engine trades of October 2026 (set TL3_HF_NT8_EMA_M; prices in library space; gross in points per lot; net after \$4.84):
| signal time (ET) | side | entry | exit | exit type | gross pt | net pt |
|---|---|---|---|---|---|---|
| 09-30 20:23:30 | short | 30759.25 | 30751.25 | Target | +8.00 | +7.76 |
| 09-30 21:33:17 | long | 30839.75 | 30847.75 | Target | +8.00 | +7.76 |
| 10-01 20:12:50 | long | 30855.75 | 30863.75 | Target | +8.00 | +7.76 |
| 10-01 21:21:38 | short | 30805.75 | 30797.75 | Target | +8.00 | +7.76 |
| 10-04 20:10:02 | long | 31173.25 | 31181.25 | Target | +8.00 | +7.76 |
| 10-04 20:59:17 | long | 31190.00 | 31198.00 | Target | +8.00 | +7.76 |
| 10-04 22:49:45 | short | 31133.75 | 31125.75 | Target | +8.00 | +7.76 |
| 10-04 23:59:01 | short | 31074.50 | 31066.50 | Target | +8.00 | +7.76 |
| 10-05 01:30:25 | short | 31034.00 | 31026.00 | Target | +8.00 | +7.76 |
| 10-05 20:32:55 | long | 31387.75 | 31395.75 | Target | +8.00 | +7.76 |
| 10-05 21:08:08 | long | 31403.50 | 31363.00 | Stop | -40.50 | -40.74 |
| 10-05 21:40:58 | short | 31338.25 | 31330.25 | Target | +8.00 | +7.76 |
| 10-07 21:33:12 | long | 31428.25 | 31436.25 | Target | +8.00 | +7.76 |
| 10-07 23:52:05 | short | 31371.25 | 31363.25 | Target | +8.00 | +7.76 |
| 10-08 00:22:55 | short | 31352.25 | 31392.00 | Stop | -39.75 | -39.99 |
| 10-08 01:50:51 | short | 31346.25 | 31338.25 | Target | +8.00 | +7.76 |
| 10-08 19:30:33 | short | 30992.75 | 30984.75 | Target | +8.00 | +7.76 |
| 10-08 21:41:55 | long | 31038.00 | 31046.00 | Target | +8.00 | +7.76 |
| 10-08 23:43:29 | long | 31092.00 | 31100.00 | Target | +8.00 | +7.76 |
| 10-11 21:21:29 | short | 31193.50 | 31185.50 | Target | +8.00 | +7.76 |
October 2026 engine: 125 trades, 109 targets, 16 stops, net +1.85 pt per trade with the engine fee (about +1.67 after 4.84).

## 5. What does NOT work (do not build)
Resting-limit entries (limit at the signal bar close) look good on the tape (EMA stack limit 3 s +0.99, bare +0.63) but FAIL in the exact engine, which models the passive fill with a 0.5 pt adverse haircut and the 1-minute (or 3 s) cancel wait: net per trade after fee, engine, all / earlier / later / L6M / L3M:
- EMA stack, limit 1 min (TL3_HF_NT8_EMA_L): -0.56 / -0.41 / -0.63 / -0.07 / +0.83; limit 3 s haircut 0.5 (EMA_L3): -1.12 / -1.57 / -0.91 / +0.08 / +1.49; limit 3 s haircut 0 (EMA_L3H0): -0.48 / -0.96 / -0.26 / +0.70 / +1.89.
- bare stack limit 1 min (BARE_L): -0.93 / -0.93 / -0.93 / -0.69 / -0.34; limit 3 s (BARE_L3): -1.24 / -1.18 / -1.27 / -0.76 / -0.19.
- supertrend&macd stack rv_15_5 limit 1 min (SMX_L): -0.63 / +0.49 / -1.16 / -0.32 / -0.38; limit 1 s (SMX_L1): -2.25 / -0.63 / -3.05 / -2.13 / -0.50.
So the tape limit leads are demoted to WEAK / NOT CONFIRMED in the engine: the tape through-fill model is too generous for passive fills (no queue, no haircut). The only engine-confirmed cell is the market entry above.

## 6. Risks and open items
- Marginal significance (section 2) and only one of 7,772 tape cells; the stack lists were pre-selected on the same history.
- Loss size: one stop = about 40 pt = \$800 per lot; the tape worst Asia night was -191 pt (all history) for this cell alone.
- 4.3 fills per night (below the 10+ per session wish); diversification into a sleeve dilutes the edge (earlier-half-picked top-5 stacks were +0.28 per fill OOS, top-10 +0.07).
- No exact-engine random-entry null was run (tape null only); an engine prefix / date-shift control is still to do.
- Prices in the engine vectors are back-adjusted library prices; the live implementation uses raw contract prices (points are identical).
