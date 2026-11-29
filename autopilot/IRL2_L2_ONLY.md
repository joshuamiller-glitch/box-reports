# IRL2_L2_ONLY: which inverted-R books and management keys need order-by-order (L3) and which run on price-level depth (L2) only

Research only. Nothing bought, nothing connected, nothing coded for live. Written 05:04Z 28 Nov 2026 (first table page; results sections fill in as the re-scores finish). Order: autopilot/DIRECTIVE_20261128_2308Z_L2_ONLY_LIVE.md.

## ANSWER FIRST

**Two SEPARATE reasons a book is not live-reproducible, both found in the 40 manifest books (IR_manifest_c1; the 128 sized variants IRN_* share the bases): (A) ORDER-LEVEL BOOK MESSAGES (L3): 3 books (IR_LO04, IR_NY07, IR_NY10) were built on a message clock (bmsg / bmsgq bars: one bar per N order-level book messages). Their triggers are not L3 (Keltner break and engulf read bar prices; IR_NY07 trig_book_cancel reads add / cancel features ALREADY computed from 100 ms 10-level snapshots minus trade volume = an L2 estimate), so the only L3 element is the clock; the L2-only clock (price-level depth update counts) is re-scored in section 4. (B) RECORD-LEVEL TAPE (not depth, not L3 book): 13 books are built on bars made from one record per resting-order FILL (tsf size-filter, trb tick-run, dltor delta-or-range, entropy), while the live feed gives prints (D8 print rule: consecutive same price + same side records merged) and these bar types have NO run-merged builder yet: IR_AS01, AS04, AS05, AS07, LO02, LO03, LO06, LO09, LO10 (tsf), NY08, NY09 (dltor), LO07 (entropy), NP06 (trb_400) [W-PLAN-AS: NY09, NY10, AS04, NP06 are NOT BUILDABLE; NY01, NY05, NY06, AS02 have run-merged re-runs queued]. NY10 has both reasons. The remaining 24 books use bar types that exist on run-merged prints (vol, vrb, dol, dib, drb, tick, cusum, time, pnf, swing, pasl, lbrk) and no book data: L2 IS ENOUGH as built.**

**Management keys: imb, sup2, abs2, l2tr are L2 by definition. sup3 (cancelled vs traded size) uses the per-second cancel column, which the 1-s table builds from the order-CANCEL action records of mbp-10 (a message-level fact); the L2 version is "size removed from a level that trades at that level do not explain". swp (adverse sweep volume) and abs3 (refills) are built in the 1-s table from trades grouped by exchange packet and from top-of-book size / price after a trade-driven touch clear: they use no order-level message, so they are L2-ENOUGH (swp needs the live trade stream to carry the exchange timestamp or packet so that prints of one aggressor can be grouped).**

**The queue-position (limit order) question is already measured: the L3 replay of limit entries gains $3-5 per fill over the print-tape fill rule, and the L2-only estimate of the queue (displayed size ahead, no knowledge of which orders cancel) is within $0.00 to $0.17 per fill of the L3 queue at every target size (IR2_FASTBARS section "L3 vs WITHOUT"). Market and stop entries have no queue.**

**CORRECTED RESULT (tick tape, 1 lot, section 4b is the headline; quick-sim section 4 is optimistic): IR_LO04 and IR_NY10 do not keep the edge on the L2 clock; IR_NY07 keeps about half (stop-market +11,175 vs +24,214 L3, gates PASS, fold A thin). Quick-sim, for reference: the L2-only message clock does NOT keep the edge: IR_LO04 +25,474 $ (L3) vs -23,667 $ (L2), IR_NY07 +46,733 vs +10,196 (fails fold A, L3M, persistence), IR_NY10 +52,340 vs -66,600; L3 adds about $204,618 net (49,141 + 36,537 + 118,940; quick-sim, corrected from an arithmetic slip of $162k) on the three books over 42 months at 2 lots (quick-sim). So LO04 and NY10 NEED L3 AS BUILT, NY07 may be built from L2 at about half value (to be confirmed at delays and per-packet clock); the relay must not code LO04/NY10 from L2; but an edge that vanishes when the clock counts depth updates instead of order messages is fragile, so no L3 purchase is recommended on their account. Keys sup3 / swp / abs3: L2 feed within $1,400 of the L3 feed and none of them helps either way (section 6). Details in sections 4 to 6. Nothing here asks for an L3 feed; the open question is in QUESTIONS_FOR_JOSH.md (what data would have to be live, not historical).**

