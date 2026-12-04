# EX_V105_NYPM - NY PM episodes #4 (-16.5k) and #6 (-15.0k): per-trade anatomy and one new rule per class (EX-FIT, 2026-12-04 18:58Z (stamp corrected); research only)

## 1. Anatomy (exact v105 NY PM trades; code r570_npanat.py)
**Episode #4, 2025-05-28..30 (NY PM -16.5k; the rest of the book +20k that week):**
| day | trade | what happened | net |
|---|---|---|---|
| 05-28 | NP-BOND long 2 lots, 13:03 | EarlyCut at 15:52 (-98 pts = the 96-pt cut rule) | -3,947 |
| 05-28 | NP-DOW long 3 lots, 14:30 | exit by the screens algorithm after 22 minutes (-62.5 pts) | -3,765 |
| 05-28 | NPA10 long 1 lot, 15:14 | UW time exit at 16:00 (-95.5 pts) | -1,915 |
| 05-29 | NP-BOND SHORT 2 lots, 12:02 | EarlyCut after 14 minutes (-96.5 pts) | -3,872 |
| 05-29 | NP-BOND LONG 2 lots, 13:02 | EarlyCut after 47 minutes (-96.9 pts): the second BOND early cut of the day, opposite side | -3,887 |
| 05-30 | NP-DOW long 6 lots (stacked), 12:30 | screens-algorithm exit after 3 minutes (-73.2 pts x 6 lots) | -8,819 |
| 05-30 | NP-DOW short 3 lots, 13:00 | stop after 9 minutes (-79.5 pts) | -4,785 |
**Episode #6, 2025-08-07..12 (NY PM -15.0k):** 08-07 NP-DOW long 3 lots stopped (-77.8 pts, -4,680) 13:30-14:23 then NP-DOW short 3 lots stopped (-79.8 pts, -4,800) 14:30-15:45: two opposite-side stops in one afternoon (a whipsaw); 08-08 NPA02 two small stops; 08-11 NP-BOND long 2 lots EarlyCut (-96.8 pts, -3,882) at 12:07-14:04 and again at 14:35-15:55 (-96.2 pts, -3,857): two early cuts, same side, same day; 08-12 BOND and DOW UW-time exits -1.3k / -1.1k.
**Stop versus gap:** the losing stops of these weeks are filled at the planned stop (excess past the stop 0.2-2.2 pts: -77.8 / -79.8 / -79.5 against 80), so the gap past the stop is negligible (all NY PM stops: the excess past the stop is under 1 point in more than 99% of the stops); the losses are the planned stop sizes at 3-6 lots (80 pts x $20 x lots = $4.8k at 3 lots, $9.6k at 6 lots) and, in six of the ten largest trades, not a stop at all but an EarlyCut (-96 pts), the screens-algorithm exit or the UW-time exit. The 6-lot DOW trade of 05-30 (-8.8k) is a stacked entry (two entries of the same side).
**Class A (#4 type: repeated early-cut / screens exits and a stacked add into a falling market):** BOND early-cut twice a day, DOW stacked 6 lots. **Class B (#6 type: whipsaw, opposite-side stops the same afternoon):** DOW stopped long then short; BOND early-cut twice.
## 2. One new rule per class, exact on v105 (NY PM session replaced; sets TL3_EXF_R571_NP_*, 296 rows; queued, results below when they land)
- Class A: BOND skip after the first loss of the day (loss = any losing close except the UW-time exit; same book), after the second, DOW skip after its second loss; DOW + NPA10 lot step-down by realised NY PM day P&L (4k / 8k / 12k; halve entries when the day's closed P&L <= -X).
- Class B: same-side lock: after 2 stops (or 2 losses of any kind) on one side in the NY PM, skip the next entry on that side for the rest of the day (hook mode 'same', pause).

## 3. Results (R571 landed 8 / 8 sets, 37 months each; v105 +4,296k / DD 26.03k / ww -18.03k / wd -23.64k; NY PM session replaced; code r571_nppm.py, r572_npgate.py)
| NY PM rule | income vs v105 | DD | ww | wd | change inside episode #4 / #6 (NY PM, k) | held-out | luck | WF | knock-out of the delta (05-01 / 04-30) | first-half fit |
|---|---|---|---|---|---|---|---|---|---|---|
| A: BOND skip after 1 loss of the day | -8k (99.8%) | 26.03k | -18.93k | -23.65k | +3.9 / +3.9 | 4 / 5 | 19 | 33 / 27 / 15 | FAIL / FAIL | no |
| A: BOND skip after 2 losses | -8k | 26.03k | -18.03k | -23.64k | 0.0 / 0.0 | 3 / 7 | 0 | 6 / 12 / 8 | FAIL / FAIL | no |
| A: DOW skip after 2 losses | -2k | 26.03k | -18.03k | -23.64k | 0.0 / 0.0 | 4 / 7 | 3 | 6 / 8 / 0 | FAIL / FAIL | no |
| A: DOW + NPA10 halved after day P&L <= -4k | -23k (99.5%) | 26.03k | -18.03k | -23.06k | +0.2 / 0.0 | 2 / 7 | 4 | 25 / 15 / 0 | FAIL / FAIL | no |
| A: ... <= -8k | 0k | 26.03k | -18.03k | -23.06k | +0.6 / 0.0 | 7 / 7 | 0 | 19 / 15 / 0 | FAIL / FAIL | no |
| A: ... <= -12k | 0k | 26.03k | -18.03k | -23.64k | 0.0 / 0.0 | 0 / 7 | 0 | 4 / 8 / 0 | FAIL / FAIL | no |
| B: same-side lock after 2 stops | +12k (100.3%) | 26.03k | -18.03k | -23.64k | 0.0 / 0.0 | 9 / 6 | 15 | 39 / 42 / 54 | FAIL / FAIL | no |
| B: same-side lock after 2 losses (any exit) | 0k | 26.03k | -18.03k | -23.64k | 0.0 / 0.0 | 5 / 5 | 28 | 39 / 38 / 46 | FAIL / FAIL | no |
Verdict: NONE passes and none changes the whole-book DD (26.03k in every row: the v105 DD is set by a different episode, 2025-12-08, which these rules do not touch). The only rule that acts inside the NY PM episodes is BOND skip after its first loss of the day: it removes the second BOND early cut of 05-29 and of 08-11 (+3.9k in each of #4 and #6) but it also costs worst week 0.9k (-18.93k) and fails luck (19 of 30), held-out (4 / 5) and the walk-forward (33 / 27 / 15%) over the full history: the second BOND trade of a losing day recovers as often as it loses. The day-P&L lot step-down (4k) acts on 0.2k of the episodes; the same-side lock after 2 stops never meets two same-side stops in the episodes (the whipsaw of #6 alternated sides). No exact row beats the as-built NY PM on the gates.
