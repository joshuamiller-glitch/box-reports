# SIZE LINE: WORKED EXAMPLES AND "LOTS ABOVE CAP" CHECKLIST (EX-NYPM, 12 Dec 2026)
Rule: order at entry = plan lots -> ER half -> other session sizers -> dollar cap (v158 on) -> clip -> Asia pair half (Asia only). Cap lots = max(1, min(lots_in, floor(10000 / (stop_pts x 20)))). ER = Kaufman ER(20) on the last closed 5-minute NQ bar (labelled by open; bar close at or before the entry minute). HIGH if ER >= threshold, else LOW = round-half-up(HIGH / 2), min 1. Thresholds: NY AM 0.30, NY PM 0.40. SIZE line fields (v158+): ts_utc, book, side, contract_id, plan_lots, cap_lots, cap_bound, clip fields, lots_after_clip, older_sizer_f, ER value and each step. Monday 14 Dec is the first live session of the cap, so lots above cap should be ZERO; the live week 7-11 Dec had no cap (28.6% of trades above 10k at risk, NODE 89%).

## Cap lots table (stop pts, cap lots, plan HIGH / LOW, lots after the cap)
| book | session | stop | cap lots | plan HIGH / LOW | traded HIGH / LOW | cap binds? |
|---|---|---|---|---|---|---|
| NY-NODE | AM 0.30 | 90 | 5 | 18 / 9 | 5 / 5 | both |
| NY-OFI | AM 0.30 | 60 | 8 | 9 / 5 | 8 / 5 | HIGH only |
| NY-BOLL | AM 0.30 | 120 | 4 | 6 / 3 | 4 / 3 | HIGH only |
| NY-EMA | AM | 80 | 6 | 6 / 3 | 6 / 3 | no |
| NY-FIB | AM | 120 | 4 | 6 / 3 (2 seen) | 4 / 3 | HIGH only |
| konma04 | AM | 60 | 8 | 3 / 1-2 | 3 / 1-2 | no |
| konmc01 | AM | 120 | 4 | 12 / 6 (3 seen) | 4 / 4 | both |
| KO-NK2 | AM | 120 | 4 | 3 / 2 | 3 / 2 | no |
| NP-DELTA | PM 0.40 | 60 | 8 | 18 / 9 | 8 / 8 | both |
| NP-DOW | PM 0.40 | 80 | 6 | 18 / 9 | 6 / 6 | both |
| NP-BOND | PM 0.40 | 120 | 4 | 12 / 6 | 4 / 4 | both |
| KO-NPA04 | PM 0.40 | 25 | 20 | 6 / 3 | 6 / 3 | no |
(The stop is the book's usual stop from the legs; if a trade carries a different stop, recompute with floor(10000 / (stop x 20)). Cap lots in the 12-book comparison sheet for konma04 (3) and NK2 (3) are the plan, not the cap.)

## Worked examples
1. NODE, ER 0.35 (>= 0.30): plan 18. ER half: not applied (HIGH). Other sizers: none. lots_after_sizers 18. Cap: min(18, floor(10000 / (90 x 20)) = 5) = 5. cap_bound = 1. Lots traded 5. Expected SIZE line: plan_lots 18, ER 0.35, ER step HIGH, cap_lots 5, cap_bound 1, lots_after_clip 5.
2. NODE, ER 0.20 (< 0.30): plan 18 -> ER half 9 (round half up, min 1). Cap: min(9, 5) = 5. cap_bound 1, lots 5. ER above or below 0.30 gives the SAME 5 lots under the cap: a NODE entry at 9 or 18 lots is a lots-above-cap failure.
3. OFI, ER 0.45: plan 9 (HIGH). Cap floor(10000 / (60 x 20)) = 8. cap_bound 1, lots 8. OFI, ER 0.12: plan 9 -> half 5 (4.5 rounds up). Cap 8 not binding, cap_bound 0, lots 5.
4. DELTA (NY PM, threshold 0.40), ER 0.43: plan 18, HIGH, cap floor(10000 / (60 x 20)) = 8, cap_bound 1, lots 8. ER 0.33 (below 0.40, although above the AM 0.30): plan 18 -> 9, cap 8, bound 1, lots 8. DELTA is capped at 8 whatever the ER.
5. DOW (threshold 0.40), ER 0.50: plan 18, cap floor(10000 / (80 x 20)) = 6, bound 1, lots 6. ER 0.25: plan 18 -> 9 -> cap 6, lots 6. A rare second halving (zone half or clip) before the cap: 9 -> 5 (round half up) -> cap does not bind, lots 5 with cap_bound 0.
6. Edge: ER on the 0.30 line for NY AM books counts as HIGH (>=). A NY PM entry at ER 0.35 is LOW, a NY AM entry at 0.35 is HIGH (different thresholds).

## LOTS ABOVE CAP: CHECKLIST per NY book (check every entry on Monday; target is zero)
1. Lots traded <= cap lots in the table above (NODE 5, OFI 8, BOLL 4, EMA 6, FIB 4, konma04 8, konmc01 4, NK2 4, DELTA 8, DOW 6, BOND 4, NPA04 20).
2. SIZE line present for the entry, with plan_lots, cap_lots, cap_bound, lots_after_clip. No SIZE line = build older than v158 = failure.
3. cap_lots in the line equals the table (stop x 20 arithmetic). A different cap_lots means a different stop or a different cap value: ask which.
4. cap_bound = 1 exactly when plan-after-sizers > cap_lots. NODE, DELTA, DOW, BOND, konmc01 should show cap_bound 1 on nearly every entry; EMA, NK2, konma04, NPA04 never.
5. Plan lots: NODE 18 / 9, OFI 9 / 5, BOLL 6 / 3, DELTA 18 / 9, DOW 18 / 9, BOND 12 / 6. A different plan is a plan change, not a sizer failure.
6. ER value is printed and the HIGH / LOW step matches the session threshold (0.30 AM, 0.40 PM). Mismatch on one entry out of 20 can be bar-timing; a pattern is a defect.
7. The exit and partial lines use the capped lots (the half at 0.5 T: the odd-lot rounding of the half is NOT confirmed by me; check the PARTIAL line lots against the spec: even caps give an exact half: OFI 8 -> 4, DOW 6 -> 3, DELTA 8 -> 4, BOND 4 -> 2, BOLL 4 -> 2; NODE 5 and 1-lot cases need the spec's rounding rule).
8. Dollar check: lots x stop x 20 <= 10,000 per entry (NODE 5 x 90 x 20 = 9,000; DELTA 8 x 60 x 20 = 9,600; DOW 6 x 80 x 20 = 9,600; BOND 4 x 120 x 20 = 9,600; OFI 8 x 60 x 20 = 9,600).
Any line failing 1-3 or 8: report to the relay with the SIZE line pasted; do not wait for the session to end.

CAUTION: with the cap, per-session dollar bands in NY_SESSION_BANDS_EXNYPM.md apply (NODE keeps about 30% of uncapped income); live-lot dollars in the PM bands file do not.


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