## 1. What the live strategy has and what the research used (coverage)

| input | held for | what it is | live (L2: trades + top of book + price-level depth) |
|---|---|---|---|
| raw mbp-10 (Databento), monthly files | 2023-03 .. 2026-11 (2025-01, -02, -04 monthly files are not in the done folder; the per-day book tables and replica days exist for them) | one record per order event (action A / C / M / T) with the 10-level price-level book after the event: carries the ACTION LETTER, i.e. whether a size change was an add, a cancel, a modify or a trade | the action letter is not available live; the 10-level sizes and the trades are |
| book day tables _bars/book/<day>.parquet | 2023-03-01 .. 2026-11-12 | trades + packet-end quote states with running counts cum / cA / cC / cM / cT (all messages, adds, cancels, modifies, trades) | counts of ORDER messages: not live |
| hist replica days _hist_replica/days/<Y>/NQ_<day>.npz | 2023-02-01 .. 2026-10-30 | 100 ms-final 10-level snapshots (g_*), 1 ms top of book (g1_*), every trade print with ts_event / ts_recv / side (p_*) | LIVE-EQUIVALENT (depth + trades) |
| per-second feed ir_l2_<YYYY-MM>.parquet | 2023-02 .. 2026-10 (45 files) | imb10 imb5 bs3 as3 bs10 as10 (L2) ; bcan acan (size of C-action records) ; btrd atrd (trades at the touch) ; swpb swps (packet sweeps) ; refill | bcan / acan are message-level; the rest are L2 / trades |
| order-by-order MBO | 2023-04 .. 2026-11 (box 1) | order ids, true queue | not live; used for the queue replay only (12 sampled days 2026-05..10) |
| L2-only rebuild (this page) | see section 3 | price-level update counts, level-size reductions net of trades, sweeps from prints, refills from touch size | LIVE-EQUIVALENT |

## 2. Classification: management keys (IR_MANAGEMENT_KEYS addendum 8 list)

| key | what it reads | built from | verdict | note |
|---|---|---|---|---|
| imb (10 s, 0.30) | 10-level size imbalance | mbp-10 sizes at 1 s | L2 IS ENOUGH | depth sizes only |
| sup2 (0.4, 3 s) | size at the first 3 levels of the trade side | mbp-10 sizes | L2 IS ENOUGH | depth sizes only |
| sup3 (sup2 + pulled) | size cancelled on the side in 5 s > size removed by trades | bcan = sum of size of C-action records (levels 1-10); btrd = trade volume at the best price | NEEDS L3 AS BUILT; L2 VERSION BUILT: cancel = level-size reduction at a level not explained by trade volume at that price (net of trades, the replica already computes this: featc cCancB / cCancA) | modify-down and add-then-cancel churn inside one update are invisible to L2; result section 6 |
| swp (100 contracts / 5 s) | adverse aggressor volume in packets that hit >= 2 price levels | trade prints grouped by exchange packet (flag-last) | L2 IS ENOUGH (needs exchange timestamp / packet grouping of the live trade stream; grouping by ts_event to the millisecond is the live stand-in) | no depth or order message used |
| abs2 (15 s, 3 ticks) | opposing size at the first 3 levels >= 2 x its 1-min median | mbp-10 sizes | L2 IS ENOUGH | |
| abs3 (refills >= 3 in 10 s) | refill = touch cleared by trades, healed within a timeout when the spread is back and the touch size >= 50% of the cleared size | top of book price + size and trades per packet (l2v_kernel refill resolution) | L2 IS ENOUGH | no order message used; at 100 ms snapshot resolution (instead of per packet) refills that heal within one snapshot are missed: result section 6 |
| l2tr (0.30) | 10-level imbalance against | mbp-10 sizes | L2 IS ENOUGH | |
| xs / tstop / scr / ts / spd / struct / part / cutat / stuck / cool / kmax / dcap | screens, clock, price | trades, prices, other markets | L2 IS ENOUGH (no book) | |

