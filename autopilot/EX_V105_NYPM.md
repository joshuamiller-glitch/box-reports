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
