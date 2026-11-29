# IR_BOOK_FACTORY (IRX_, running table, started 29 Nov 2026 17:25Z; research only)

Format for IRJ: a book is listed as ACCEPT only on its own line that contains the word "accept" and the set name TL3_DX_<S>_<name>_A. Lines below with status "pending" or "rejected" deliberately do not use that word.

## Rule set (orders 1658Z, 1702Z, 1708Z)
Clean pick through 2025-06 AND 2025-09 on the library pool with 3 shuffled replicates (chance charge); buildable on run-merged prints from a trades-with-side feed with CONTINUOUS indicators (no monthly restarts); exact engine, 2 lots, alone: earlier and later months both positive; plateau; at most 2 books per (session, bar family, trigger family).

## ACCEPTED (one per line; set name in the TL3_DX_<S>_<name>_A form)
- ACCEPT TL3_DX_AS_IRX_F005_A : Asia vol_1100 + Supertrend(10, 4.0) flip, with, 12/150. EXACT-ENGINE 762 trades, $115.7k, weekly DD $13.8k, 9 stops (all in the later window), 126 bell-exit losses; earlier (to 2025-06) +$67.5k DD $4.7k 0 stops, later +$48.2k; clean pick p 0.026 / 0.017; joint sleeve +$115.7k and weekly DD slightly better (-$11,456 vs -$12,116). Pack: IRX_F005_BUILD_PACK.md.

(other lines below are not accepted)

Previous line: First exact rows (TL3_DX_<S>_IRX_F001..F033_A, IRX_G001_A, IRX_G002_A) are queued; the first read is expected about 18:00-18:30Z.

## PENDING exact rows (set names; quick-sim = 1-s run-merged re-score on CONTINUOUS D8 rows, TICK-TAPE-class estimate, see IRX_TEN_CANDIDATES.md)
33 library cells TL3_DX_<S>_IRX_F001_A .. IRX_F033_A (AS 15, LO 11, NY AM 5, NY PM 2); IRX_G001_A (Asia cusum_80 levels_opens retest 10/150 on the run-merged D8 row: the IRN_AS028 cell, run-merged events differ from the stored ones in 135 of 1,036); IRX_G002_A (London vol_2500 va_break fade 15/150, CONTINUOUS version of IRX_LO02).

## REJECTED / NOT BUILDABLE (reason)
| set / cell | reason |
|---|---|
| IRX_NP02 (tik_200 keltner break_native fade 25/150) | stored version is MONTH-CALIBRATED (L per month, 2,000 blank bars each month); the continuous version IRX_NP04 (EXACT-ENGINE, 2 lots): 380 trades, $24.0k, weekly DD $29.8k, 18 stops, EARLIER (to 2025-06) net about -$6k, only FORWARD $30.2k: fails "earlier positive" |
| IRN_AS008, IRN_AS036, IRN_AS038, IRN_LO004 (tsf_10_120 / tsf_5_1200 / tsf_10_30 rows) | tsf bars collapse when rebuilt on run-merged prints (IRR_AS01 / AS04 lesson; tsf not in bars_c) |
| IRN_NP017 (nbtop_NYPM drb_2000 confluence cci) | nbtop = L2 top-of-book message bars: not buildable from a trades feed |
| IRN_NP025 (time_m_15 ma_ema price_native fade 12/150, NY PM) | buildable (15-minute clock bars, 506 of 506 events identical on run-merged prints; EXACT-ENGINE 497 trades, $65.9k, weekly DD $8.5k, 10 stops, later months $27.1k) BUT NOT a clean pick: the cell fails the stage-1 screen at the 2025-09 cut and at 2025-06 only brackets 4/30, 4/45, 6/30, 15/30 pass. Listed as "buildable, exact-positive, not clean-picked": use only if the relay waives the clean-pick rule |
| IRN_AS028 (cusum_80 levels_opens retest 10/150) | stored events not identical on run-merged bars (901 of 1,035 match): superseded by IRX_G001 above (pending) |
| IRX_AS01 vol_150, AS03 tik_600, AS04 tik_4000 | exact: DD $11.1k / forward negative / forward $0.7k |
| IRX_AS06 (monthly-restart events) | superseded by the continuous IRX_AS11 (EXACT-ENGINE 830 trades, $48.4k, DD $9.5k, 4 stops, 4 pt target) |
| IRX_LO01, LO03, NP03 | forward negative / DD $27k |