## 3. Classification: every inverted-R candidate (manifest IR_manifest_c1, 40 books; sized variants share the base)

Columns: bar row (clock) | trigger | dependency | verdict. Record-level = the library bars count or size-filter RECORDS and the library tape holds one record per RESTING-ORDER FILL (a sweep over 4 resting orders = 4 records; ratio fills / (ts, price, side) prints measured 1.02-1.03 on 2026-04-01 and 2024-07-10; volume in prints >= 10 lots is 6% (2026-04-01) and 18% (2024-07-10) higher when fills of one aggressor at one price are merged). The live feed delivers trade prints, not order fills, so tape-grain books need the bars rebuilt on merged prints; this is a tape question, not an L2 / L3 depth question. The L2-or-print-level equivalent of each such bar type is a run-merged builder (print = same price and side merged, D8_PRINT_RULE); W-PLAN-AS is building them, I do not duplicate; once a builder exists the book needs a re-score (section 7 will list it).

| book | session | ver | T/S | bar row | trigger | L3 element | verdict |
|---|---|---|---|---|---|---|---|
| IR_LO04 | London | fade | 4/150 | bmsg_B030 | trig_bands_keltner/break | bar clock = count of order-level book messages | NEEDS L3 AS BUILT (clock); L2-only clock built, re-scored (section 4) |
| IR_NY07 | NY AM | with | 4/150 | bmsg_B030 | trig_book_cancel/ratio_follow | bar clock = count of order-level book messages; trigger add/cancel features are ALREADY L2 (100 ms snapshots net of trades) | NEEDS L3 AS BUILT (clock); L2-only clock built, re-scored (section 4) |
| IR_AS09 | Asia | with | 4/150 | cusum_80 | trig_levels_opens/retest | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_AS10 | Asia | with | 4/150 | cusum_80 | trig_levels_opens/retest_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY06 | NY AM | with | 4/150 | dol_350 | trig_bands_atrchan/break_ema_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_AS06 | Asia | with | 4/150 | lbrk_3_20 | trig_levels_sdx3/retest | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_LO07 | London | with | 4/150 | kal_entropy_B200 | trig_xmarket_rates/with_ZB | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_NY08 | NY AM | with | 4/150 | ha_dltor_B200 | trig_bands_keltner/break_native | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_NY09 | NY AM | with | 4/150 | med_dltor_B200 | trig_bands_keltner/break_native | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_NP01 | NY PM | with | 6/150 | dib_1200 | trig_structure_level/on_reject | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP02 | NY PM | with | 4/150 | drb_2000 | trig_confluence_user/cci_lvl | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_AS03 | Asia | fade | 4/150 | pasl_14 | trig_trend_ma_ema/cross_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP07 | NY PM | with | 4/150 | pasl_14 | trig_levels_ob5/break_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP08 | NY PM | fade | 4/150 | pnf_56 | trig_levels_vwap/reject_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_AS08 | Asia | with | 4/150 | swing_atr_0.6 | trig_levels_sdx_vol1100/retest | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY10 | NY AM | with | 6/150 | t3_bmsgq_B080 | trig_structure_libpattern/engulf | bar clock = count of order-level book messages | NEEDS L3 AS BUILT (clock); L2-only clock built, re-scored (section 4). ALSO record-level tape |
| IR_LO05 | London | fade | 6/150 | tick_800 | trig_trend_supertrend/plain | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP03 | NY PM | fade | 4/150 | time_m_15 | trig_trend_ma_ema/price_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP04 | NY PM | fade | 4/150 | time_m_15 | trig_trend_ma_ema/price | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP09 | NY PM | fade | 4/150 | time_m_4 | trig_trend_adx_di/adx_cross | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP10 | NY PM | fade | 8/150 | time_m_90 | trig_levels_profile_nodes/break | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP06 | NY PM | with | 4/150 | trb_400 | trig_barnative_profile/va_fade | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_AS07 | Asia | with | 4/150 | tsf_10_120 | trig_barnative_avwap/cross | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_LO06 | London | with | 4/150 | tsf_10_30 | trig_levels_ob5/false_break_native | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_LO09 | London | with | 6/150 | tsf_10_60 | trig_levels_ob15/false_break_native | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_LO10 | London | with | 6/150 | tsf_10_60 | trig_levels_ob15/false_break | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_AS04 | Asia | with | 4/150 | tsf_25_150 | trig_levels_swsr15/break_native | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_AS05 | Asia | with | 4/150 | tsf_25_150 | trig_levels_swsr15/break | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_LO02 | London | fade | 4/150 | tsf_25_40 | trig_structure_libpattern/nr | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_AS01 | Asia | with | 4/150 | tsf_5_1200 | trig_bands_atrchan/fade_ext | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_LO03 | London | with | 8/150 | tsf_5_700 | trig_tape_block/b10_follow_sm | RECORD-LEVEL tape (one record per resting-order fill; live prints are run-merged) | NEEDS RECORD-LEVEL TAPE AS BUILT (not an L2/L3 depth issue); run-merged equivalent: no builder yet (W-PLAN-AS) |
| IR_AS02 | Asia | with | 4/150 | vol_1100 | trig_trend_ma_ema/cross_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_LO08 | London | fade | 4/150 | vol_1100 | trig_trend_ma_ema/cross_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY05 | NY AM | with | 6/150 | vol_6000 | trig_bands_avwap0930/break_0930 | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_LO01 | London | with | 4/150 | vol_750 | trig_bands_keltner/walk_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NP05 | NY PM | fade | 4/150 | vrb_70000 | trig_levels_mmove/retest | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY01 | NY AM | with | 4/150 | vrb_70000 | trig_trend_ma_ema/price_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY02 | NY AM | with | 4/150 | vrb_70000 | trig_trend_ma_ema/price_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY03 | NY AM | with | 4/150 | vrb_70000 | trig_trend_ma_ema/price_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |
| IR_NY04 | NY AM | with | 4/150 | vrb_70000 | trig_trend_ma_ema/price_native | none (bar type exists on run-merged prints or is unaffected by the print rule) | L2 IS ENOUGH |

