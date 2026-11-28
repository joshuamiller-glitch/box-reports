# IRL2_L2_ONLY: which inverted-R books and management keys need order-by-order (L3) and which run on price-level depth (L2) only

Research only. Nothing bought, nothing connected, nothing coded for live. Written 23:30Z 28 Nov 2026 (first table page; results sections fill in as the re-scores finish). Order: autopilot/DIRECTIVE_20261128_2308Z_L2_ONLY_LIVE.md.

## ANSWER FIRST

**Two SEPARATE reasons a book is not live-reproducible, both found in the 40 manifest books (IR_manifest_c1; the 128 sized variants IRN_* share the bases): (A) ORDER-LEVEL BOOK MESSAGES (L3): 3 books (IR_LO04, IR_NY07, IR_NY10) were built on a message clock (bmsg / bmsgq bars: one bar per N order-level book messages). Their triggers are not L3 (Keltner break and engulf read bar prices; IR_NY07 trig_book_cancel reads add / cancel features ALREADY computed from 100 ms 10-level snapshots minus trade volume = an L2 estimate), so the only L3 element is the clock; the L2-only clock (price-level depth update counts) is re-scored in section 4. (B) RECORD-LEVEL TAPE (not depth, not L3 book): 13 books are built on bars made from one record per resting-order FILL (tsf size-filter, trb tick-run, dltor delta-or-range, entropy), while the live feed gives prints (D8 print rule: consecutive same price + same side records merged) and these bar types have NO run-merged builder yet: IR_AS01, AS04, AS05, AS07, LO02, LO03, LO06, LO09, LO10 (tsf), NY08, NY09 (dltor), LO07 (entropy), NP06 (trb_400) [W-PLAN-AS: NY09, NY10, AS04, NP06 are NOT BUILDABLE; NY01, NY05, NY06, AS02 have run-merged re-runs queued]. NY10 has both reasons. The remaining 24 books use bar types that exist on run-merged prints (vol, vrb, dol, dib, drb, tick, cusum, time, pnf, swing, pasl, lbrk) and no book data: L2 IS ENOUGH as built.**

**Management keys: imb, sup2, abs2, l2tr are L2 by definition. sup3 (cancelled vs traded size) uses the per-second cancel column, which the 1-s table builds from the order-CANCEL action records of mbp-10 (a message-level fact); the L2 version is "size removed from a level that trades at that level do not explain". swp (adverse sweep volume) and abs3 (refills) are built in the 1-s table from trades grouped by exchange packet and from top-of-book size / price after a trade-driven touch clear: they use no order-level message, so they are L2-ENOUGH (swp needs the live trade stream to carry the exchange timestamp or packet so that prints of one aggressor can be grouped).**

**The queue-position (limit order) question is already measured: the L3 replay of limit entries gains $3-5 per fill over the print-tape fill rule, and the L2-only estimate of the queue (displayed size ahead, no knowledge of which orders cancel) is within $0.00 to $0.17 per fill of the L3 queue at every target size (IR2_FASTBARS section "L3 vs WITHOUT"). Market and stop entries have no queue.**

**Numbers for L3 vs L2-only (income, drawdown, gap) are in sections 4 to 6 as they land. Nothing here asks for an L3 feed; the open question is in QUESTIONS_FOR_JOSH.md (what data would have to be live, not historical).**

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

Pending (activity counts running: /mnt/l2/l2vast/_irl2/act). Test month 2026-10: level updates + distinct prints are 13% to 90% of the order-message count per session (median ratio 0.25 overall; London about 0.5-0.9, NY sessions 0.13-0.2), so the L2 clock is a genuinely different clock and the books must be re-scored, not assumed.

## (pending: rescore.md)

## (pending: keys.md)

## (pending: tape.md)