Entry orders (all 40): market and stop orders have no queue. Limit entries: L3 queue gain $3-5/fill, L2-only queue estimate within $0.00-0.17/fill of it (IR2_FASTBARS L3 section) -> L2 IS ENOUGH.

The five live inverted-R books of the management page (NY-NODE, LO-CRUDE, NP-MACD, NP-YM, LO-ZB) use no book message: L2 IS ENOUGH; the management keys above apply to them.

## 3b. How different is the L2 clock from the order-message clock (measured)

| session | L2 clock count / order-message count (bmsg) | level updates / (add+cancel+modify) (bmsgq) |
|---|---|---|
| London 02:00-08:30 | 0.81 | 0.80 |
| pre 08:30-09:30 | 0.40 | 0.37 |
| NY AM 09:30-12:00 | 0.21 | 0.18 |
| NY PM 12:00-16:00 | 0.25 | 0.22 |

Median over 2023-03..2026-10 session-days. The two clocks are different clocks (L2 has 13-60% of the order-message traffic by session); control: my bar builder run on the ORIGINAL counters reproduces the stored bmsg_B030 and bmsgq_B080 bars of 2026-10 bit for bit (3,232 and 8,691 bars, known_ts and close equal 100%). Bar boundaries of the L2 clock vs the L3 clock, session medians of the gap to the nearest L2 boundary: 16 s to 307 s against bar lengths of 63 s to 623 s, i.e. a different bar series, not a jitter.

## 4. RE-SCORE of the three message-clock books: L3 as built vs L2-only clock (W-PLAN-AS quick-sim, same code: th_planas ir2.py + ir3.py, 1-s path, 2 lots, manifest bracket; slippage = entry 1 tick + 0.25 pt on a full stop, own column)

Gates (same as W-PLAN-AS): net > 0, fold A (2023-04..2025-03) > 0, fold B (2025-04..2026-10) > 0, L3M and L6M > 0, walk-forward persistence >= 0.58, through-2-ticks net > 0; date-shift luck test = same events moved +-1..5 days (real must beat all 10). The L3 rows reproduce IR_FIRST_LOOK exactly (LO04 450 trades 25,474; NY07 603 / 46,733; NY10 751 / 52,340).

| book | clock | trades | gross before slippage $ | slippage $ | fees $ | net after slippage $ | thr2 net $ | fold A $ | fold B $ | L3M / L6M $ | WF persistence | max DD $ (weekly) | full stops /100 | date-shift: shifted runs >= real (of 10) | all gates (fixed bracket) | brackets passing all gates (of 96) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_LO04 | L3 as built | 450 | 34340 | 4510 | 4356 | 25474 | 24474 | 9094 | 16380 | 8117 / 15784 | 0.67 | -12261 | 0.22 | 0 | PASS | 5 |
| IR_NY07 | L3 as built | 603 | 58640 | 6070 | 5837 | 46733 | 45433 | 15539 | 31194 | 15333 / 17886 | 0.82 | -7157 | 0.66 | 0 | PASS | 20 |
| IR_NY10 | L3 as built | 751 | 67190 | 7580 | 7270 | 52340 | 49510 | 25595 | 26745 | 9815 / 19917 | 0.80 | -13395 | 0.93 | 0 | PASS | 32 |
| IR_LO04 | L2-only | 416 | -15410 | 4230 | 4027 | -23667 | -29657 | -12201 | -11466 | -5726 / -17772 | 0.00 | -28871 | 1.68 | 9 | FAIL | 0 |
| IR_NY07 | L2-only | 580 | 21650 | 5840 | 5614 | 10196 | 10106 | -3209 | 13405 | -4260 / 4872 | 0.43 | -17307 | 0.69 | 0 | FAIL | 1 |
| IR_NY10 | L2-only | 719 | -52240 | 7400 | 6960 | -66600 | -72220 | -9692 | -56908 | 289 / -17517 | 0.50 | -71906 | 2.92 | 10 | FAIL | 0 |

**GAP (L3 minus L2-only), net after slippage and weekly max DD:** IR_LO04 +49141 $ (DD -12261 L3 vs -28871 L2); IR_NY07 +36537 $ (DD -7157 L3 vs -17307 L2); IR_NY10 +118940 $ (DD -13395 L3 vs -71906 L2). Total L3 adds about $204618 net on these three books over 42 months at 2 lots and a much shallower drawdown. With the L2 clock IR_LO04 and IR_NY10 lose money; IR_NY07 keeps +$10k but fails fold A, L3M and persistence (1 of 96 brackets passes).

Density control (the L2 clock makes fewer bars per session at the same B because the L2 count is lighter than the order-message count): IR_LO04 re-run on L2 bars with 2.7x and 6.7x more bars (B080, B200): London net +6,010 $ (fold A -8,169, fold B +14,179) and -63,310 $; no bracket of 96 passes all gates at either density.

**Reading, with the doubt stated:** (1) the L2-only clock does NOT keep the edge of any of the three books: they NEED L3 AS BUILT, and the relay must not code them from L2. (2) The size of the collapse (a fade book from +25k to -24k on a clock that differs only in what it counts) means the L3 result is itself fragile: an edge that disappears when the clock counts depth updates instead of order messages is more likely a property of that clock than of the market. The date-shift test passes for the L3 versions (0 of 10 shifted runs >= real); for L2 it fails or is marginal (LO04 9 of 10, NY10 10 of 10 shifted runs beat real). Recommendation: treat the three as NOT BUILDABLE from L2 and do not buy a live L3 feed on their account unless the L3 clock edge first survives an out-of-sample forward test. (3) The sized variants IRN_* of the same bases inherit the verdict.


## 4b. RE-SCORE ON THE TICK TAPE (IR2 engine, 1 lot, 60-minute time exit, 0 ms delay, best order type per book; replaces quick-sim as the headline)

Same gates as the IR2 pilot (net > 0, fold A 2023-04..2025-03 > 0, fold B 2025-04..2026-10 > 0, L6M > 0; the persistence gate is not applied on the tick tape, as in IR2) and the IR2 date-shift luck test (events moved -10..+10 days, p = (1 + shifted runs >= real)/21, floor 0.05). Slippage is its own column. The L3 rows reproduce the IR2 pilot rows exactly (LO04 market 6,012; NY07 stop-market 24,214; NY10 stop-market 28,803). The quick-sim levels (2 lots) are optimistic against the tick tape, as the audit said; the tick tape is the headline from here.

| book | clock | best order type | fills | slippage $ | net after slippage and commission $ | fold A $ | fold B $ | L6M $ | max DD $ | gates | date-shift p (real / shifted median / shifted max) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_LO04 | L3 as built | mkt | 452 | 1355 | 6012 | 1766 | 4246 | 4221 | 5779 | PASS | 0.05 (6012 / -3285 / 1871) |
| IR_NY07 | L3 as built | stpmkt | 557 | 1365 | 24214 | 3515 | 20700 | 11199 | 2934 | PASS | 0.05 (24214 / -6515 / 13750) |
| IR_NY10 | L3 as built | stpmkt | 707 | 1695 | 28803 | 15908 | 12895 | 6308 | 7072 | PASS | 0.05 (28803 / -8490 / 11268) |
| IR_LO04 | L2-only | stpmkt | 335 | 1800 | 3874 | -738 | 4612 | 4547 | 4381 | FAIL | 0.05 (3874 / -2872 / 3668) |
| IR_NY07 | L2-only | stpmkt | 565 | 1680 | 11175 | 612 | 10563 | 5768 | 5903 | PASS | 0.05 (11175 / -2385 / 4283) |
| IR_NY10 | L2-only | lim1pt | 650 | 50 | -22396 | -800 | -21596 | -5424 | 24853 | FAIL | 0.90 (-22396 / -6367 / 11688) |

**Gap on the tick tape (L3 minus L2-only, net / max DD, 1 lot):** IR_LO04 +2139 $ (DD 5779 vs 4381); IR_NY07 +13039 $ (DD 2934 vs 5903); IR_NY10 +51199 $ (DD 7072 vs 24853); total +66377 $ at 1 lot (about double at 2 lots).

**What changes against the quick-sim:** IR_LO04 and IR_NY10 stay dead with the L2 clock (LO04 no order type passes both folds and L6M; NY10 loses on every order type, p 0.90). IR_NY07 is DIFFERENT: on the tick tape the L2 clock still passes the gates with market, stop-market and stop-limit entries (stop-market +11,175 $, fold A only +612 $, fold B +10,563, L6M +5,768, luck p 0.05), i.e. about half of the L3 income (24,214 $) with a DD of 5,903 vs 2,934 $. So NY07 is the one book that may be buildable on L2 depth counts at roughly half its L3 value; fold A is thin (+612) and the book was not re-checked at delays above 0 ms here. The earlier statement "all three need L3" is therefore corrected to: LO04 and NY10 need L3 (and are fragile), NY07 survives at about half on L2.

**What the audit did NOT recompute, and the basis:** the audit re-summed stored files and my tables; it did not rebuild (a) the 24-book "L2 IS ENOUGH as built" classification, or (b) the L2-clock bars. Basis for (a): it is a definitional reading of the code, not a score: for each of the 40 manifest cells I read the bar row and trigger module and traced their inputs (th_bars/b2_build.py and b2_lib.py for the clock, th_grid/triggers_c/defs.py and featc.py for the trigger features, l2v_kernel.py and ir_l2feed.py for the keys); the 24 books use bar types that the D8 print rule files list as existing on run-merged prints (vol, vrb, dol, dib, drb, tick, cusum in bars_c) or as unaffected by it (time, pnf, swing, pasl, lbrk, per D8_BUILD_SPEC 1.2) and triggers that read only bar prices or other markets. It does not claim those books pass any gate on run-merged bars; that is W-PLAN-AS's run-merged re-score. Basis for (b): the bar builder was validated by control: run on the ORIGINAL message counters it reproduces the stored bmsg_B030 (3,232 bars) and bmsgq_B080 (8,691 bars) of 2026-10 with known_ts and close equal on 100% of bars; the L2 counter (levels whose size changed or appeared/disappeared between consecutive 100 ms-final 10-level snapshots, plus distinct (ts, price, side) prints for bmsg) then replaces only the counting column, the thresholds being the same trailing-20-day-median rule on the L2 counts. The counter is a 100 ms approximation of per-packet level updates, so a per-packet L2 clock could land between my L2 result and L3; that bound is not tested.

## 6. MANAGEMENT KEYS sup3 / swp / abs3 (sup2 shown as reference): L3 feed vs L2-only feed (quick-sim on the 40 manifest books, 1-s path, one value per key, nothing tuned; NOT the exact engine)

L2-only feed (code/th_irl2/IRL2_feed.py, files ir_l2L2_<YYYY-MM>.parquet, all 45 months): bcan / acan = level-size decreases net of aggressor volume per 100 ms snapshot (30% of the C-action total; correlation 0.76 at the second); swpb / swps = prints of one millisecond and side hitting >= 2 prices (1.41x the packet-based sweep volume; correlation 0.93-0.94); refill = touch clear + heal on 100 ms snapshots (33% of the count; correlation 0.46). Variant L2s = same feed, each column times one constant fitted on fold A only (orig/L2: bcan 2.89, acan 2.87, swpb 0.71, swps 0.72, refill 3.23). Each book: own events and bracket, one position at a time, key exit = market at the next second with 0.25 pt slippage; baseline (no key) = sum of the 40 book streams (duplicate books included): net 1,183,759 $, 114 full stops, sum of weekly max DDs -497,890 $, 2 lots.

| key | feed | change in net $ vs no key | books up / down | change fold A / fold B $ | key exits | change in full stops | change in sum of max DD $ |
|---|---|---|---|---|---|---|---|
| abs3 | L2 | -690 | 0 / 14 | -690 / +0 | 22 | +0 | -140 |
| abs3 | L2s | -960 | 0 / 15 | -960 / +0 | 39 | +0 | -170 |
| abs3 | L3 as built | -940 | 0 / 17 | -940 / +0 | 30 | +0 | -200 |
| sup2 | L3 as built | -215886 | 2 / 38 | -124100 / -91786 | 1449 | -14 | -2006 |
| sup3 | L2 | -215367 | 2 / 38 | -117590 / -97777 | 1403 | -13 | -5109 |
| sup3 | L2s | -216737 | 2 / 38 | -123140 / -93597 | 1439 | -14 | -2003 |
| sup3 | L3 as built | -216066 | 3 / 37 | -122830 / -93236 | 1441 | -14 | -2156 |
| swp | L2 | -1324338 | 0 / 40 | -632200 / -692138 | 5823 | -101 | -195760 |
| swp | L2s | -982676 | 2 / 38 | -447010 / -535666 | 3692 | -93 | -108511 |
| swp | L3 as built | -1131327 | 1 / 39 | -537220 / -594107 | 4460 | -100 | -130600 |

**Result:** none of the keys helps these books at the stated values with either feed (the books win 85-98% of trades with a 150-point stop; under-water exits cut trades that mostly recover). The L2-only feed is within $1,000 of the L3 feed for abs3 and within $1,400 for sup3 (-215,367 vs -216,066): the L3-versus-L2 gap is nil because the key is worthless either way. swp differs by definition sensitivity (millisecond grouping fires 1.3x as often: -1.32M raw L2, -0.98M scaled, -1.13M L3) and is destructive in all variants. VERDICT: sup3, swp, abs3 are L2-ENOUGH (L3 adds nothing in income or drawdown on these books); a better value would be another page. They are not a reason to buy L3.

## 7. Record-level tape books (reason B)

Not re-scored here: W-PLAN-AS owns the run-merged builders (INVR_SUNDAY_SPEC: NY09, NY10, AS04, NP06 not buildable; re-runs of AS02, NY01, NY05, NY06 queued on the D8 _CANC bars). Measured scale of the difference (merging fills of one aggressor at one price into prints): 1.02-1.03 fills per print, volume in prints of 10+ lots 6% (2026-04-01) and 18% (2024-07-10) higher, so tsf size-filter and trb tick-run bars move. The books on them (AS01, AS04, AS05, AS07, LO02, LO03, LO06, LO09, LO10, NY08, NY09, LO07, NP06) are L2-ENOUGH only after their run-merged bar is rebuilt and the book re-scored; until then NOT BUILDABLE. IR_NY10 carries both reasons and fails on reason A anyway.
